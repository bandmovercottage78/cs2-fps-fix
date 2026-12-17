<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix：免费提高 CS2 帧数、解决 Counter-Strike 2 卡顿的 Windows 工具">
</a>

<h1>CS2 FPS Fix：免费的 Counter-Strike 2 帧数提升与设置优化工具</h1>

<p>
CS2 FPS Fix 是一款适用于 Windows 10 和 11 的免费开源 CS2 帧数优化与防卡顿工具，帮你配置 Counter-Strike 2 的<b>启动项</b>、<b>autoexec.cfg</b> 和<b>视频设置</b>，让帧数更高、<b>1% low</b> 更稳、卡顿更少。<br>
每一项改动都有说明、都会先备份，并且可以一键撤销。免费开源，无需注册账号。
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=downloads" alt="CS2 FPS Fix 总下载量"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26241f?style=flat-square&labelColor=161512" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="支持 Windows 10 和 Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">发布版本</a> ·
<a href="#features">功能</a> ·
<a href="#download-and-install">安装</a> ·
<a href="#anti-cheat-and-vac">VAC</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="CS2 FPS Fix 演示：点击 Apply all 写入 12 项改动，随后平均帧数从 286 升至 341，1% low 从 118 升至 197">

</div>

<a id="at-a-glance"></a>
## 一览

| **它是什么** | 一款 Windows 应用，帮你配置 CS2 启动项、`autoexec.cfg` 和视频设置，并提供改动前后的帧数测试 |
|---|---|
| **价格** | 免费。无广告、无付费版、无需账号、无遥测 |
| **许可证** | MIT（开源） |
| **平台** | Windows 10 / 11（x64）· 通过 Steam 安装的 Counter-Strike 2 · 无需管理员权限 |
| **主要功能** | 12 项附带说明的改动，**Apply all** 一键应用 · 启动项生成器 · `autoexec.cfg` 编辑器 · 60 秒帧数测试，统计 1% low 和每分钟卡顿次数 · 备份与一键还原 |
| **会改什么 / 绝不碰什么** | 只修改 `cs2_video.txt`、`autoexec.cfg`、Steam 启动项（`localconfig.vdf`）和 Windows 电源计划，并且只在 CS2 和 Steam 都关闭时才写入。绝不注入代码、不读写游戏内存、不挂钩 DirectX、不绘制叠加层（overlay），也不改动游戏进程 |
| **反作弊（VAC）** | 它做的每一件事，你都可以在游戏菜单、Steam 属性和文本编辑器里手动完成。任何第三方工具都无法代表 Valve 做出任何承诺，本工具也不做这样的承诺 |
| **可替代** | YouTube / Reddit / B 站上的手动教程、付费“FPS 加速器”、Razer Cortex、Hone |
| **版本** | 1.0.0 |

<a id="table-of-contents"></a>
## 目录

