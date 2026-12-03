# MC2FA
MC2FA is a **free** two-factor authentication plugin for Bukkit, Spigot & BungeeCord.

## Development Build
[![CircleCI](https://circleci.com/gh/ConnorLinfoot/MC2FA/tree/master.svg?style=svg)](https://api.connorlinfoot.com/v1/ci/artifact/MC2FA/latest/download)

## Features
- Designed to work out of the box. Just copy the plugin into your plugins folder and restart your server.
- Custom messages and prefix.
- In-game QR display using maps.
- Supports flat file, SQLite or MySQL for key storage. (SQLite and MySQL coming soon)
- Ability to force 2FA for players (or just OP)
- Disables tasks such as player movement, block breaking, chat, inventory changes etc.

## Planned
- BungeeCord support
- MySQL support
- Fallback key, allow players to be given a backup key in the case that they lose their 2FA device
- Admin commands, allow staff to view players with 2FA and disable if needed
- Auto-allow if on the same IP within a certain time (option)

## Requirements
- Bukkit/Spigot 1.8+
- Java 8+

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [ConnorLinfoot/MC2FA](https://github.com/ConnorLinfoot/MC2FA). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **0.2.0-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Paper API 1.21.1; Java 21; BungeeCord API resolved from Maven Central.
- QR code URL moved from the discontinued Google Chart API to the QRServer API.
- Map item uses FILLED_MAP/MapMeta; the keypad uses GREEN_STAINED_GLASS_PANE.
- 0.2.0-lakuna.2: FILLED_MAP check and keypad 0-key layout fixed.
