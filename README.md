<div align="center">

# Polaris Liu

### 憑誰話盡興亡事 一衲閑雲兩袖風

<img src="https://img.shields.io/badge/Vulkan-cba6f7?style=for-the-badge&logo=vulkan&logoColor=11111b" />
<img src="https://img.shields.io/badge/C%2B%2B-89b4fa?style=for-the-badge&logo=cplusplus&logoColor=11111b" />
<img src="https://img.shields.io/badge/Rust-fab387?style=for-the-badge&logo=rust&logoColor=11111b" />
<img src="https://img.shields.io/badge/Linux-a6e3a1?style=for-the-badge&logo=linux&logoColor=11111b" />
<img src="https://img.shields.io/badge/PortMaster-f9e2af?style=for-the-badge&logoColor=11111b" />

</div>

---

## 🎮 What I work on

**Making old games run on new hardware — natively, with Vulkan.**<br>
把舊遊戲原生移植到掌機與 Linux:反編譯、重編譯、Vulkan 渲染。

I port and optimise classic games for **ARM handhelds with Mali GPUs** (R36S, RG DS Plus), plus Steam Deck and desktop Linux — reverse-engineered source, static recompilation, and a Vulkan backend where OpenGL ES is too slow.

> Typical result: GTA III gameplay on an R36S went from **~24 fps (OpenGL ES)** to **~60 fps (Vulkan)**.

## 🚀 Projects

### GTA on librw + Vulkan

One renderer, five games. [**librw-vulkan**](https://github.com/Polarrrris/librw-vulkan) is librw (the open RenderWare reimplementation) with a Vulkan backend, including paths for Mali GPUs and an optional PS2-style mode.

| Game | Source | Handheld package | Highlights |
|---|---|---|---|
| 🗽 GTA III | [**re3-Vulkan**](https://github.com/Polarrrris/re3-Vulkan) | [re3-PortMaster](https://github.com/Polarrrris/re3-PortMaster/releases/latest) | 30 Hz game logic, interpolated up to the screen's refresh rate |
| 🌴 Vice City | [**reVC-Vulkan**](https://github.com/Polarrrris/reVC-Vulkan) | [reVC-PortMaster](https://github.com/Polarrrris/reVC-PortMaster/releases/latest) | Same high-refresh mode, optional PS2 graphics, can run from the PS2 disc alone |
| 🏙️ Liberty City Stories | [**reLCS**](https://github.com/Polarrrris/reLCS) | [reLCS-PortMaster](https://github.com/Polarrrris/reLCS-PortMaster/releases/latest) | Decompiled from the PS2 version, reads the disc's files without conversion; high-refresh mode ([older version](https://github.com/Polarrrris/reLCS-Legacy)) |
| 🌊 Vice City Stories | [**reVCS**](https://github.com/Polarrrris/reVCS) 🆕 | [reVCS-PortMaster](https://github.com/Polarrrris/reVCS-PortMaster/releases/latest) | Decompiled from the PS2 version; test versions for Windows, Linux and the Steam Deck; high-refresh mode |
| 🌆 San Andreas | [**reSA**](https://github.com/Polarrrris/reSA) 🆕 | [reSA-PortMaster](https://github.com/Polarrrris/reSA-PortMaster/releases/latest) | sa_modern with its RenderWare replaced by librw; ~30 fps on an R36S |

### Static recompilation & other ports

| | Project | What it is |
|---|---|---|
| 🕹️ | [**ppsspp-recompiled**](https://github.com/Polarrrris/ppsspp-recompiled) | Statically recompiled PSP games running inside PPSSPP, with a plugin per game |
| 🎞️ | [**vcs-ppgpu**](https://github.com/Polarrrris/vcs-ppgpu) | GTA Vice City Stories: recompiled PSP game code on PPSSPP's Core and GPU |
| 🦀 | [**pocket-native**](https://github.com/Polarrrris/pocket-native) | Unofficial fork of [whovian64/pocket-native](https://github.com/whovian64/pocket-native) (3DS games) with a Vulkan renderer for Mali handhelds |
| ⚙️ | [PS2Recomp](https://github.com/ran-j/PS2Recomp) | Upstream contributor: [#489](https://github.com/ran-j/PS2Recomp/pull/489) |

### Other

🛠️ [singbox-forge](https://github.com/Polarrrris/singbox-forge) · [singbox-editor](https://github.com/Polarrrris/singbox-editor) — sing-box config tooling (TypeScript)

> All game ports are **bring your own game files** — no games are distributed.<br>
> They stand on the work of [re3 / reVC](https://github.com/nosro1/re3), [reLCS-PS3](https://github.com/stingziz0u/reLCS-PS3), [sa_modern](https://github.com/Almamu/sa_modern), [librw](https://github.com/aap/librw), [PSPRecomp](https://github.com/jessicanataliagta/PSPRecomp), [PPSSPP](https://github.com/hrydgard/ppsspp) and [PortMaster](https://portmaster.games).

## 🔧 Toolbox

```text
Languages   C · C++ · Rust · Shell · TypeScript · Dart
Graphics    Vulkan · OpenGL ES · SDL2/SDL3 · KMSDRM · Mali (Panfrost / Arm blob)
Targets     R36S · RG DS Plus · Steam Deck · ArkOS · PortMaster · Linux desktop
Homelab     Proxmox · LXC · Tailscale · sing-box · Navidrome
```

## 📫 Say hi

Issues and PRs on any of the repos above are welcome — especially bug reports from real devices.

<div align="center">
<sub>🌸 Catppuccin Mocha · made on a Steam Deck running CachyOS</sub>
</div>
