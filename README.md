<div align="center">

<a href="https://pixelpsyche.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/monarch-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/monarch-light.svg" />
    <img src="./assets/monarch-light.svg" width="80" height="58" alt="Pixel Psyche" />
  </picture>
</a>

# Pixel Psyche

**Independent software for a more capable computer.**

[pixelpsyche.com](https://pixelpsyche.com) · [Software](https://software.pixelpsyche.com) · [Games](https://games.pixelpsyche.com) · [Lab](https://lab.pixelpsyche.com) · [juno@pixelpsyche.com](mailto:juno@pixelpsyche.com)

</div>

---

I'm **Junyao Shi**, founder of **Pixel Psyche** — an independent software studio focused on OS-level engineering, cross-platform systems, and local-first AI agent infrastructure.

### Core Software

Three products along one line — expanding what a personal computer can store, control, and automate locally:

| Product | Focus | Status | Overview |
| --- | --- | --- | --- |
| **[Stealth Pilot](https://github.com/nyaaorick/stealth-browser)** | AI Automation | `Available` | Agent-first macOS menu bar browser engine & `sb` CLI. Unmodified Google Chrome on an offscreen virtual display with ScreenCaptureKit preview, 1-click human takeover, Touch ID Passkeys, and 0 MB idle sleep. · [Site](https://software.pixelpsyche.com/stealth-pilot/) · [Homebrew](https://github.com/nyaaorick/homebrew-tap) |
| **[Crossglide](https://github.com/nyaaorick/crossglide)** | Device Control | `Preview` | Use your MacBook's trackpad, keyboard, and speakers with a Windows PC over encrypted QUIC — native Windows Precision Touchpad driver and low-latency Opus audio, written in Rust. · [Site](https://software.pixelpsyche.com/crossglide/) |
| **MacDrive** | Storage *(Flagship)* | `In Development` | A 40 TB native APFS volume for Apple Silicon backed by a private cloud vault and a small local SSD cache, built in Rust & Swift via FSKit and loopback NFSv3 without kernel extensions. |

```bash
brew install --cask nyaaorick/tap/stealth-pilot
```

### Active Open-Source Tools

- **[System Data Boomer](https://github.com/nyaaorick/System-Data-Boomer)** — Native macOS System Data inspector and live RAM pressure manager (Rust + Tauri + MCP).
- **[webGEMcli](https://github.com/nyaaorick/webGEMcli)** — Single-binary Rust MCP gateway and delegation CLI connecting terminal coding agents to Gemini Web.
- **[island4mac](https://github.com/nyaaorick/island4mac)** ([plugins](https://github.com/nyaaorick/island4mac-plugins)) — Turns the MacBook notch into a Dynamic Island for music, coding agents, clipboard history, and files. · [Site](https://software.pixelpsyche.com/island4mac/)
- **[Typeless-Rev](https://github.com/nyaaorick/Typeless-Rev)** — macOS English & Chinese pinyin input method with push-to-talk on-device dictation polished by a local model. · [Site](https://software.pixelpsyche.com/typeless-rev/)

### Games & Lab

- **[Hearthvale](https://games.pixelpsyche.com/hearthvale/)** *(Games · In development)* — A cozy fantasy town-building card game for 2–4 players in the browser ([play the demo](https://hearthvale-b7g.pages.dev/)).
- **[Pixel Psyche Lab](https://lab.pixelpsyche.com/)** *(Experiments)* — An experimental space for local AI and interactive systems, including [Brain Gym](https://lab.pixelpsyche.com/brain-gym/).
