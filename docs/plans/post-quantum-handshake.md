# Plan: hybrid post-quantum handshake (protocol v3)

## Why
On 2026-12-03 the NSA and eight tech companies (Google, Cloudflare and others) urged a fast move off elliptic-curve key exchange to NIST post-quantum (PQC) algorithms. ShareGo's session keys come only from X25519 ([PROTOCOL.md](../PROTOCOL.md), `lib/core/crypto.dart`). Someone on the same Wi-Fi can record a transfer today and decrypt it later if X25519 is broken ("harvest now, decrypt later"). The keys are ephemeral, but that does not help against a recording.

## Target
A hybrid of X25519 and ML-KEM-768 (FIPS 203), the same pattern used by Chrome/Cloudflare TLS (`X25519MLKEM768`), OpenSSH 10 and Tailscale 1.106. The session stays secure while either half holds. XChaCha20-Poly1305 for the frames does not change, because symmetric crypto is not affected.

## Protocol v3 (changes only)
- **HELLO** adds `kem`: the sender's fresh ML-KEM-768 encapsulation key (1184 bytes, base64).
- **WELCOME** adds `kemct`: the receiver encapsulates to `kem` and sends the ciphertext (1088 bytes).
- The sender decapsulates. Both sides then have `ss_kem`.
- Keys:
  ```
  ikm  = ss_kem || X25519(local private, remote public)
  salt = SHA-256(hello bytes || welcome bytes)   (now also covers kem and kemct)
  send/recv/verify = HKDF-SHA256(ikm, salt, "sharego-v3-…")
  ```
- Why the sender sends the KEM key and not the receiver: the QR code stays the same size (no 1.5 KB key in it), and the code-only path keeps working, because the receiver's key is not needed before HELLO.
- Authentication does not change: the QR pins the receiver's X25519 key, and the 6-digit number covers the full transcript, including `kem` and `kemct`. Swapping either one changes the number.
- Both frames stay far under the 65536-byte limit.
- `v:2` peers are refused with "Update ShareGo on the other device". No fallback to v2, because a fallback would let an attacker downgrade the session.
- Wipe the decapsulation key and `ss_kem` the same way the X25519 secrets are wiped today.

## Library
Pick one ML-KEM-768 package after checking maintenance, publisher and test vectors. Candidates:
- `pqcrypto`: pure Dart, ships NIST vectors.
- `mlkem_native`: FFI to the mlkem-native C library.

CI runs the NIST ACVP ML-KEM-768 vectors against whichever package is chosen, so a bad package fails the build. The choice and the reason go in the PR.

## Steps
1. Spike: pick the package and run its vectors on Android, iOS, macOS, Windows and Linux (all current targets).
2. `crypto.dart`: KEM keygen, encaps and decaps, and the new `deriveSessionKeys`. Unit tests: matching keys on both sides, a tampered `kemct` gives a different verification number, and a v2 HELLO is refused.
3. Protocol and session code for v3, then update PROTOCOL.md, THREAT_MODEL.md and REJECTED.md.
4. Two-device test (desktop ↔ phone) on the same LAN, plus a v2 ↔ v3 refusal test.
5. Branch and PR, then release notes saying both devices must update.

## Rejected
- **ML-KEM only (no X25519):** the new code is young, and the hybrid keeps today's security if ML-KEM has a flaw.
- **ML-KEM-1024:** larger frames for no practical gain. 768 is what TLS and SSH use.
- **Post-quantum signatures (ML-DSA):** ShareGo has no long-lived identity keys. Authentication is the QR pin plus a human comparing numbers, so there is nothing to sign.
- **The receiver's KEM key in the QR code:** makes a dense QR that is harder to scan, and breaks the code-only path.
