# rattle-cose

Pure-Rattle **RFC 9052 / RFC 9053 CBOR Object Signing and Encryption (`COSE`)** and **RFC 8392 CBOR Web Tokens (`CWT`)**, suitable for FIDO2 / WebAuthn Passkeys, compact binary attestations, and hardware-key tokens.

## Features

- **`COSE_Sign1` (Tag `18`)**: `EdDSA (-8)` (`Ed25519`) signing & verification and `ES256 (-7)` (`ECDSA P-256`) IEEE P1363 verification over deterministic `Sig_structure`.
- **`COSE_Encrypt0` (Tag `16`)**: `A128GCM (1)` and `ChaCha20/Poly1305 (24)` AEAD encryption/decryption over `Enc_structure`.
- **`COSE_Mac0` (Tag `17`)**: `HMAC 256/256 (5)` authentication and constant-time verification over `MAC_structure`.
- **`COSE_Key` & RFC 8392 `CWT` (Tag `61`)**: `OKP`, `EC2`, and `Symmetric` CBOR key serialization plus compact `CwtClaims` (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `cti`, and custom integer claims).

## License

Apache-2.0
