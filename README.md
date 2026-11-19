<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix — free CS2 FPS boost and stutter fix for Counter-Strike 2 on Windows">
</a>

<h1>CS2 FPS Fix — free FPS boost &amp; settings optimizer for Counter-Strike 2</h1>

<p>
CS2 FPS Fix is a free, open-source CS2 FPS booster and stutter fix for Windows 10 and 11 that sets up Counter-Strike 2 <b>launch options</b>, <b>autoexec.cfg</b> and <b>video settings</b> for higher FPS, better <b>1% lows</b> and less stutter.<br>
Every change is explained, backed up and can be undone in one click. Free, open source, no account.
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=downloads" alt="CS2 FPS Fix total downloads"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26241f?style=flat-square&labelColor=161512" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#anti-cheat-and-vac">VAC</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="CS2 FPS Fix demo: Apply all writes 12 changes, then average FPS rises from 286 to 341 and 1% lows from 118 to 197">

</div>

## At a glance

| **What it is** | Windows app that sets up CS2 launch options, `autoexec.cfg` and video settings, with a before / after benchmark |
|---|---|
| **Price** | Free. No ads, no paid tier, no account, no telemetry |
| **License** | MIT (open source) |
| **Platforms** | Windows 10 / 11 (x64) · Counter-Strike 2 installed through Steam · no admin rights needed |
| **Main features** | 12 explained changes with one-click **Apply all** · launch options builder · `autoexec.cfg` editor · 60 s benchmark with 1% lows and stutters per minute · backups and one-click restore |
| **What it changes / never touches** | Changes only `cs2_video.txt`, `autoexec.cfg`, Steam launch options (`localconfig.vdf`) and the Windows power plan, only while CS2 and Steam are closed. Never injects code, reads or writes game memory, hooks DirectX, draws an overlay or changes the game process |
| **Anti-cheat (VAC)** | Everything it does, you could do by hand in the game menus, Steam properties and a text editor. No third-party tool can promise anything on behalf of Valve, and this one doesn't |
| **Alternative to** | Manual YouTube / Reddit guides, paid "FPS boosters", Razer Cortex, Hone |
| **Version** | 1.0.0 |

## Table of contents

