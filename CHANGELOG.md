# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([ConnorLinfoot/MC2FA](https://github.com/ConnorLinfoot/MC2FA)) and in this fork's git history.

## [0.2.0-lakuna.2] — 2026-12-03

Unofficial port of [ConnorLinfoot/MC2FA](https://github.com/ConnorLinfoot/MC2FA) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Paper API 1.21.1; Java 21; BungeeCord API resolved from Maven Central.
- QR code URL moved from the discontinued Google Chart API to the QRServer API.
- Map item uses FILLED_MAP/MapMeta; the keypad uses GREEN_STAINED_GLASS_PANE.
- 0.2.0-lakuna.2: FILLED_MAP check and keypad 0-key layout fixed.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
