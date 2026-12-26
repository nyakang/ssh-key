# NyaTerm SSH key fork

## Upstream synchronization (2026-12-20, ssh-key)

Rebased the nyaterm patches onto RustCrypto/SSH@35d3878d02ebf7818f85acc05130ccdf32c8e641.
The previous tip 7d6fba6714fe8ad6e0109d5843a79fbd80b5b467 is preserved at backup/nyaterm-20261220-7d6fba67.

Retain SM2 keys and signature handling on ssh-key 0.7.0 with ssh-encoding
0.4.2 and the upstream file-permission and composite-key fixes.

Linux x86_64, Rust 1.100.1. All ssh-key tests with all features passed,
including SM2 integration and documentation tests. Workspace formatting
and ssh-key all-feature, all-target Clippy passed with existing warnings.

## Upstream synchronization (2026-12-13)

Branch: `nyaterm`. Base: `RustCrypto/SSH@665e6e96d43032b3e35e44d2633c97ebaf76f473`.
Previous tip `247bb1c34740be552e98482c9eb33c7191718125` retained at `backup/nyaterm-20261213`.

Port the SM2 patch to the published ssh-key 0.7.0 and ssh-encoding 0.4
Decoder interface. Preserve validation of private scalars, key pairs and
the rejection of SM2 certificate subjects and signing authorities.

Linux x86_64, Rust 1.100.1: cargo test -p ssh-key --all-features passed,
including the SM2 fixtures, encrypted key round trip and malformed inputs.

## Previous notes

- Upstream: https://github.com/RustCrypto/SSH
- Base: `9a7a73baf33d83dd3d8b8b862c417a04c1e613eb` (published ssh-key 0.7.0-rc.12).
- Fork: https://github.com/nyakang/ssh-key, branch `nyaterm`.

## 2026-11-29: openEuler SSH-2.0 SM2 keys

Optional `sm2` support adds validated public points, canonical private mpints,
OpenSSH private containers (including existing bcrypt/AES encryption), and
DER SM2 signatures with ASCII signing identity `1234567812345678`. Private
scalars are zeroized and Debug omits them. Reject mismatched keypairs, invalid
points/scalars, the non-signing scalar n - 1, malformed DER, and SM2 certificates
as subjects or signing authorities. Existing key/container formats are unchanged.
`sm2/pkcs8` enables its DER signature machinery; this fork does not implement
SM2 PKCS#8 import. Dependencies remain pure Rust.

Validation on Linux x86_64: `cargo test -p ssh-key --all-features` and SM2
integration tests cover OpenSSH round trips, encrypted public extraction,
wrong password, ciphertext corruption, signature/message/identity mismatch,
invalid points/scalars/mpints, mismatched pairs and unsupported certificates.
Library Clippy checked. Application interop successfully authenticated against
openEuler openssh 9.3p2-11.oe2403 using plaintext and encrypted SM2 keys.
Windows/macOS and other GM profiles were not exercised.

## 2026-12-26 upstream synchronization

Branch nyaterm follows upstream 34e2b5557e5765a028669b74a6c9701edbdf4241.
Previous head 525d856d6259af253a35f0c66af7a72a73106a68 is retained at backup/nyaterm-sync-20261226-525d856d6259.

Use the stable ssh-key 0.7.1 release and retain the optional SM2 key and signature support.

Validation on Linux x86_64 with Rust 1.100.1. All-feature ssh-key tests (254 passed), library Clippy and workspace formatting passed.
