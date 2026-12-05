<div align="center">

![Glitxh glitch banner](./assets/glitch-banner.svg)

<br>

<p align="center">
  <a href="https://glitxh.tech"><img alt="GLITXH.TECH" src="./assets/badges/glitxh-tech.svg"></a>
  <a href="https://discord.gg/kSXPe7VFhF"><img alt="Discord" src="./assets/badges/discord.svg"></a>
  <a href="https://x.com/glitxhhh"><img alt="X" src="./assets/badges/x.svg"></a>
  <a href="https://www.youtube.com/@glitxhhh"><img alt="YouTube" src="./assets/badges/youtube.svg"></a>
  <a href="https://www.twitch.tv/glitxhwastaken"><img alt="Twitch" src="./assets/badges/twitch.svg"></a>
  <a href="https://www.nexusmods.com/profile/Glitxhh"><img alt="NexusMods" src="./assets/badges/nexusmods.svg"></a>
  <a href="https://gamebanana.com/members/2590202"><img alt="GameBanana" src="./assets/badges/gamebanana.svg"></a>
  <a href="https://linkin.bio/glitxh"><img alt="Linkin.bio" src="./assets/badges/linkin-bio.svg"></a>
</p>

<p align="center">
  <img alt="Followers" src="https://img.shields.io/github/followers/Glitxhhh?style=flat&logo=github&labelColor=2f3136&color=E0115F">
  <img alt="Original repositories (forks not counted)" src="./assets/badges/stat-repos.svg">
  <img alt="Stars on my original repositories" src="./assets/badges/stat-stars.svg">
  <img alt="Forks of my original repositories" src="./assets/badges/stat-forks.svg">
  <img alt="GitHub release downloads across my original repositories" src="./assets/badges/stat-downloads.svg">
  <img alt="Pull requests merged into other people's repositories, last 12 months" src="./assets/badges/stat-prs.svg">
</p>

