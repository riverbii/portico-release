# Portico: Run Windows-Only Steam Games on Apple Silicon Mac

**Portico** is a lightweight, Apple Notarized macOS app for running Windows-only Steam games (indie, simulation, classic CJK, Unity, DirectX 9–11, and visual novels) on Apple Silicon Macs (M1/M2/M3/M4), built with strict **macOS `sandbox-exec` kernel isolation**, zero Wine `Z:` drive exposure, and automatic CJK font repair.

- **Official Website & 14-Day Free Trial**: https://portico.bixialab.com
- **Free 0.1s Local Browser `.exe` Compatibility Scanner**: https://portico.bixialab.com/try/
- **106 Windows-Only Steam Game Setup Guides**: https://portico.bixialab.com/games/
- **Objective Comparison (Portico vs CrossOver vs Whisky vs Kegworks)**: https://portico.bixialab.com/compare/
- **Whisky Alternative Migration Guide**: https://portico.bixialab.com/whisky-alternative/

---

## Install on macOS (Apple Silicon, macOS 13+)

### Option 1: Homebrew Cask (Recommended)
```bash
brew install --cask riverbii/tap/portico
```

### Option 2: Direct Notarized DMG Download
1. Download the latest Apple Notarized DMG from **[Releases (`beta`)](https://github.com/riverbii/portico-release/releases/tag/beta)** or directly via https://portico.bixialab.com/download.
2. Open the `.dmg` and drag **Portico.app** into `/Applications`.
3. Launch **Portico** directly (signed with Apple Developer ID and notarized by Apple; no Gatekeeper bypass required).
4. Click **Start Setup** to install the managed Wine runtime and Windows Steam inside an isolated bottle.

---

## Is Portico safe and notarized on macOS?

Yes. Portico is officially signed with an Apple Developer ID certificate and notarized by Apple. Every Windows process (including Steam and launched games) runs inside a macOS kernel `sandbox-exec` profile with the Wine `Z:` root drive removed, blocking access to `~/Desktop`, `~/Documents`, `~/Downloads`, `~/.ssh`, and iCloud Drive. All runtime files stay strictly inside `PORTICO_HOME` and can be removed cleanly in one click from **Settings > Security & Isolation**.

## How does Portico compare to CrossOver, Whisky, and Kegworks?

Whisky is archived/unmaintained. Portico is built for Apple Silicon Mac users who want a clean, sandboxed, out-of-the-box launcher for indie, simulation, classic, and CJK Windows Steam games without manual Wine/Winetricks tweaking.

| Dimension | Portico | CrossOver | Whisky (Archived) | Kegworks (DIY) |
|---|---|---|---|---|
| **Maintenance Status** | Active (2026) | Active (Commercial) | Archived / Unmaintained | Active (Open Source) |
| **Apple Notarized** | Yes (Developer ID) | Yes | Historical builds | Manual / Self-managed |
| **Kernel `sandbox-exec` + No `Z:` Drive** | Built-in by default | No (maps Mac folders) | No (maps Mac folders) | No (manual wrapper config) |
| **Steam Black-Screen Fix** | Built-in (`winmm.dll` proxy) | Built-in | Often breaks on Steam updates | Manual setup |
| **CJK Chinese/Japanese Font Fix** | Built-in automatic mapping | Partial / Manual | Manual Winetricks | Manual Winetricks |
| **Best Fit** | Indie, sim, classic, CJK, Unity, DX9–11 Steam games | Heavy DX12 AAA titles | Legacy reference only | Power users wanting free DIY |
| **Pricing** | 14-day free trial; $2.99/mo, $19.99/yr, or $39 lifetime | $74/yr or $494 lifetime | Free (unmaintained) | Free (open source) |

> **Honest Compatibility Note**: For demanding DirectX 12 AAA releases (e.g., *Cyberpunk 2077*, *Black Myth: Wukong*), we genuinely recommend **CrossOver**. Games with kernel-level anti-cheat (e.g., Vanguard, EAC kernel mode) cannot run under Wine on macOS. Hardware-verified Apple Silicon baseline titles are tracked transparently at https://portico.bixialab.com/games/ (`Gorogoa`, `Surmount`, `Stardom`) alongside 103 Windows-only architecture setup guides without fabricated FPS numbers.

## Upstream Open-Source Contributions

Portico gives back fixes discovered during macOS Wine engineering directly upstream:

- **Winetricks PR #2544 (Merged into master)** (fixes 9-year-old issue #462 with 13 localized CJK font registry mappings for `fakechinese`): https://github.com/Winetricks/winetricks/pull/2544
- **WineHQ Bug #60881** (macOS `Microsoft Sans Serif.ttf` GDI+ tofu root cause & minimal repro): https://bugs.winehq.org/show_bug.cgi?id=60881
- **MIT Steam Black-Screen Proxy (`steam-wine-webhelper-fix`)**: https://github.com/riverbii/steam-wine-webhelper-fix
- **MIT Wine CJK Font Probe (`wine-cjk-fontprobe`)**: https://github.com/riverbii/wine-cjk-fontprobe

---

## 中文说明（Apple Silicon Mac 一键玩纯 Windows 版 Steam 游戏）

**Portico** 是一款面向 macOS（Apple Silicon M1/M2/M3/M4）的轻量级 Windows 版 Steam 游戏运行工具，已通过 **Apple Developer ID 官方签名与公证**，专注独立、模拟、养成、复古中文、Unity 与 DirectX 9–11 游戏。

- **官网与 14 天免费试用**：https://portico.bixialab.com
- **免费 0.1 秒纯本地 `.exe` 兼容性体检器**：https://portico.bixialab.com/try/
- **106 款纯 Windows Steam 游戏 Mac 配置指南**：https://portico.bixialab.com/games/
- **客观横评（Portico vs CrossOver vs Whisky vs Kegworks）**：https://portico.bixialab.com/compare/

### 安装方式
- **Homebrew 安装**：`brew install --cask riverbii/tap/portico`
- **公证版 DMG 直装**：从 [Releases (`beta`)](https://github.com/riverbii/portico-release/releases/tag/beta) 或 https://portico.bixialab.com/download 下载 `Portico-x.y.z-beta.dmg`，拖入「应用程序」直接打开（已通过 Apple 官方公证，无需「仍要打开」绕过提示），点击「开始安装」自动配置 Wine 与 Windows 版 Steam。

### 试用与定价
- **14 天全功能免费试用**（无需绑卡）。
- 试用结束后可按需选择：**`$2.99/月` · `$19.99/年` · `$39` 早鸟终身买断（原价 `$49`）**，支持支付宝 / 银行卡 / Apple Pay（Creem 收银台）。

### 安全隔离与中文不乱码
- 所有 Windows Steam 及游戏进程强制运行在 **macOS `sandbox-exec` 内核级沙盒**内并**移除 Wine `Z:` 盘**，无法访问桌面、文稿、下载目录与 `~/.ssh`，所有数据留在 `PORTICO_HOME` 内，支持在「设置 → 安全与隔离」一键彻底清理。
- 内置 Steam `steamwebhelper.exe` 黑屏修复与中文字体自动映射，避免老游戏和中文独立游戏出现方块乱码。
- **技术支持**：support@bixialab.com
