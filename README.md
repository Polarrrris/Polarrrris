<div align="center">

# Polais Liu

**Making old games run on new hardware — natively, with Vulkan.**
<br>
把舊遊戲原生移植到掌機與 Linux:反編譯、重編譯、Vulkan 渲染。

<sub><i>憑誰話盡興亡事,一衲閑雲兩袖風。</i></sub>

<img src="https://img.shields.io/badge/Vulkan-cba6f7?style=for-the-badge&logo=vulkan&logoColor=11111b" />
<img src="https://img.shields.io/badge/C%2B%2B-89b4fa?style=for-the-badge&logo=cplusplus&logoColor=11111b" />
<img src="https://img.shields.io/badge/Rust-fab387?style=for-the-badge&logo=rust&logoColor=11111b" />
<img src="https://img.shields.io/badge/Linux-a6e3a1?style=for-the-badge&logo=linux&logoColor=11111b" />
<img src="https://img.shields.io/badge/PortMaster-f9e2af?style=for-the-badge&logoColor=11111b" />

</div>

---

## 🎮 What I work on

I port and optimise classic games for **ARM handhelds with Mali GPUs** (R36S, RG DS Plus, Retroid Pocket) and desktop Linux — reverse-engineered source, static recompilation, and a Vulkan backend where OpenGL ES is too slow.

> Typical result: GTA III on an R36S went from **~23 fps (GLES)** to a **locked 60 fps (Vulkan)**.

## 🚀 Projects

| | Project | What it is |
|---|---|---|
| 🧱 | [**librw-vulkan**](https://github.com/Polarrrris/librw-vulkan) | RenderWare reimplementation with a Vulkan version of the GL3 platform |
| 🌴 | [**reVC-Vulkan**](https://github.com/Polarrrris/reVC-Vulkan) | GTA Vice City (reVC) on Vulkan, optional 30 Hz gameplay + high-refresh presentation |
| 🏙️ | [**reLCS**](https://github.com/Polarrrris/reLCS) | GTA Liberty City Stories, reverse-engineered, for Linux and handhelds |
| 📦 | [**PortMaster**](https://github.com/Polarrrris/re3-PortMaster): [re3](https://github.com/Polarrrris/re3-PortMaster) · [reVC](https://github.com/Polarrrris/reVC-PortMaster) · [reLCS](https://github.com/Polarrrris/reLCS-PortMaster) | GTA III / Vice City / Liberty City Stories packages using librw-vulkan |
| 🕹️ | [**ppsspp-recompiled**](https://github.com/Polarrrris/ppsspp-recompiled) · [ppsspp](https://github.com/Polarrrris/ppsspp) | Statically recompiled PSP games running on PPSSPP's Core/GPU |
| 🎞️ | [**vcs-ppgpu**](https://github.com/Polarrrris/vcs-ppgpu) | GTA VCS (PSP) game code on PPSSPP's Core and GPU |
| ⚙️ | [**PS2Recomp**](https://github.com/Polarrrris/PS2Recomp) | PlayStation 2 static recompiler & runtime for native PC ports |
| 🦀 | [**pocket-native**](https://github.com/Polarrrris/pocket-native) | Fork with a Vulkan renderer for Mali handhelds |
| 🛠️ | [**singbox-forge**](https://github.com/Polarrrris/singbox-forge) · [editor](https://github.com/Polarrrris/singbox-editor) | sing-box config tooling (TypeScript) |

> All game ports are **bring your own game files** — no copyrighted assets are distributed.

## 🔧 Toolbox

```text
Languages   C · C++ · Rust · Shell · TypeScript · Dart
Graphics    Vulkan · OpenGL ES · SDL2/SDL3 · KMSDRM · Mali (Panfrost / Arm blob)
Targets     R36S · RG DS Plus · Retroid Pocket 6 · ArkOS · PortMaster · Linux desktop
Homelab     Proxmox · LXC · Tailscale · sing-box · Navidrome
```

## 📫 Say hi

Issues and PRs on any of the repos above are welcome — especially bug reports from real devices.

<div align="center">
<sub>🌸 Catppuccin Mocha · made on a Steam Deck running CachyOS</sub>
</div>