![](https://komarev.com/ghpvc/?color=brightgreen&style=flat-square&username=Glitxhhh)
[![Update profile cards](https://github.com/Glitxhhh/Glitxhhh/actions/workflows/update-cards.yml/badge.svg)](https://github.com/Glitxhhh/Glitxhhh/actions/workflows/update-cards.yml)

</div>

---

## About Me

I'm a software and game developer focused on reverse engineering, static recompilation, systems programming and cross-platform tooling. I started with HTML at ten and moved on through JavaScript and Java to systems programming. My current work is native PC ports and game preservation, plus reusable recompilation infrastructure, alongside contributions to other people's open-source projects.

**Based in British Columbia, Canada.** More of me lives at **[glitxh.tech](https://glitxh.tech)**.

---

## Main Project

<table>
  <tr>
    <td width="50%"><a href="https://github.com/Glitxhhh/XenobladeChroniclesRecompiled"><img width="100%" alt="XenobladeChroniclesRecompiled" src="./assets/cards/XenobladeChroniclesRecompiled.svg"></a></td>
    <td>

**[Xenoblade Chronicles Recompiled](https://github.com/Glitxhhh/XenobladeChroniclesRecompiled)** brings Xenoblade Chronicles: Definitive Edition to the PC through static recompilation and a native runtime, with a Vulkan renderer, instead of emulation. The goal is a fully native experience on Windows and Linux with no HLE by 1.0.

It is in active development and there is no public build yet. The public repository documents progress and plans while the implementation stays private until the first game is ready for public testing. You supply your own legally obtained game files; the project distributes no game assets.

[Website](https://xc.glitxh.tech/) · [Community](https://discord.gg/kSXPe7VFhF)

</td>
  </tr>
</table>

### The bigger picture

Each port teaches the tooling something new. The plan is to keep pulling the reusable parts (instruction lifting, runtime abstractions, platform layers, testing and docs) out of the individual games into a multi-console recompilation framework, to release it as open source once it is ready, and to let each new project feed improvements back into it. The aim is that other developers can recompile games themselves.

| Status | Projects |
| --- | --- |
| In active development | Xenoblade Chronicles: Definitive Edition |
| Early stage / research | [Xenosaga](https://github.com/Glitxhhh/XenosagaRecompiled), [Xenogears](https://github.com/Glitxhhh/XenogearsRecompiled), [YipYip](https://github.com/Glitxhhh/YipYip-Recomp) |
| Planned | Xenoblade Chronicles 2, 3 and X: Definitive Edition (Switch 2 editions where they apply), the Bayonetta series, more PlayStation 2 and Nintendo 3DS titles |

Planned work has no dates. Higher resolutions and frame rates, upscaling and modding support are goals, not shipped features.

---

## Selected Projects

| Project | What it does | Numbers (GitHub) |
| --- | --- | --- |
| [**XenobladeChroniclesRecompiled**](https://github.com/Glitxhhh/XenobladeChroniclesRecompiled) | Native PC port of Xenoblade Chronicles via static recompilation (docs and progress are public, code is private for now). | 51 stars |
| [**HytaleAvatarEditor**](https://github.com/Glitxhhh/HytaleAvatarEditor) | Edit Hytale avatar parameters offline. | 4 stars, 469 release downloads |
| [**SRCWUnlocker**](https://github.com/Glitxhhh/SRCWUnlocker) | DLL-based mod that unlocks content in Sonic Racing: CrossWorlds. A full rewrite of [GathoChocolat/SRCWUnlocker](https://github.com/GathoChocolat/SRCWUnlocker), which I originally forked; the code is now almost entirely new and was also contributed to [HAWGT/SRCW](https://github.com/HAWGT/SRCW). | 6 stars, 388 release downloads |
| [**CachyAutoClicker**](https://github.com/Glitxhhh/CachyAutoClicker) | Native C++/Qt6 auto-clicker for Wayland using `uinput`. | 2 stars, 110 release downloads |
| [**MacroPedal**](https://github.com/Glitxhhh/MacroPedal) | Turns PXN V9 Gen 2 pedals and the PXN shifter into remappable keyboard hotkeys on Windows (C# / .NET). | New in December 2026 |
| [**FortniteAFKXPMonitor**](https://github.com/Glitxhhh/FortniteAFKXPMonitor) | Monitors AFK XP progress for Fortnite. | 2 stars, 51 release downloads |
| [**persona5proto**](https://persona5proto.github.io/) | Persona 5 prototype archive and website. | n/a |

Download numbers are GitHub release downloads only, counted at the time of writing.

---

## Upstream Contributions

Merged pull requests in projects I don't own:

| Project | Contribution |
| --- | --- |
| [eurotools/hashcodes](https://github.com/eurotools/hashcodes) | [Disney Universe DLC level pack hashcodes](https://github.com/eurotools/hashcodes/pull/4) |
| [oogiefied/HubcapUI](https://github.com/oogiefied/HubcapUI) | Plugin improvements, a menu-location option, reliability fixes and a CloudRedirect source update, credited in the [v1.3.0 release notes](https://github.com/oogiefied/HubcapUI/releases/tag/v1.3.0). The commits landed under the maintainer's account. |
| [YaBoi69er/HubcapUI-Plugins](https://github.com/YaBoi69er/HubcapUI-Plugins) | [DLSSTweaks, dlssg-to-fsr3 and DLSS Enabler plugins](https://github.com/YaBoi69er/HubcapUI-Plugins/pull/2) |
| [whereareiam/forgejo-github-theme](https://github.com/whereareiam/forgejo-github-theme) | [Fix for Forgejo 16.0.3 compatibility](https://github.com/whereareiam/forgejo-github-theme/pull/3) |
| [HAWGT/SRCW](https://github.com/HAWGT/SRCW) | [Full unlock implementation and optimizations (v2.0-1.3.1)](https://github.com/HAWGT/SRCW/pull/4) |

Open work in progress: [eurochef filelist v13 / EngineXT v244 support](https://github.com/eurotools/eurochef/pull/41), [HubcapUI-Plugins DLSS suite](https://github.com/YaBoi69er/HubcapUI-Plugins/pull/3), [sunbird Equicord plugin port](https://github.com/sunbird-tools/sunbird/pull/65).

---

## How I Work

- **Tool-driven reverse engineering.** Ghidra, x64dbg and IDA Pro, scripted through MCP servers ([ghidra-mcp](https://github.com/Glitxhhh/ghidra-mcp), [x64dbgMCP](https://github.com/Glitxhhh/x64dbgMCP) and [IDAssistMCP](https://github.com/Glitxhhh/IDAssistMCP) are forks of community projects; my own changes are not published yet), so analysis, renaming and batch operations take minutes instead of days.
- **Native and cross-platform.** Qt6/C++ and .NET tools that run on Windows and Linux, Wayland included, instead of Windows-only utilities.
- **Ship, then iterate.** Small public repos from the start so progress is visible, even before there is a demo.
- **Two machines, one desk.** A CachyOS box and a Windows 11 PC, tied together with Deskflow, VAIO audio and ClipCascade.

> Reverse engineering is not about breaking things.
> It is about building accurate mental models, writing tooling that respects reality,
> and shipping improvements that hold up under pressure, not just in ideal demos.

---

## Tech Stack

<p align="center">
  <img alt="C++" src="./assets/badges/cpp.svg">
  <img alt="C#" src="./assets/badges/csharp.svg">
  <img alt="C" src="./assets/badges/c.svg">
  <img alt="Assembly" src="./assets/badges/assembly.svg">
  <img alt="Python" src="./assets/badges/python.svg">
  <img alt="JavaScript" src="./assets/badges/javascript.svg">
  <img alt="Qt" src="./assets/badges/qt.svg">
  <img alt="Avalonia" src="./assets/badges/avalonia.svg">
  <img alt="Ghidra" src="./assets/badges/ghidra.svg">
  <img alt="IDA Pro" src="./assets/badges/ida-pro.svg">
  <img alt="x64dbg" src="./assets/badges/x64dbg.svg">
  <img alt="Frida" src="./assets/badges/frida.svg">
  <img alt="CachyOS" src="./assets/badges/cachyos.svg">
  <img alt="Windows" src="./assets/badges/windows.svg">
</p>

<details>
<summary>More languages and tools I've used</summary>

<p align="center">
  <img alt="Ruby" src="./assets/badges/ruby.svg">
  <img alt="Java" src="./assets/badges/java.svg">
  <img alt="HTML5" src="./assets/badges/html5.svg">
  <img alt="PHP" src="./assets/badges/php.svg">
  <img alt="Rust" src="./assets/badges/rust.svg">
  <img alt="WPF" src="./assets/badges/wpf.svg">
  <img alt="Lua" src="./assets/badges/lua.svg">
  <img alt="GDScript" src="./assets/badges/gdscript.svg">
  <img alt="Binary Ninja" src="./assets/badges/binary-ninja.svg">
  <img alt="Cheat Engine" src="./assets/badges/cheat-engine.svg">
  <img alt="SteamKit2" src="./assets/badges/steamkit2.svg">
  <img alt=".NET 10" src="./assets/badges/dotnet.svg">
  <img alt="Git" src="./assets/badges/git.svg">
  <img alt="Docker" src="./assets/badges/docker.svg">
  <img alt="Arch Linux" src="./assets/badges/arch.svg">
</p>

</details>

---

## GitHub Activity

<p align="center">
  <img alt="GitHub stats" src="./assets/activity/stats.svg">
</p>

<p align="center">
  <img alt="GitHub streak" src="./assets/activity/streak.svg">
</p>

<p align="center">
  <img alt="Top languages" src="./assets/activity/languages.svg">
</p>

---

## Support My Work

If something I made saved you time, you can support its development. Everything I release stays free to use either way.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-donate-ff5e5b.svg?logo=ko-fi&style=for-the-badge)](https://ko-fi.com/glitxh)
[![Patreon](https://img.shields.io/badge/Patreon-donate-f96854.svg?logo=patreon&style=for-the-badge)](https://patreon.glitxh.tech/)

<details>
<summary>Crypto addresses (click to expand)</summary>

| Chain | Address |
| --- | --- |
| Bitcoin | `bc1qnwtms7pp8hdfqnuunvs3juwskgu7tartd532pz` |
| Ethereum | `0x48240481C69904C35EC41B4f4eBE41Af05D81975` |
| Solana | `8gLiGa61utSAyqRGy4QtoVzP6BNkL3GjQZZBpuRtY8hK` |
| Tron (USDT-TRC20) | `TDgQTrr4i3ivJQtQpYB5M3nEw92VkAmC6D` |

The Ethereum address is the same wallet on Linea, Base, BNB Chain, Polygon, Optimism, Arbitrum and Arc. Double-check your wallet is on the network you mean to send on before confirming. The Tron address works for native TRX too, not just USDT-TRC20. USDC has no address of its own: send it as a token on any of the networks above.

</details>

---

<div align="center">
  <a href="https://discord.com/users/848058656792248341">
    <img alt="Discord Presence" src="https://lanyard.cnrad.dev/api/848058656792248341?theme=dark&bg=0d1117&animated=true&hideDiscrim=true&borderRadius=12px&idleMessage=Building%20things%20at%20glitxh.tech">
  </a>
</div>