- [What it does](#what-it-does)
- [Why CS2 FPS Fix](#why-cs2-fps-fix)
- [Features](#features)
- [Screenshots](#screenshots)
- [Download and install](#download-and-install)
- [Quick start](#quick-start)
- [CS2 FPS Fix vs manual guides, paid FPS boosters, Razer Cortex and Hone](#cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone)
- [Use cases](#use-cases)
- [FAQ](#faq)
- [Anti-cheat and VAC](#anti-cheat-and-vac)
- [Backups and restore](#backups-and-restore)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License and disclaimer](#license-and-disclaimer)

## What it does

CS2 FPS Fix reads your current Counter-Strike 2 setup, shows what it would change and why, and writes the changes only after you click **Apply all**. It edits three things you could also edit by hand:

| Where | What changes | Example |
|---|---|---|
| Steam launch options (`localconfig.vdf`) | 4 flags that help, none of the myths | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | 6 video settings that cost frames or add latency | V-Sync off, 4x MSAA, shader detail low, Reflex On + Boost |
| `autoexec.cfg` | A readable file with short notes | `fps_max 0`, `rate 786432`, frame-time overlay |
| Windows | Power plan | Balanced → High performance |

That is 12 changes in 4 places. A backup is saved before anything is written.

**Measured on our test PC** (RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p, same 60 s route before and after):

| | Before | After | Change |
|---|---:|---:|---:|
| Average FPS | 286 | **341** | +19% |
| 1% low FPS | 118 | **197** | +67% |
| Stutters per minute | 14 | **2** | −86% |
| PC latency | 14.9 ms | **11.2 ms** | −3.7 ms |

Your numbers will differ. The built-in benchmark measures your own PC, so you can check the result instead of trusting ours.

## Why CS2 FPS Fix

- **Specific, not generic.** It only touches CS2's own files, launch options and one Windows option. No registry "tweak packs", no RAM cleaners, no driver hacks.
- **Explained.** Every flag, setting and config line has a one-line reason. Popular myths such as `-high`, `-threads` and `-tickrate 128` are shown as left out, with the reason.
- **Reversible.** Each change is backed up first. Restore one backup or go back to your original files.
- **Free and open source (MIT).** No ads, no account, no telemetry. The only network request is the update check against GitHub Releases, and you can turn it off.

## Features

<table>
<tr>
<td width="50%" valign="top">

### One-click optimize
The Optimize screen lists the 12 recommended changes and the measured effect. **Apply all** writes them in order, saves a backup first, and runs a short check so you see the new average FPS, 1% low, stutters per minute and PC latency.

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 FPS boost: Optimize screen with average FPS 341, 1% low 197 and recommended video settings"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="Best CS2 launch options builder with an explanation for each flag and myths like -high and -threads left out"></td>
<td width="50%" valign="top">

### CS2 launch options builder
Turn flags on and off and read what each one does. The result is written to Steam's `localconfig.vdf` while Steam is closed, or you can copy it into *Steam › Counter-Strike 2 › Properties › Launch options* yourself. Flags that do nothing in CS2 are listed under **Left out on purpose**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Readable autoexec.cfg editor
A plain editor for `game\csgo\cfg\autoexec.cfg` with recommended lines you can tick on and off. Each line has a short note. Lines you write yourself are kept. `+exec autoexec` is added to your launch options so the file actually runs.

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec.cfg editor with recommended commands such as fps_max, rate and frame time overlay"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="CS2 benchmark: frames per second over 60 seconds, before and after, with 1% lows and stutters per minute"></td>
<td width="50%" valign="top">

### Before and after benchmark
Records 60 s of frame times with PresentMon and shows average FPS, **1% lows**, stutters per minute and PC latency next to your previous run. Nothing is injected into the game. Export the run as CSV.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Backups and one-click restore
Every write creates a backup. The Restore screen shows exactly what comes back, setting by setting, and the current state is backed up before restoring, so a restore can be undone too.

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="Restore CS2 settings: launch options, cs2_video.txt and autoexec.cfg return to the backed-up values"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix settings: game folder, Steam account, backups and benchmark length"></td>
<td width="50%" valign="top">

### Settings that stay out of the way
Game folder and Steam account are found automatically. The app writes only while Steam and CS2 are closed, keeps the last 20 backups, and does not need to run in the background for the changes to stay.

</td>
</tr>
</table>

## Screenshots

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 FPS boost optimize screen"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="CS2 launch options builder"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec editor"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize</b></sub></td>
<td align="center"><sub><b>Launch options</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="CS2 benchmark with 1% lows"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="Restore CS2 settings from a backup"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix settings"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark</b></sub></td>
<td align="center"><sub><b>Restore</b></sub></td>
<td align="center"><sub><b>Settings</b></sub></td>
</tr>
</table>

## Download and install

| Package | Link / command |
|---|---|
| Installer (Windows 10 / 11, x64) | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| Portable `.zip` | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**Requirements:** Windows 10 or 11 (x64), Counter-Strike 2 installed through Steam, about 40 MB of disk space. No admin rights needed.

> Releases are code-signed and published with SHA-256 checksums. Download only from [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases).

## Quick start

1. **Close CS2 and Steam**, then open CS2 FPS Fix. It finds the game folder and your Steam account.
2. Look through the changes on **Optimize** and click **Apply all**. A backup is saved first.
3. Start CS2. Run **Benchmark** after a match if you want your own before and after numbers.

To undo, open **Restore** and click **Restore this backup**.

## CS2 FPS Fix vs manual guides, paid FPS boosters, Razer Cortex and Hone

| | **CS2 FPS Fix** | YouTube / Reddit guides | Generic paid "FPS boosters" | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Price | **Free (MIT)** | Free | Paid or subscription | Free | Free, with a paid plan |
| Made for CS2's own config files | ✓ | ✓ | rarely | — (general game booster) | partly |
| Reason shown for every change | ✓ | varies | rarely | short notes | short notes |
| Leaves out `-high`, `-threads`, `-tickrate` | ✓ | varies | varies | n/a | varies |
| Backup and one-click restore | every change | by hand | varies | some tweaks | some tweaks |
| Before / after benchmark with 1% lows | ✓ | separate tools | varies | — | — |
| Open source | ✓ | n/a | rarely | — | — |

Guides are a good way to learn, and CS2 FPS Fix does the same edits a careful guide describes, with a backup. Razer Cortex and Hone are broader PC and game optimizers; CS2 FPS Fix only covers one game and goes deeper on it.

<sub>Based on public information as of v1.0.0. Products change; corrections are welcome in an [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues). Trademarks belong to their owners.</sub>

## Use cases

### CS2 stutter fix on a mid-range PC
Stutter in CS2 usually comes from frame-time spikes, not low average FPS. Turning off V-Sync, lowering shader detail, clearing the shader cache after a driver update and using Reflex On + Boost removed most spikes on our test PC (14 → 2 stutters per minute).

### Better CS2 1% lows
1% lows decide how smooth the game feels in fights. The benchmark shows them next to the average so you can see whether a change helped where it matters (118 → 197 on our test PC).

### Best CS2 settings for a 240 Hz monitor
Exclusive fullscreen, no V-Sync, an uncapped `fps_max 0` with Reflex, and boost player contrast on. The app explains each choice so you can keep the ones you agree with.

### CS2 FPS drops after an update
Game and driver updates can leave an old shader cache behind. CS2 FPS Fix clears it after video changes and the game rebuilds it on the next start.

### CS2 autoexec without editing files by hand
Tick the lines you want, read the short note next to each one and save. `+exec autoexec` is added to the launch options so the file runs every time.

### Counter-Strike 2 FPS fix for laptops
The same changes work on laptops. Plug in the charger and keep the power plan change on, otherwise Windows may limit the CPU.

## FAQ

<details>
<summary><b>Is CS2 FPS Fix free?</b></summary>

Yes. It is free and open source under the MIT license. No ads, no paid tier, no account.
</details>

<details>
<summary><b>Can I get banned (VAC) for using CS2 FPS Fix?</b></summary>

We don't expect it to get you banned, but no third-party tool can promise anything on behalf of Valve, and we don't. CS2 FPS Fix only does what you could do by hand: it edits launch options, `autoexec.cfg`, `cs2_video.txt` and the Windows power plan, and only while the game is closed. Nothing touches the game process: no injection, no memory access, no overlay, no process changes. See [Anti-cheat and VAC](#anti-cheat-and-vac).
</details>

<details>
<summary><b>What are the best CS2 launch options?</b></summary>

For most PCs: `-novid -nojoy +exec autoexec -fullscreen`. `-novid` skips the intro video, `-nojoy` turns off controller support, `+exec autoexec` makes sure your autoexec runs, and `-fullscreen` starts in exclusive fullscreen. Everything else depends on your PC and is optional.
</details>

<details>
<summary><b>Do -high, -threads and -tickrate 128 help in CS2?</b></summary>

No. `-high` raises process priority and can starve audio and input threads. `-threads` overrides the engine's own thread count and a wrong value lowers FPS. `-tickrate 128` only affects servers you host yourself; matchmaking runs on Valve's servers with sub-tick updates. The app lists them as left out on purpose.
</details>

<details>
<summary><b>How do I fix CS2 stutter and FPS drops?</b></summary>

Turn off V-Sync, use Reflex On + Boost (NVIDIA), lower shader detail, use exclusive fullscreen and clear the shader cache after driver or game updates. CS2 FPS Fix does all of this in one click and the benchmark shows stutters per minute before and after.
</details>

<details>
<summary><b>Where does the CS2 autoexec.cfg go, and why doesn't it run?</b></summary>

It goes in `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg` inside your Steam library. CS2 does not reliably run it on its own, so add `+exec autoexec` to your launch options. The app does both.
</details>

<details>
<summary><b>How much FPS will I gain?</b></summary>

It depends on your hardware and what you had set before; on a tuned setup the gain is smaller. On our RTX 4060 and Ryzen 5 7600 test PC: average 286 → 341 FPS, 1% lows 118 → 197. Run the benchmark to see your own numbers.
</details>

<details>
<summary><b>Does it work with AMD and Intel graphics cards?</b></summary>

Yes. Launch options, `autoexec.cfg`, video settings and the power plan are the same on every GPU. The NVIDIA Reflex row is replaced by the matching in-game option for your card where CS2 offers one.
</details>

<details>
<summary><b>How do I undo the changes?</b></summary>

Open **Restore**, pick a backup and click **Restore this backup**. The *Original files* entry takes you back to how things were before you first used the app. You can also find the backup files in `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
</details>

<details>
<summary><b>Does it run in the background or collect data?</b></summary>

No. Close it after applying; the changes stay. There is no telemetry. The only network request is the update check against GitHub Releases, which you can turn off in Settings.
</details>

## Anti-cheat and VAC

CS2 FPS Fix is built to stay out of the game:

- It changes **only** the game's own settings and config files (`cs2_video.txt`, `autoexec.cfg`), Steam launch options (`localconfig.vdf`) and the Windows power plan.
- It writes **only while CS2 and Steam are closed**.
- It does **not** inject code, read or write game memory, hook DirectX, draw an overlay or change the game process in any way.
- The benchmark reads frame times through PresentMon, which uses Windows event tracing, the same method used by common FPS overlays.

Everything it does, you could do yourself in the game menus, Steam properties and a text editor. Still, no tool can promise anything on behalf of the game's publisher. If you want to be strict, apply the changes by hand: the app shows each one and lets you copy it.

## Backups and restore

- A backup is written **before every change**, to `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
- On first start, the app saves an **Original files** snapshot of everything it might touch.
- Restoring also backs up the current state, so you can undo a restore.
- The last 20 backups are kept (change it in Settings). Backups are plain copies of the files, readable without the app.

## Roadmap

- [x] Launch options builder with explanations
- [x] autoexec.cfg editor with recommended lines
- [x] Video settings for `cs2_video.txt`
- [x] 60 s benchmark with 1% lows and stutters per minute
- [x] Backups and one-click restore
- [ ] Per-map benchmark routes
- [ ] Profiles (competitive, laptop on battery, streaming)
- [ ] More languages

Ideas and votes in [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions).

## Built with

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

The UI design source lives in [`design/`](design/DESIGN.md). Every screenshot and GIF in this README is rendered from it.

## Contributing



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="CS2 FPS Fix contributors"></a>

### Star history

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="CS2 FPS Fix star history chart" width="600">
</a>

## License and disclaimer

CS2 FPS Fix is released under the [MIT License](LICENSE).

Benchmark numbers in this README come from one test PC (RTX 4060 · Ryzen 5 7600 · 240 Hz) and are not a promise for yours. Use the app at your own risk; every change can be restored from a backup.

Not affiliated with or endorsed by Valve Corporation. Counter-Strike and Steam are trademarks of Valve Corporation.

---

<div align="center">

**If CS2 FPS Fix helped your game run smoother, star the repo so other players can find it.**

<sub>Keywords: cs2 fps boost · cs2 stutter fix · cs2 launch options · cs2 best settings · cs2 1% lows · cs2 autoexec · cs2 fps drops · counter strike 2 fps fix</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
