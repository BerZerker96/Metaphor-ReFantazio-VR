Metaphor VR 0.5.0-alpha  -  VR mod for Metaphor: ReFantazio (Steam, Windows x64)
Built on the DA2 VR framework (XrBridge OpenXR host, vrkit VR menu) following its guides.
=============================================================================================

NOT YET TESTED IN A HEADSET. Built, unit-tested, run under Wine in a stand-in D3D11 app, and
every signature checked against METAPHOR.exe - but nobody has played it yet. The log
(MetaphorVR\metaphorvr.log) is what I need to fix what is wrong.

WHAT YOU GET
* Real VR resolution and shape. The game renders at your headset's own per-eye size and
  aspect ratio (e.g. 2064x2208, not 16:9). Each eye is cut out 1:1 at exactly the headset's
  recommended size and field of view. It switches live when the headset is found - no
  restart, no config edit. render_scale sets the size (live, too).
  The game normally locks its picture to 16:9 (a square-ish VR render would be letterboxed);
  the mod removes that lock while VR is on and keeps the HUD, fades, cut-ins and videos in a
  16:9 band, which is what the HUD panel shows (Graphics > Game fixes).
* Five stereo methods (F8 cycles, VR menu > View):
    synced  both eyes from the same game moment (the game clock waits for the second eye).
            Recommended. The world updates at half your headset rate, both eyes always match.
    recon   one view per frame, both eyes rebuilt from its depth buffer: full frame rate,
            small fringes around close edges.
    aer     alternate eye: every frame a new moment for one eye.
    head    one head-tracked picture for both eyes (no 3D, cheapest).
    screen  the game on a flat virtual screen (F6).
* Head tracking and 3D on every scene camera: towns, dungeons, the open field, battles, events
  and cutscenes (battle and event cameras are aimed a different way than field cameras - both
  are followed). Menu 3D panels (character portraits) are left alone.
* No pop-in at the edges: the game culls with the same view it draws.
* HUD and menus on their own panel in front of you (the game's interface is separated
  from the 3D picture and matted from a white and a black frame).
* Menus, loading screens and videos go to the flat virtual screen automatically.
* Comfort: decoupled pitch (level horizon for the cameras you steer, F7; battle shots keep their
  angle unless you turn on "Level horizon in battles / events"), camera shake filter, idle-sway lock, camera
  offsets, world scale, eye distance, near clip.
