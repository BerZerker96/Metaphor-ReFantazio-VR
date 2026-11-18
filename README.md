<div align="center">

# 🦅 Assassin's Creed Ezio Trilogy VR Mods

**VR for Assassin's Creed II, Brotherhood and Revelations on PC**

Stereo 3D · head and position tracking · first person · in-headset settings panel · any OpenXR headset

![version](https://img.shields.io/badge/version-0.9.2-c0392b) ![games](https://img.shields.io/badge/games-AC%20II%20%7C%20Brotherhood%20%7C%20Revelations-222) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>

---

## 📦 Install

1. Open the folder for your game and copy everything inside its `mod` folder next to the game's exe.

   | Folder | Game exe |
   |---|---|
   | `Assassins Creed II` | `AssassinsCreedIIGame.exe` |
   | `Assassins Creed Brotherhood` | `ACBSP.exe` |
   | `Assassins Creed Revelations` | `ACRSP.exe` |

2. Start your VR software (SteamVR, Pimax Play, Virtual Desktop, Oculus …), then start the game. VR starts by itself.

Works with any store version (Ubisoft Connect, Steam, GOG, retail). To uninstall, delete the copied files.

---

## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | Open / close the VR panel |
| `Space` or `F9` | – | Recentre the view |
| `End` | – | First person on / off |
| `Delete` | – | Screenshot |
| `F8` | – | Switch stereo / head-tracked mono / flat screen |

The view also recentres by itself once, 30 seconds into gameplay.

---

## 🥽 Your headset is set up automatically

The mod reads your headset's field of view and recommended resolution. It sets the shape and resolution of the game's picture to match, so the picture fills your view at the sharpness your VR software asks for. If you change your VR software's resolution or supersampling setting, the mod follows it.

- The first time you use a new headset, the mod measures it and saves the result. Everything is exact from the next launch.
- The game's field of view is widened to your headset's, so nothing is cut off at the edges and nothing pops in as you turn your head.
- Want it sharper? Raise **Display > Render resolution** in the VR panel (for example 1.25). Want more fps? Lower it.

---

## 👀 Stereo methods

These games draw one picture per frame, so the mod draws the eyes in turn: left, right, left, right. Pick the method you like in **View > Stereo method**. You can switch while playing.

| Method | What it does |
|---|---|
| **Alternate eye (AER)** | The default. The game runs exactly as normal. |
| **Same-tick AER (even clock)** | Like AER, but every frame moves the game forward by exactly the same step. Motion is more even, and the depth of moving things stays steadier. |
| **Same-tick classic (0.8.8)** | The older method: the second eye of each pair reuses the first eye's camera. |

**More fps per eye:** set **Engine > Frame limit** to **Headset refresh ×2**. Each eye then gets the full headset rate, if your PC can render twice that fps.

**Headset smoothing (Pimax Smart Smoothing, SteamVR Motion Smoothing, ASW):** these normally stay off with the mod, because it feeds the headset at its full refresh rate. To use them, turn on **Engine > Headset smoothing**, restart the game, and turn smoothing on in your VR software too.

---

## ✨ What you get

- **Real 3D with head tracking.** Your head moves the game's own camera, so the game draws everything you look at, with no pop-in.
- **Full field of view,** with a soft, blurred fill at the very edges and auto zoom in narrow cutscene shots.
- **Shadows across the whole view** (Brotherhood, Revelations) and **no depth-of-field blur**.
- **Built-in first person** (`End`), with adjustable eye height and position.
- **Decoupled pitch:** the camera stays level and you look up and down with your head (less motion sickness).
- **Max draw distance and detail, 4096 shadows, intro videos skipped.**
- **Smooth frame pacing:** a frame cap at your headset's refresh rate, a short GPU queue for low lag, and no Windows throttling.
- **Menus and videos** on a flat virtual screen.
- **Safe with speed hacks:** they change only the game, never the VR timing.

---

## 🧰 VR panel (`Insert` / `L3 + R3`)

| Page | What's there |
|---|---|
| **View** | VR mode, stereo method, world scale, edge fill, auto zoom, recentre, auto recentre |
| **Camera** | Decoupled pitch, camera offsets, first person (eye height, offsets) |
| **HUD** | HUD size and position |
| **Display** | Resolution, aspect ratio, screenshots *(restart)* |
| **Engine** | Frame limit, GPU frames ahead, headset smoothing, field of view, draw distance, shadows, depth of field |
| **Screen** | Flat screen size and distance, panel size and opacity |

Settings are saved in the config file next to the game exe (`ac2vr_config.txt`, `acbvr_config.txt` or `acrvr_config.txt`). Delete that file to get the defaults back.

---

## ❓ Problems?

- **No picture in the headset:** start your VR software before the game, and make sure it is the active OpenXR runtime.
- **Low fps or stutter:** lower **Display > Render resolution** (0.8 helps a lot), or set the frame limit to 60.
- **Jumps, climbing or timed missions act up:** these games were built for 60 fps; set **Engine > Frame limit** to 60.
- **Anything else:** the mod writes a log next to the game (`ac2vr.log`, `acbvr.log` or `acrvr.log`). Send it with your report. Every 10 seconds it records fps, frame times, hitches and what limits the frame rate.

---

## 🏗️ Building

Each game folder's `source` folder holds the full source. Build with MinGW-w64:

- `scripts/build.sh` builds AC II, `GAME=acb scripts/build.sh` builds Brotherhood, `GAME=acr scripts/build.sh` builds Revelations.
- `OPENXR_SDK=<OpenXR-SDK source> scripts/build_host.sh` builds `XrBridgeHost_smooth.exe`.

Technical details are in `NOTES.md`, and the history is in `CHANGELOG.txt`.

---

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | Dragon Age II VR framework these mods are built on: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **Sergeanur** | EaglePatchAC2: draw distance, shadow and intro patches (MIT) |
| **HenryPDT** | AC-Definitive: game structures, camera and player data, FPS unlock site, Brotherhood intro skip |
| **Paul44** | AC II Cheat Engine table: player and camera pointer chains |
| **RototRobot** | Tomb Raider: Legend VR: head pose on the engine camera, culling research |
| **junglejuz** | Batman Arkham VR mods: first-person camera placement and lean clamp idea |
| **MonsterDeadWood** | Assassin's Creed (AC1) VR mod: the first-person method |
| **praydog / UEVR** | The synchronized-sequential AER idea that started the same-tick work |
| **ACR-3D-6DOF** | Confirmed the camera field of view in Revelations |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Sean Barrett** | stb_image_write (MIT / public domain) |
| **Khronos Group** | OpenXR (Apache 2.0) |

<sub>Assassin's Creed is a trademark of Ubisoft Entertainment. These are unofficial fan mods with no game files included. You need your own copy of each game.</sub>
