<div align="center">

# Polaris

**I decompile Rockstar's PS2-era games and bring them to modern PCs as native programs.**

<img src="https://img.shields.io/badge/Decompilation-cba6f7?style=for-the-badge&logoColor=11111b" />
<img src="https://img.shields.io/badge/C%2B%2B-89b4fa?style=for-the-badge&logo=cplusplus&logoColor=11111b" />
<img src="https://img.shields.io/badge/Vulkan-f38ba8?style=for-the-badge&logo=vulkan&logoColor=11111b" />
<img src="https://img.shields.io/badge/Linux-a6e3a1?style=for-the-badge&logo=linux&logoColor=11111b" />
<img src="https://img.shields.io/badge/Windows-fab387?style=for-the-badge&logoColor=11111b" />

▶ **[I Rebuilt Every PS2-Era GTA from Decompiled Code](https://www.youtube.com/watch?v=6JBprx7iXtk)** · [YouTube channel](https://www.youtube.com/channel/UCMYBTVG72i9_bZdXw0xABPg)

</div>

---

## Decompiled by me

Not emulated and not recompiled: readable C++, written from the machine code of the original and compared with it function by function.

| Game | From | Functions that match the original | Runs on | |
|---|---|---|---|---|
| **GTA: Vice City Stories** | PS2 | all 8,607 | Windows, Linux, Steam Deck | [**reVCS**](https://github.com/Polarrrris/reVCS) · [download](https://github.com/Polarrrris/reVCS/releases) |
| **GTA: Liberty City Stories** | PS2 | all 4,993 | Windows, Linux, Steam Deck | [**reLCS**](https://github.com/Polarrrris/reLCS) · [download](https://github.com/Polarrrris/reLCS/releases) |
| **Bully: Scholarship Edition** | Wii | all 34,684 | Linux, Steam Deck | [**reBully**](https://github.com/Polarrrris/reBully) · [download](https://github.com/Polarrrris/reBully/releases) (test version) |

"Match" means that the code compiles to the same instructions as the original. For the two GTA games, GitHub checks this again after every change.

All three keep the game at its original 30 steps a second and draw the pictures in between, so it looks smooth on a fast screen and the game still runs at the right speed.

## Built on the work of others

These games were decompiled by other people. I gave them a Vulkan renderer, smooth high frame rates, an optional PS2 look, and import from the PS2 disc.

| Game | Based on | |
|---|---|---|
| **GTA III** | [re3](https://github.com/nosro1/re3) | [**re3-Vulkan**](https://github.com/Polarrrris/re3-Vulkan) · [download](https://github.com/Polarrrris/re3-Vulkan/releases) |
| **GTA: Vice City** | [reVC](https://github.com/nosro1/re3) | [**reVC-Vulkan**](https://github.com/Polarrrris/reVC-Vulkan) · [download](https://github.com/Polarrrris/reVC-Vulkan/releases) |
| **GTA: San Andreas** | [sa_modern](https://github.com/Almamu/sa_modern) | [**reSA**](https://github.com/Polarrrris/reSA) · [download](https://github.com/Polarrrris/reSA/releases) |

All three are test versions for Windows, Linux and the Steam Deck.

## Behind them

- [**librw-vulkan**](https://github.com/Polarrrris/librw-vulkan): the renderer that all six games share. It is [librw](https://github.com/aap/librw), the open replacement for RenderWare, with a Vulkan backend.
- [**game-tests**](https://github.com/Polarrrris/game-tests): plays the five GTA games by itself, mission by mission, and looks for crashes.

<details>
<summary>Older projects</summary>

<br>

- [ppsspp-recompiled](https://github.com/Polarrrris/ppsspp-recompiled) and [vcs-ppgpu](https://github.com/Polarrrris/vcs-ppgpu): statically recompiled PSP games on PPSSPP's core
- [pocket-native](https://github.com/Polarrrris/pocket-native): fork of [whovian64/pocket-native](https://github.com/whovian64/pocket-native) with a Vulkan renderer for Mali handhelds
- [reLCS-Legacy](https://github.com/Polarrrris/reLCS-Legacy): the previous reLCS, based on [reLCS-PS3](https://github.com/stingziz0u/reLCS-PS3)
- [singbox-forge](https://github.com/Polarrrris/singbox-forge) and [singbox-editor](https://github.com/Polarrrris/singbox-editor): tools for sing-box configurations

</details>

## Help wanted

You need your own copy of each game; nothing here contains game files.

**I work on Linux, so reports from real Windows PCs help the most.** If something breaks, open an issue in the game's repository. One sentence and `log.txt` are enough.

## Want to play on a handheld?

**[PortMaster-Ports](https://github.com/Polarrrris/PortMaster-Ports)** has all five GTA games for ARM handhelds. I play them on the R36S; other devices are untested.

1. Put [`010_polarrrris.source.json`](https://github.com/Polarrrris/PortMaster-Ports/releases/latest) into the `config` folder inside PortMaster's folder.
2. Start PortMaster with Wi-Fi on and install the game from the list.
3. Copy the image of your own American PS2 disc into the game's folder in `ports` and start it.

<details>
<summary>Or download the games here, without the source</summary>

<br>

| Game | Download | Needs and settings |
|---|---|---|
| **GTA III** | [gta3.zip](https://github.com/Polarrrris/re3-PortMaster/releases/latest/download/gta3.zip) | [re3-PortMaster](https://github.com/Polarrrris/re3-PortMaster) |
| **GTA: Vice City** | [gtavc.zip](https://github.com/Polarrrris/reVC-PortMaster/releases/latest/download/gtavc.zip) | [reVC-PortMaster](https://github.com/Polarrrris/reVC-PortMaster) |
| **GTA: San Andreas** | [gtasa.zip](https://github.com/Polarrrris/reSA-PortMaster/releases/latest/download/gtasa.zip) | [reSA-PortMaster](https://github.com/Polarrrris/reSA-PortMaster) |
| **GTA: Liberty City Stories** | [relcs.zip](https://github.com/Polarrrris/reLCS-PortMaster/releases/latest/download/relcs.zip) | [reLCS-PortMaster](https://github.com/Polarrrris/reLCS-PortMaster) |
| **GTA: Vice City Stories** | [gtavcs.zip](https://github.com/Polarrrris/reVCS-PortMaster/releases/latest/download/gtavcs.zip) | [reVCS-PortMaster](https://github.com/Polarrrris/reVCS-PortMaster) |

Unzip it into `roms/ports/`, then go on with step 3.

</details>

This is an unofficial source: please report problems to me, not to PortMaster.

<div align="center">
<sub>Unofficial fan projects, not connected to Rockstar Games or Take-Two</sub>
</div>
