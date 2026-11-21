<img width="1376" height="768" alt="Gemini_Generated_Image_dc66vgdc66vgdc66" src="https://github.com/user-attachments/assets/4902bede-5fca-4e7c-a171-ca6627a9280b" />


# 🦋 Metaphor: ReFantazio VR (MetaphorVR) 🦋

**Full 6DoF VR for Metaphor: ReFantazio - stereo 3D, head tracking in every camera, first person, a VR menu, any OpenXR headset.**

![version](https://img.shields.io/badge/version-0.7.5--alpha-00d6e8) ![game](https://img.shields.io/badge/game-Steam%20(Windows%20x64)-e2008a) ![OpenXR](https://img.shields.io/badge/OpenXR-any%20runtime-333) ![license](https://img.shields.io/badge/license-GPL--3.0-blue)

![VR menu](docs/menu-preview.png)

---

## 📦 Install

1. Copy `dxgi.dll` and `metaphorvr_config.txt` into the folder with `METAPHOR.exe` (Steam: right-click the game > Manage > Browse local files). Another mod's `dxgi.dll` (ReShade, Special K): rename it to `dxgi_chain.dll` first.
2. Start your VR software (SteamVR, Quest Link / Air Link, Virtual Desktop, Pimax Play, WMR) with it set as the active OpenXR runtime, then start the game. Set the game to **windowed / borderless** and the frame rate to **unlimited**.

Nothing else: no installer, no loader DLL. Every game version is supported (everything is found by signature). Uninstall: delete the two files and the `MetaphorVR` folder.

---

## ✨ Features

- **Real stereo 3D** - synchronized (both eyes from the same game moment), reconstruction, alternate eye, head-tracked mono or a flat virtual screen
- **Head tracking everywhere** - field, towns, dungeons, overworld, battles, real-time cutscenes; the main world camera is always tracked
- **First person** - exploring and in battle, following the character whose turn it is (one-time eye calibration)
- **Headset resolution and FOV** - renders at your headset's size, each eye cut out 1:1; optional exact per-eye rendering for wide / canted headsets
- **Comfort** - level horizon, camera shake filter, idle sway lock, tilted shots levelled, world scale
- **HUD on its own panel** - the game's interface fixed for VR (16:9, not stretched), placed in the room or on your head
- **Foveated rendering (NVIDIA)** - optional variable-rate shading of the 3D scene towards the edges, per eye picture, HUD always sharp
- **Theater mode** - pre-rendered cutscenes play on a big, adjustable screen in a dark theater
- **No cutscene black bars** - the cinematic letterbox is removed (toggle on the HUD tab)
- **VR menu** - 7 tabs styled after the game, mouse with a prism pointer, keyboard or any controller
- **Hotkeys tab** - 30+ functions bindable to keys, mouse side buttons, Xbox pads or any other controller, saved automatically
- **Works with OpenXR API layers** - OpenXR Toolkit, XRNeckSafer, OpenKneeboard and others load like with the official loader

---

## 🎮 Controls

| Keyboard | Gamepad | Action |
| --- | --- | --- |
| `Insert` | hold `L3` + `R3` | VR menu |
| `Home` / `F9` | – | Recentre |
| `End` | – | First person on / off |
| `F6` | – | Virtual screen on / off |
| `F8` | – | Next stereo method |
| `F7` | – | Level horizon on / off |
| `F11` | – | Swap eyes |
| `PgUp` / `PgDn` | – | World scale |
| `F10` | – | Reload the config |
| `Delete` | – | Screenshot: the left eye as a PNG in the MetaphorVR folder |

In the menu: mouse (click, drag, wheel, right click = undo), arrows / D-pad, `Enter` / `A`, `Backspace` / `B`. Every key can be changed and any controller button added on the **Hotkeys** tab. Settings are saved to `metaphorvr_config.txt` when the menu closes.

---

## ❓ Problems?

- **16:9 / low-resolution picture:** the log should show `resolution: asking the game to resize to ...` and `d3d11: ResizeBuffers ...` at the VR size. If not, pick any resolution in the game's display options once with the headset on. Remove MetaphorFix.asi while playing in VR.
- **Nothing in the headset:** check that your VR software is the active OpenXR runtime, then read `MetaphorVR\metaphorvr.log` and `xrhost.log`.
- **HUD stays in the 3D picture:** HUD tab > *Where the UI starts* = *After N draws*.
- **Picture too heavy:** Graphics tab > *Render scale*, or try *Eye picture = Exact eye*.
- **A camera is not head-tracked:** the log names it; Advanced tab > *Cameras head-tracked* = 1 (every camera).
- **Anything else:** send `metaphorvr.log`, `xrhost.log` and `metaphorvr_config.txt` from the game folder.

Technical notes: `docs/ENGINE_NOTES.md`, `docs/FRAMEWORK.md`, `BUILD.md`; changes: `CHANGELOG.md`.

## 🙏 Credits

| Who | What |
| --- | --- |
| **mark-mon** - [Dragon Age 2 VR](https://github.com/mark-mon/dragon-age-2-vr) | The VR framework the mod is built on: XrBridge (OpenXR host) and vrkit (VR menu) |
| **Lyall** - [MetaphorFix](https://github.com/Lyall/MetaphorFix) | The game's resolution / HUD fix sites and values, intro skip (MIT) |
| **BerZerker96** - [Guardians of the Galaxy VR](https://github.com/BerZerker96/Guardians-of-the-Galaxy-VR) | VR mod framework guide, performance manual and the culling / issue notes followed here |
| **jrush64** - [Persona 5 Royal VR](https://github.com/jrush64/Persona5Royal-VR) | Reference for the GFD engine (used as a guide, no code copied) |
| **itsloopyo** - [Metaphor head tracking](https://github.com/itsloopyo/metaphor-refantazio-headtracking) | Reference for the game's camera (used as a guide) |
| **cursey** - [SafetyHook](https://github.com/cursey/safetyhook) | Mid-function hooks (Boost Software License 1.0) |
| **zyantific** - [Zydis](https://github.com/zyantific/zydis) | Disassembler used by SafetyHook (MIT) |
| **Tsuda Kageyu** - [MinHook](https://github.com/TsudaKageyu/minhook) | Function hooks (BSD 2-Clause) |
| **Omar Cornut** - [Dear ImGui](https://github.com/ocornut/imgui) | VR menu drawing (MIT) |
| **Khronos Group** - [OpenXR](https://www.khronos.org/openxr/) | OpenXR headers (Apache 2.0) |
| **NVIDIA** - [NvAPI](https://github.com/NVIDIA/nvapi) | D3D11 variable-rate shading declarations for foveated rendering (MIT) |
| **CeeJay.dk** - SweetFX | LumaSharpen shader idea |

Full licence texts: `THIRD_PARTY_NOTICES.txt`. The mod itself is free software under the **GNU GPL v3** (`LICENSE.txt`).

Metaphor: ReFantazio is a trademark of ATLUS / SEGA. This is an unofficial fan project, not affiliated with or endorsed by ATLUS, SEGA or Valve. No game files are included or modified on disk.
