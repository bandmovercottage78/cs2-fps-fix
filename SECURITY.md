# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/bandmovercottage78/cs2-fps-fix/security/advisories/new).

We aim to acknowledge reports within **48 hours** and ship a fix for confirmed critical issues within **7 days**.

## Official downloads only

CS2 FPS Fix is distributed **only** through [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases), winget and Scoop.
Every installer is code-signed and published with a SHA-256 checksum. "FPS boosters" re-uploaded on other sites may contain malware.

## What the app touches

CS2 FPS Fix writes only `cs2_video.txt`, `autoexec.cfg`, Steam's `localconfig.vdf` (launch options) and the Windows power plan, and keeps backups in `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
It never injects into, reads from or modifies the game process. If you find a build that does, report it.