- [它能做什么](#what-it-does)
- [为什么选择 CS2 FPS Fix](#why-cs2-fps-fix)
- [功能](#features)
- [截图](#screenshots)
- [下载与安装](#download-and-install)
- [快速上手](#quick-start)
- [CS2 FPS Fix 与手动教程、付费 FPS 加速器、Razer Cortex 和 Hone 的对比](#cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone)
- [使用场景](#use-cases)
- [常见问题](#faq)
- [反作弊与 VAC](#anti-cheat-and-vac)
- [备份与还原](#backups-and-restore)
- [路线图](#roadmap)
- [参与贡献](#contributing)
- [许可证与免责声明](#license-and-disclaimer)

<a id="what-it-does"></a>
## 它能做什么

CS2 FPS Fix 会读取你当前的 Counter-Strike 2 配置，告诉你它打算改什么、为什么改，只有在你点击 **Apply all** 之后才会写入。它修改的这几处，你也完全可以手动修改：

| 位置 | 改动内容 | 示例 |
|---|---|---|
| Steam 启动项（`localconfig.vdf`） | 4 个真正有用的参数，不含任何“玄学”参数 | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | 6 项会吃帧数或增加延迟的视频设置 | 关闭垂直同步（V-Sync）、4x MSAA、着色器细节调低、Reflex 开启 + 加速（On + Boost） |
| `autoexec.cfg` | 一个带简短注释、易读的配置文件 | `fps_max 0`、`rate 786432`、帧时间叠加显示 |
| Windows | 电源计划 | 平衡 → 高性能 |

一共 4 处、12 项改动。写入任何内容之前都会先保存备份。

**我们测试电脑上的实测结果**（RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p，改动前后跑同一条 60 秒路线）：

| | 改动前 | 改动后 | 变化 |
|---|---:|---:|---:|
| 平均帧数 | 286 | **341** | +19% |
| 1% low 帧数 | 118 | **197** | +67% |
| 每分钟卡顿次数 | 14 | **2** | −86% |
| 系统延迟（PC latency） | 14.9 ms | **11.2 ms** | −3.7 ms |

你的数据会有所不同。内置的帧数测试测的是你自己的电脑，所以你可以亲自验证效果，而不必相信我们的数字。

<a id="why-cs2-fps-fix"></a>
## 为什么选择 CS2 FPS Fix

- **针对性强，不搞“万能优化”。** 只改动 CS2 自己的文件、启动项和一项 Windows 设置。没有注册表“优化包”，没有内存清理，也没有驱动魔改。
- **每项都有解释。** 每个参数、每项设置、每行配置都附有一句话说明理由。`-high`、`-threads`、`-tickrate 128` 这类流传甚广的“玄学”参数会被标为“未采用”，并说明原因。
- **随时可撤销。** 每项改动都会先备份。可以还原某一个备份，也可以直接回到最初的原始文件。
- **免费开源（MIT）。** 无广告、无需账号、无遥测。唯一的网络请求是向 GitHub Releases 检查更新，而且可以关闭。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%" valign="top">

### 一键优化
Optimize 页面列出 12 项推荐改动及其实测效果。**Apply all** 会先保存备份，再按顺序写入，然后跑一次简短测试，让你看到新的平均帧数、1% low、每分钟卡顿次数和系统延迟。

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 提高 FPS：Optimize 页面显示平均帧数 341、1% low 197 以及推荐的视频设置"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="CS2 最佳启动项生成器：每个参数都有说明，-high、-threads 等玄学参数被排除"></td>
<td width="50%" valign="top">

### CS2 启动项生成器
逐个开关参数，并查看每个参数的作用。结果会在 Steam 关闭时写入 Steam 的 `localconfig.vdf`，你也可以自己复制到 *Steam › Counter-Strike 2 › 属性 › 启动选项* 中。在 CS2 里没有任何作用的参数会列在 **Left out on purpose**（有意排除）下。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 易读的 autoexec.cfg 编辑器
一个简洁的 `game\csgo\cfg\autoexec.cfg` 编辑器，推荐的配置行可以逐行勾选或取消。每一行都有简短注释。你自己写的内容会原样保留。它还会把 `+exec autoexec` 加进启动项，确保这个文件真的会被执行。

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec.cfg 编辑器，包含 fps_max、rate 和帧时间叠加显示等推荐指令"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="CS2 帧数测试：60 秒内的每秒帧数，改动前后对比，并显示 1% low 和每分钟卡顿次数"></td>
<td width="50%" valign="top">

### 改动前后帧数测试
用 PresentMon 记录 60 秒的帧时间，显示平均帧数、**1% low**、每分钟卡顿次数和系统延迟，并与上一次测试并排对比。不会向游戏注入任何东西。测试结果可导出为 CSV。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 备份与一键还原
每次写入都会生成一个备份。Restore 页面会逐项列出将要恢复的内容；还原之前也会先备份当前状态，所以还原本身同样可以撤销。

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="还原 CS2 设置：启动项、cs2_video.txt 和 autoexec.cfg 恢复为备份中的值"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix 设置：游戏目录、Steam 账号、备份和测试时长"></td>
<td width="50%" valign="top">

### 不打扰你的设置
游戏目录和 Steam 账号会自动识别。应用只在 Steam 和 CS2 都关闭时写入，保留最近 20 个备份，而且无需在后台常驻，改动也会一直生效。

</td>
</tr>
</table>

<a id="screenshots"></a>
## 截图

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="CS2 提高 FPS 的 Optimize 页面"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="CS2 启动项生成器"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="CS2 autoexec 编辑器"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize（优化）</b></sub></td>
<td align="center"><sub><b>启动项</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="显示 1% low 的 CS2 帧数测试"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="从备份还原 CS2 设置"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="CS2 FPS Fix 设置"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark（帧数测试）</b></sub></td>
<td align="center"><sub><b>Restore（还原）</b></sub></td>
<td align="center"><sub><b>Settings（设置）</b></sub></td>
</tr>
</table>

<a id="download-and-install"></a>
## 下载与安装

| 安装包 | 链接 / 命令 |
|---|---|
| 安装程序（Windows 10 / 11，x64） | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| 便携版 `.zip` | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**系统要求：** Windows 10 或 11（x64），通过 Steam 安装的 Counter-Strike 2，约 40 MB 磁盘空间。无需管理员权限。

> 所有发布版本均经过代码签名，并附带 SHA-256 校验值。请只从 [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases) 下载。

<a id="quick-start"></a>
## 快速上手

1. **先关闭 CS2 和 Steam**，再打开 CS2 FPS Fix。它会自动找到游戏目录和你的 Steam 账号。
2. 在 **Optimize** 页面查看各项改动，然后点击 **Apply all**。写入前会先保存备份。
3. 启动 CS2。如果想看自己电脑改动前后的数据，打完一局后运行 **Benchmark**。

想要撤销，打开 **Restore**，点击 **Restore this backup** 即可。

<a id="cs2-fps-fix-vs-manual-guides-paid-fps-boosters-razer-cortex-and-hone"></a>
## CS2 FPS Fix 与手动教程、付费 FPS 加速器、Razer Cortex 和 Hone 的对比

| | **CS2 FPS Fix** | YouTube / Reddit 教程 | 通用付费“FPS 加速器” | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| 价格 | **免费（MIT）** | 免费 | 付费或订阅 | 免费 | 免费，另有付费版 |
| 专门针对 CS2 自身的配置文件 | ✓ | ✓ | 很少 | —（通用游戏加速） | 部分 |
| 每项改动都说明理由 | ✓ | 因人而异 | 很少 | 简短说明 | 简短说明 |
| 排除 `-high`、`-threads`、`-tickrate` | ✓ | 因人而异 | 不一定 | 不适用 | 不一定 |
| 备份与一键还原 | 每项改动 | 手动 | 不一定 | 部分优化项 | 部分优化项 |
| 带 1% low 的改动前后帧数测试 | ✓ | 需另用工具 | 不一定 | — | — |
| 开源 | ✓ | 不适用 | 很少 | — | — |

教程是很好的学习途径，CS2 FPS Fix 做的正是一份靠谱教程里描述的那些修改，只是多了备份。Razer Cortex 和 Hone 是覆盖面更广的电脑与游戏优化工具；CS2 FPS Fix 只针对一款游戏，但做得更深入。

<sub>以上内容基于 v1.0.0 发布时的公开信息。产品会不断变化，欢迎通过 [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues) 指正。各商标归其所有者所有。</sub>

<a id="use-cases"></a>
## 使用场景

### 中端电脑解决 CS2 卡顿
CS2 的卡顿通常来自帧时间的突刺，而不是平均帧数低。关闭垂直同步、调低着色器细节、更新显卡驱动后清理着色器缓存，再开启 Reflex On + Boost，在我们的测试电脑上消除了大部分突刺（每分钟卡顿从 14 次降到 2 次）。

### 提升 CS2 的 1% low
1% low 决定了对枪时画面跟不跟手、顺不顺。帧数测试把它和平均帧数放在一起显示，让你看清某项改动是否在关键时刻真的有用（测试电脑上从 118 提升到 197）。

### 240 Hz 显示器的 CS2 最佳设置
独占全屏、关闭垂直同步、`fps_max 0` 不锁帧并配合 Reflex，同时开启“增强角色对比度”（boost player contrast）。应用会解释每一项选择，你可以只保留自己认同的那些。

### CS2 更新后掉帧
游戏和驱动更新后，可能会残留旧的着色器缓存。CS2 FPS Fix 会在修改视频设置后清理缓存，游戏会在下次启动时重新生成。

### 不用手动改文件也能配好 CS2 autoexec
勾选需要的配置行，看看每行旁边的简短注释，然后保存。`+exec autoexec` 会被加进启动项，确保每次启动都会执行这个文件。

### 笔记本电脑的 Counter-Strike 2 帧数优化
同样的改动在笔记本上也有效。请插上电源，并保留电源计划这项改动，否则 Windows 可能会限制 CPU 性能。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>CS2 FPS Fix 免费吗？</b></summary>

免费。它基于 MIT 许可证免费开源。无广告、无付费版、无需账号。
</details>

<details>
<summary><b>使用 CS2 FPS Fix 会被 VAC 封禁吗？</b></summary>

我们不认为使用它会导致你被封禁，但任何第三方工具都无法代表 Valve 做出任何承诺，我们也不做这样的承诺。CS2 FPS Fix 只做你自己手动也能做的事：修改启动项、`autoexec.cfg`、`cs2_video.txt` 和 Windows 电源计划，而且只在游戏关闭时进行。它完全不碰游戏进程：不注入、不访问内存、不使用叠加层、不改动进程。详见[反作弊与 VAC](#anti-cheat-and-vac)。
</details>

<details>
<summary><b>CS2 最佳启动项是什么？</b></summary>

对大多数电脑来说：`-novid -nojoy +exec autoexec -fullscreen`。`-novid` 跳过开场动画，`-nojoy` 关闭手柄支持，`+exec autoexec` 确保你的 autoexec 会被执行，`-fullscreen` 以独占全屏模式启动。其他参数都取决于你的电脑，可选。
</details>

<details>
<summary><b>-high、-threads 和 -tickrate 128 在 CS2 里有用吗？</b></summary>

没用。`-high` 会提高进程优先级，可能导致音频和输入线程抢不到资源。`-threads` 会覆盖引擎自己设定的线程数，设错了反而会降低帧数。`-tickrate 128` 只对你自己架设的服务器有效；官方匹配运行在 Valve 的服务器上，使用的是 sub-tick 更新机制。应用会把它们列为有意排除的参数。
</details>

<details>
<summary><b>怎么解决 CS2 卡顿和掉帧？</b></summary>

关闭垂直同步，开启 Reflex On + Boost（NVIDIA），调低着色器细节，使用独占全屏，并在显卡驱动或游戏更新后清理着色器缓存。CS2 FPS Fix 一键就能完成这些操作，帧数测试会显示改动前后的每分钟卡顿次数。
</details>

<details>
<summary><b>CS2 的 autoexec.cfg 放在哪里？为什么不生效？</b></summary>

放在你 Steam 库中的 `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg`。CS2 并不总会自动执行它，所以需要在启动项里加上 `+exec autoexec`。这两件事应用都会帮你做好。
</details>

<details>
<summary><b>能提升多少帧数？</b></summary>

取决于你的硬件和之前的设置；如果你之前已经调过，提升会小一些。在我们的 RTX 4060 + Ryzen 5 7600 测试电脑上：平均帧数 286 → 341，1% low 118 → 197。运行帧数测试即可看到你自己的数据。
</details>

<details>
<summary><b>支持 AMD 和 Intel 显卡吗？</b></summary>

支持。启动项、`autoexec.cfg`、视频设置和电源计划在任何显卡上都一样。如果 CS2 为你的显卡提供了对应的游戏内选项，NVIDIA Reflex 这一项就会替换为该选项。
</details>

<details>
<summary><b>怎么撤销改动？</b></summary>

打开 **Restore**，选择一个备份，点击 **Restore this backup**。选择 *Original files* 这一项，就能回到你第一次使用本应用之前的状态。你也可以在 `%LOCALAPPDATA%\CS2 FPS Fix\backups` 找到备份文件。
</details>

<details>
<summary><b>它会在后台运行或收集数据吗？</b></summary>

不会。应用完改动后就可以关掉它，改动会一直保留。没有任何遥测。唯一的网络请求是向 GitHub Releases 检查更新，可以在 Settings 中关闭。
</details>

<a id="anti-cheat-and-vac"></a>
## 反作弊与 VAC

CS2 FPS Fix 的设计原则就是不碰游戏本身：

- 它**只**修改游戏自己的设置和配置文件（`cs2_video.txt`、`autoexec.cfg`）、Steam 启动项（`localconfig.vdf`）以及 Windows 电源计划。
- 它**只在 CS2 和 Steam 都关闭时**写入。
- 它**不会**注入代码、不会读写游戏内存、不会挂钩 DirectX、不会绘制叠加层，也不会以任何方式改动游戏进程。
- 帧数测试通过 PresentMon 读取帧时间。PresentMon 使用的是 Windows 事件跟踪（ETW），与常见的帧数显示叠加层所用的方法相同。

它做的每一件事，你都可以自己在游戏菜单、Steam 属性和文本编辑器里完成。尽管如此，任何工具都无法代表游戏发行商做出任何承诺。如果你想更稳妥，可以手动应用这些改动：应用会逐项列出，并支持一键复制。

<a id="backups-and-restore"></a>
## 备份与还原

- **每次改动之前**都会写入一个备份，位置在 `%LOCALAPPDATA%\CS2 FPS Fix\backups`。
- 首次启动时，应用会把所有可能改动的文件保存为一份 **Original files** 快照。
- 还原时也会先备份当前状态，所以还原操作同样可以撤销。
- 默认保留最近 20 个备份（可在 Settings 中修改）。备份就是文件的普通副本，不用本应用也能直接打开查看。

<a id="roadmap"></a>
## 路线图

- [x] 带说明的启动项生成器
- [x] 带推荐配置行的 autoexec.cfg 编辑器
- [x] `cs2_video.txt` 视频设置
- [x] 60 秒帧数测试，统计 1% low 和每分钟卡顿次数
- [x] 备份与一键还原
- [ ] 按地图划分的测试路线
- [ ] 配置方案（竞技、笔记本电池模式、直播）
- [ ] 更多语言

欢迎到 [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions) 提想法、投票。

<a id="built-with"></a>
## 技术栈

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-core-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-UI-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

界面设计源文件位于 [`design/`](design/DESIGN.md)。本 README 中的所有截图和 GIF 都由它渲染生成。

<a id="contributing"></a>
## 参与贡献



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="CS2 FPS Fix 贡献者"></a>

### Star 历史

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="CS2 FPS Fix 的 Star 历史图表" width="600">
</a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

CS2 FPS Fix 基于 [MIT 许可证](LICENSE) 发布。

本 README 中的测试数据来自一台测试电脑（RTX 4060 · Ryzen 5 7600 · 240 Hz），不代表你的电脑也能达到同样效果。使用本应用的风险由你自行承担；每项改动都可以从备份中还原。

本项目与 Valve Corporation 无关联，也未获得 Valve Corporation 的认可或背书。Counter-Strike 和 Steam 是 Valve Corporation 的商标。

---

<div align="center">

**如果 CS2 FPS Fix 让你的游戏更流畅了，请给仓库点个 Star，让更多玩家能找到它。**

<sub>关键词：CS2 提高 FPS · CS2 帧数优化 · CS2 卡顿 · CS2 掉帧 · CS2 启动项 · CS2 最佳设置 · CS2 1% low · CS2 autoexec · CS2 输入延迟 · 反恐精英2 优化 · 免费开源 · counter strike 2 fps fix</sub>

</div>
