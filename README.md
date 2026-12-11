# Dirt Town VR

An unofficial VR mod for [Dirt Town](https://store.steampowered.com/app/5275590/). It provides real
stereo 3D with head tracking through OpenXR. The menu and HUD float on a panel in front of you, with a cursor.

You play with mouse and keyboard (or a gamepad/joystick) as usual; the headset is your eyes.

> Early release, not affiliated with the game's developer. It hooks the game's rendering, so a game
> update can break it. Back up your saves.

## What you get

- Full stereo with 6DoF head tracking, in the cab and in third person.
- The game's culling follows your head, so the world doesn't pop in when you look around.
- The game renders at your headset's resolution, whatever your window size.
- The menu and HUD are on a panel in VR, with a cursor dot. They also show on the monitor as usual.
- The monitor shows the left eye.
- Works in multiplayer, and the other players don't need the mod: it only changes what your own PC draws.

## Requirements

- Dirt Town on Steam, running on Direct3D 12 (the default).
- An OpenXR runtime:
  - **Windows:** SteamVR, Virtual Desktop or Meta Quest Link, set as the active OpenXR runtime.
  - **Linux:** Proton with an OpenXR runtime such as WiVRn, Monado or SteamVR.

Tested on game build 27290801 (Steam, 2026-12-11) with a Quest 3: Virtual Desktop on Windows,
WiVRn on Linux. Other headsets and runtimes should work but haven't been tried.

## Install

1. Download `dtvr_sdl3.dll` from the [latest release](https://github.com/even44/dirt-town-vr-releases/releases/latest).
2. Put it in the game folder, next to `dirttown.exe`. In Steam: right-click Dirt Town → Manage → Browse local files.
3. Set the Steam launch options (right-click Dirt Town → Properties → Launch options):

   **Windows:**
   ```
   cmd /c "set "SDL3_DYNAMIC_API=dtvr_sdl3.dll" && %command%"
   ```
   Keep the inner quotes: without them `set` stores a trailing space and the mod isn't loaded.

   **Linux, WiVRn** (one line):
   ```
   PRESSURE_VESSEL_FILESYSTEMS_RW=$XDG_RUNTIME_DIR/wivrn/comp_ipc PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1 SDL3_DYNAMIC_API=dtvr_sdl3.dll %command%
   ```
   **Linux, other runtimes:** `SDL3_DYNAMIC_API=dtvr_sdl3.dll %command%`, plus whatever your
   runtime needs so Proton can reach it.

4. Start your VR runtime first, then the game.

To uninstall, delete `dtvr_sdl3.dll` and clear the launch options.

## First start

1. Look straight ahead and press **F7** to recentre.
2. In the game's settings, set **UI scale** and **HUD scale** to the number for your headset in
   the table under *Settings* (150 for Quest 3). Otherwise the menus are tiny.
3. If the frame rate is low, lower the game's **render scale**.
4. If the world feels too big or too small, use **F5/F6**.
5. If the menu panel feels too wide or too narrow, use **F3/F4**.

## Keys

| Key | What it does |
|-----|--------------|
| F7  | Recentre (where you look becomes forward) |
| F5 / F6 | World scale down / up (10% per press) |
| F3 / F4 | Menu/HUD panel narrower / wider |

All keys can be rebound in `dtvr.ini`.

## Settings: `dtvr.ini`

The file is created in the game folder on the first start, with a comment on every setting. Edit
it with the game closed. F3 to F6 save their changes to it.

| Setting | Default | |
|---------|---------|---|
| `vr` | 1 | 0 = mod off (the game runs normally) |
| `scale` | 0.8 | World scale. Below 1, the world feels bigger |
| `ui_width` / `ui_dist` / `ui_y` | 3.0 / 1.5 / -0.1 | Panel width, distance and height, in metres |
| `cull` / `cull_margin` | 1 / 10 | Culling follows the head; extra degrees of margin |
| `aim` | 1 | Spray-can aim box drawn where you aim, in the world (0 = on the panel) |
| `names` | 1 | Name tags drawn over the other players, in the world (0 = on the panel) |
| `render_width` / `render_height` | 2541 / 2208 | Game render size (Quest 3) |
| `key_*` | F3 to F7 | Key bindings, as SDL key names (`F7`, `Home`, `Keypad 5`, ...) |

Pick your headset and copy its numbers. Put the two render numbers in `dtvr.ini`. Set the UI
scale and HUD scale in the game's own settings menu:

| Headset | `render_width` | `render_height` | Game UI scale and HUD scale |
|---------|---------------:|----------------:|----------------------------:|
| Quest 3 | 2541 | 2208 | 150 |
| Quest 2 / Quest Pro | 2210 | 1920 | 130 |
| Pico 4 | 2486 | 2160 | 145 |
| Valve Index | 1841 | 1600 | 110 |
| PSVR2 (PC adapter) | 2348 | 2040 | 140 |
| Vive Pro 2 | 2817 | 2448 | 165 |
| Bigscreen Beyond 2 | 2946 | 2560 | 175 |

Text too small or too big? Change the game's UI scale and HUD scale until it feels right.
Game too slow? Lower the game's **render scale**. Leave `dtvr.ini` alone for that.

## Known issues

- Name tags sit on top of everything, like in the flat game, so walls don't hide them.
- If another player stands right in line with your own character, their tag can drop back to the
  panel for a moment.

## Troubleshooting

`dtvr_log.txt` in the game folder records what the mod did. Look for lines starting with `xr:`.

- **No picture in the headset:** start the VR runtime before the game. On Windows, check that it is
  set as the active OpenXR runtime.
- **Things pop in at the edges of your view:** look for a `cull:` line in the log. The culling hook
  is found by signature. If a game update moves it, the mod keeps working, but culling follows the
  game's camera again.
- **The game doesn't start:** check that `%command%` appears exactly once in the launch options.

## How it works

Dirt Town loads SDL3 from a DLL when `SDL3_DYNAMIC_API` is set. `dtvr_sdl3.dll` is SDL 3.4.16
with hooks added:
- It records each frame's scene render passes and replays them once per eye, using the
  headset's view and projection.
- It hands the eye images to OpenXR through the game's own D3D12 device.

Built from SDL (zlib license).

## Other Dirt Town VR mods

Two other mods do the same job in different ways. Pick whichever suits you; don't install more than one.

- [Laffer/DirtTownVR](https://github.com/Laffer/DirtTownVR): Windows, with a launcher, an in-headset
  settings menu, first person on foot, foveated rendering and SimHub output.
- [ecke101/dirttown-vr-mod](https://github.com/ecke101/dirttown-vr-mod): Windows and Linux, with
  VR controller support (driving, blade/bucket, menus) and its own launcher. It also supports the demo.

## Feedback

Bugs and questions go in [Issues](https://github.com/even44/dirt-town-vr-releases/issues). Attach
`dtvr_log.txt` and say which headset and VR runtime you use.
