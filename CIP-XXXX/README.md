---
CIP: ?
Title: Password-Based Encryption Standard
Category: Wallets
Status: Proposed
Authors:
    - nowitnesslab <info@nowitenesslabs.com>
Implementors: []
Discussions:
    - https://github.com/cardano-foundation/CIPs/pull/?
Created: 2025-01-19
License: CC-BY-4.0
---

## Abstract

This CIP defines a standard for password-based encryption of sensitive data, particularly cryptographic keys and seeds that must be stored on disk or transferred between wallets. The specification uses Argon2id for key derivation and ChaCha20Poly1305 for authenticated encryption, enabling secure storage and cross-wallet interoperability.

## Motivation: why is this CIP necessary?

EMIP-003 established a password-based encryption standard using PBKDF2-HMAC-SHA512 and ChaCha20Poly1305 for encrypting sensitive wallet data. While this provided a foundation for secure key storage and wallet interoperability, PBKDF2 has known weaknesses against GPU and ASIC-based brute-force attacks due to its minimal memory requirements.

This CIP proposes an updated standard that:

1. **Strengthens security** - Replaces PBKDF2 with Argon2id, a memory-hard function resistant to hardware-accelerated attacks
2. **Formalizes the standard** - Brings password-based encryption into the CIP process for wider ecosystem visibility and review
3. **Maintains interoperability** - Provides a clear specification for wallet developers to implement consistent encryption/decryption

## Specification

### Overview

The encryption scheme combines two cryptographic primitives:

1. **Key Derivation**: Argon2id derives a 256-bit encryption key from a user password
2. **Authenticated Encryption**: ChaCha20Poly1305 encrypts the plaintext with authentication

### Key Derivation: Argon2id

Argon2id is a memory-hard password hashing function that won the Password Hashing Competition. It combines Argon2i (resistant to side-channel attacks) and Argon2d (resistant to GPU cracking).

| Parameter | Value | Description |
|-----------|-------|-------------|
| Memory | 65536 KiB (64 MiB) | Memory cost |
| Iterations | 3 | Time cost |
| Parallelism | 4 | Degree of parallelism |
| Salt | 32 bytes (random) | Unique per encryption |
| Output | 32 bytes | Derived encryption key |

These parameters follow [OWASP recommendations](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#argon2id) for password storage.

```
key = Argon2id(password, salt, memory=65536, iterations=3, parallelism=4, output_length=32)
```

### Authenticated Encryption: ChaCha20Poly1305

ChaCha20Poly1305 is an AEAD (Authenticated Encryption with Associated Data) cipher defined in [RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439).

| Parameter | Value | Description |
|-----------|-------|-------------|
| Nonce | 12 bytes (random) | Unique per encryption |
| Key | 32 bytes | From Argon2id |
| Tag | 16 bytes | Authentication tag |
| AAD | empty | No associated data |

```
(ciphertext, tag) = ChaCha20Poly1305_Encrypt(key, nonce, plaintext, aad="")
```

### Output Format

The encrypted output is a concatenation of the following fields:

```
+---------+----------+-----------+---------+------------+
| version |   salt   |   nonce   |   tag   | ciphertext |
| 1 byte  | 32 bytes | 12 bytes  | 16 bytes|  variable  |
+---------+----------+-----------+---------+------------+
```

| Field | Size | Description |
|-------|------|-------------|
| version | 1 byte | Format version (`0x01`) |
| salt | 32 bytes | Random salt for Argon2id |
| nonce | 12 bytes | Random nonce for ChaCha20Poly1305 |
| tag | 16 bytes | Poly1305 authentication tag |
| ciphertext | variable | Encrypted data |

Total overhead: 61 bytes + ciphertext length

### Encryption Procedure

1. Generate 32 random bytes for `salt`
2. Generate 12 random bytes for `nonce`
3. Derive `key` using Argon2id with password and salt
4. Encrypt plaintext using ChaCha20Poly1305 with key and nonce
5. Concatenate: `0x01 || salt || nonce || tag || ciphertext`

### Decryption Procedure

1. Parse version byte; verify it equals `0x01`
2. Extract `salt` (bytes 1-32), `nonce` (bytes 33-44), `tag` (bytes 45-60)
3. Extract `ciphertext` (bytes 61 onwards)
4. Derive `key` using Argon2id with password and salt
5. Decrypt and verify using ChaCha20Poly1305
6. If authentication fails, reject the ciphertext

### Versioning

The version byte (`0x01`) allows future algorithm changes while maintaining backward compatibility. Implementations MUST reject unknown versions.

### CDDL Schema

```cddl
encrypted_data = bytes .size (61..)

; Semantic breakdown (for documentation):
; encrypted_data = version / salt / nonce / tag / ciphertext
; version = bytes .size 1      ; 0x01
; salt = bytes .size 32
; nonce = bytes .size 12
; tag = bytes .size 16
; ciphertext = bytes .size (1..)
```

## Rationale: how does this CIP achieve its goals?

### Why Argon2id over PBKDF2?

PBKDF2 (used in EMIP-003) is vulnerable to GPU and ASIC-based attacks because it has minimal memory requirements. Argon2id is memory-hard, making hardware-based attacks significantly more expensive:

| Algorithm | Memory Required | GPU Resistance |
|-----------|-----------------|----------------|
| PBKDF2 | ~0 | Low |
| Argon2id (64 MiB) | 64 MiB per attempt | High |

### Why ChaCha20Poly1305 over AES-GCM?

- **No hardware dependency**: Performs consistently without AES-NI
- **Simpler implementation**: Less prone to timing attacks
- **Proven security**: Used in TLS 1.3, WireGuard, and SSH

### Why include a version byte?

The version byte enables future algorithm upgrades without breaking compatibility. If cryptographic weaknesses are discovered, implementations can add new versions while still decrypting legacy data.

### Backward Compatibility

This specification is not backward compatible with EMIP-003 due to:

1. Different key derivation function (Argon2id vs PBKDF2)
2. Added version byte prefix

Wallets supporting both formats should attempt EMIP-003 decryption if version-prefixed decryption fails, or vice versa, during a transition period.

## Path to Active

### Acceptance Criteria

- [ ] At least two independent wallet implementations support this standard
- [ ] Reference implementation available in at least one common language
- [ ] Test vectors validated across implementations

### Implementation Plan

1. Publish reference implementations in common languages (TypeScript, Rust, Python)
2. Coordinate with major wallet developers for adoption
3. Provide migration tooling from EMIP-003 format

## Test Vectors

### Vector 1

```
Password: "password123"
Salt (hex): 0102030405060708091011121314151617181920212223242526272829303132
Nonce (hex): 010203040506070809101112
Plaintext (utf8): "hello world"

Derived Key (hex): [to be computed]
Ciphertext (hex): [to be computed]
Full Output (hex): [version || salt || nonce || tag || ciphertext]
```

*Note: Complete test vectors with expected outputs will be added after reference implementation.*

## Copyright

This CIP is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode).