* First person (End), everywhere you play:
    towns, dungeons, open field  your view at the hero, facing where the camera faces, horizon
                                 level; the stick turns you as before (every field camera type).
    battle                       on your characters' turns you see from the character in control,
                                 and the view moves to the next character when the turn passes.
                                 Skill animations, the encounter and enemy shots keep the game camera.
  Calibrate once: Camera tab > "Put the eye where my head is" (lean until your eyes are inside the
  character's head, press it - once in the field, once in a battle). In battle the views that wait for
  you (command menu, target choice) are learned; "First person in this battle view" switches a view
  on or off by hand. Cutscenes always keep the game's camera.
* No pause when the window loses focus (the headset takes it), menus at full frame rate.
* In-headset VR menu (Insert or hold L3 + R3): six tabs - View, Camera, HUD, Graphics, Screen,
  Advanced - each split into labelled sections, help text for every option, changes apply live,
  saved on close. Styled to sit with the game's bold menus: dark graphite panel, cyan frame,
  rules and values, magenta selection, angled tabs (an original design - no game art or fonts).
* Frame pacing at your headset's real refresh rate (never halved by motion smoothing),
  LumaSharpen, edge fill, camera-aware reprojection (test option), F12 saves the headset images.
* Version independent: nothing is found by fixed address. Functions are found by searching
  the game's code and the camera's struct offsets are read out of the game's own instructions,
  so a game update that moves things still works. If a search fails after an update, only that
  feature turns off (logged, never a crash); without the camera, the game still shows on the
  virtual screen. Check any exe offline:  python tools\verify_signatures.py METAPHOR.exe

INSTALL
1. Copy ALL files from the zip's mod folder into the folder with METAPHOR.exe
   (Steam: right-click Metaphor: ReFantazio > Manage > Browse local files).
2. Run Metaphor-VR.bat there and choose Install. It copies MetaphorVR-dxgi.dll to dxgi.dll:
   Windows then loads the mod with the game - no ASI loader, no extra program.
   * Another mod's dxgi.dll (ReShade, Special K) is kept as dxgi_chain.dll and still loads.
   * An old MetaphorVR.asi (0.1 / 0.2) is removed; winmm.dll is offered for removal.
   * If the OpenTrack head-tracking mod is installed it offers to switch it off (both
     together double your head motion).
3. Start your VR software (SteamVR, Quest Link / Air Link, Virtual Desktop, WMR, Pimax) and
   make sure it is the active OpenXR runtime, then start the game.
Other .asi mods (MetaphorFix...) in the game folder, scripts\ or plugins\ are loaded by
Metaphor VR itself. With MetaphorFix installed, Metaphor VR uses its resolution / HUD fixes:
set [Fix Resolution] and [Fix HUD] to Enabled = true in MetaphorFix.ini.

GAME SETTINGS
* Frame rate: Unlimited. The mod caps the game at your headset's refresh rate itself
  (a game cap or vsync would fight the synchronized clock).
* Display: Windowed or Borderless (the mod refuses exclusive fullscreen anyway).
* HDR off. Motion blur and depth of field off if the game offers them.
* Play with a gamepad: the mouse pointer lives on the desktop, not in the headset.

KEYS (gamepad: hold L3 + R3 = VR menu)
  Insert          VR menu (D-pad / arrows: select and change, A / Enter, B / Backspace close)
  Home or F9      recentre
  F8              next stereo method          F6   flat screen on / off
  F7              decoupled pitch on / off     End  first person on / off
  F11             swap eyes                    PgUp / PgDn  world scale
  F10             reload metaphorvr_config.txt F12  save the headset images (MetaphorVR\host_*.bmp)

KNOWN LIMITS OF THIS BUILD
* First person: the field eye is the camera's look-at point (about the hero's chest) plus your
  offsets, the battle eye a fixed offset from the turn camera - both need the one-time calibration.
  The characters' bodies are not hidden (push Eye Z forward if you see the inside of a head). The
  field eye follows the camera's smoothing, so it can trail slightly. If a battle view puts you in
  the wrong place, switch first person off for that view ("First person in this battle view").
* The HUD split looks for the first interface draw after the 3D picture reaches the final
  image. If the HUD stays in the 3D picture, the log lists the layers: try HUD tab >
  "Where the UI starts" = After N draws, or the UI layer picker.
* Foveated rendering is not available: the variable-rate shading the guide uses is a D3D12
  feature, and Metaphor is D3D11.
* No motion controllers.

IF SOMETHING GOES WRONG
Send MetaphorVR\metaphorvr.log and MetaphorVR\xrhost.log. They list every signature, the headset,
the render size, and a status block every 10 s (camera, clock, HUD, reconstruction, timing).
Usual first fixes:
  both eyes look the same / depth flickers    Advanced: Frame detection 1 or 2; View: Frame delay 1
  moving things differ between the eyes        View: Synchronized clock lag 1
  walking direction follows your head          Advanced: Head pose only in the picture = on
  a battle / cutscene shows on the flat screen Advanced: Cameras head-tracked = 1 (and send the log)
  a menu's 3D portrait wobbles with your head  Advanced: Cameras head-tracked = 2 (and send the log)
  game too slow                                Graphics: Render scale 0.8, or View: recon / head

UNINSTALL: run Metaphor-VR.bat again and choose Uninstall.

CREDITS
DA2 VR framework (XrBridge, vrkit, guides) by mark-mon. Game fix sites from MetaphorFix by Lyall
(MIT). SafetyHook (cursey, Boost), Zydis (MIT), MinHook (Tsuda Kageyu, BSD-2), Dear ImGui (MIT),
OpenXR loader (Khronos, Apache-2.0), LumaSharpen by CeeJay.dk. Research helped by the Metaphor
head-tracking mod (itsloopyo, MIT) and the Persona 5 Royal VR mod (same GFD engine) - no code
copied from either. Notices: THIRD_PARTY_NOTICES.txt.
Unofficial fan mod, not affiliated with ATLUS or SEGA.
Licence: GNU General Public License v3 or later (LICENSE.txt). The source is in the zip.
