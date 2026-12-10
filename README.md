# D-ARCADE Lightcycle

A 3D lightcycle arena game in the DILARA / D-ARCADE family. The current application combines a grid-based Tron-style survival game with a rendered OpenGL arena, AI opponents, multiple match modes, configurable controls, and optional TCP LAN multiplayer.

This repository contains both the current 3D implementation and the earlier 2D game core. The current entry point is **`tron3d.py`**; the code under `Legacy/` supplies the underlying grid/player rules and preserves the earlier implementation.

## Current features

- **3D arena:** Pygame window with a PyOpenGL-rendered arena, camera system, cycle models, trails, skyline scenery, and crash effects.
- **Grid-based survival rules:** cycles leave persistent walls; collisions with trails or arena boundaries eliminate a cycle. A crashed cycle's trail is removed.
- **Match modes:**
  - `NORMAL` — one human against three AI cycles.
  - `PVP` — local human-versus-human play.
  - `POWER PLAY` — unlockable abilities layered onto the survival rules.
- **AI opponents:** selectable AI behaviour styles, including `ARCADE 1982` and `HUNTER`.
- **Power Play abilities:** unlocks include boost, jump, double jump, air turn, all-boost, all-jump, shield, brake, and trail purge. Abilities unlock through score progression.
- **Match configuration:** human/bot counts, arena size, movement speed, turning response, camera, and key bindings.
- **Input options:** keyboard and detected joystick/gamepad support.
- **Persistent local data:** player name, settings, and high scores are stored locally.
- **LAN multiplayer:** a host-authoritative match can be hosted or joined over a local network.

## Requirements

- Python 3
- Pygame
- PyOpenGL

Install the runtime packages:

```bash
python -m pip install pygame PyOpenGL
```

The application uses the system's OpenGL implementation and requires a desktop environment capable of creating an OpenGL context. The bundled OBJ/STL model loader is implemented in the project; it does not require an additional mesh package.

There is currently no `requirements.txt`, `pyproject.toml`, or automated test suite in the repository. The exact minimum supported Python, Pygame, and OpenGL versions have not been declared.

## Run

From the repository root:

```bash
python tron3d.py
```

The game starts in its local menu by default.

### LAN host / join

Host a match:

```bash
python tron3d.py --host --port 50777
```

Join a host by IP address:

```bash
python tron3d.py --join 192.168.1.100 --port 50777
```

Replace the example address with the host machine's LAN address. The default TCP port is `50777`.

**LAN security:** the current network layer uses newline-delimited JSON over TCP without authentication or encryption. The source explicitly targets trusted home/office networks. Do not expose the game port to the public internet or use this protocol across untrusted networks.

## Controls

The default Player 1 bindings are:

| Key | Action |
| --- | --- |
| `W` / `S` | Steer up / down (camera-dependent) |
| `A` / `D` | Turn left / right |
| `Space` | Jump when available in the selected mode |
| `C` | Switch camera |
| `J` / `L` | Rotate camera left / right |
| `I` / `K` | Adjust camera pitch |
| `=` / `-` | Zoom in / out |
| `0` | Reset camera |
| `R` | Restart round |
| `M` | Toggle minimap |
| `N` | Toggle music |

The in-game controls/settings interface is the authoritative place to inspect or change bindings. Additional local-player seats use their own default key groups; gamepad input is also detected when a joystick is available. In Power Play, unlocked abilities are assigned to number keys.

## Project layout

```text
.
├── tron3d.py                 # Current 3D application and main loop
├── Legacy/
│   └── D-ARCADE-Tron-Lightcycle.py
│                              # Earlier grid/player game core
├── Resource/
│   ├── ai.py                 # AI behaviour wrapper/styles
│   ├── discovery.py          # LAN discovery support
│   ├── frontend.py           # Main menu / front-end
│   ├── gridfont.py           # Grid-based display font
│   ├── lanpage.py            # LAN lobby interface
│   ├── mesh.py               # OBJ/STL model loading
│   ├── modes.py              # Match modes, abilities, spawning, movement
│   ├── music.py              # Music handling
│   ├── net.py                # TCP host/client implementation
│   └── scenery.py            # Arena scenery
├── Models/                   # Lightcycle and scenery meshes
├── Resource/                 # Runtime support modules
├── Screenshots/              # Project screenshots/previews
└── settings.json             # Local settings (created/updated at runtime)
```

The game also writes `highscores.csv` in the repository directory. Local settings and scores are runtime data; back them up separately if you want to preserve them.

## Notes and limitations

- `tron3d.py` is the current launch target. The file in `Legacy/` is still imported as the game-rule core; it is not a separate current 3D launcher.
- The game uses fixed-step grid movement, with configurable movement rates. The 3D presentation interpolates rendering between game updates.
- LAN sessions are host-authoritative, but the transport is intentionally simple and has no identity, password, TLS, or message-signing layer.
- The repository currently includes Python bytecode cache files. They are not required to run the source and should generally be regenerated locally rather than treated as source assets.
- There is no declared automated test suite or dependency lockfile yet.

## D-ARCADE

Lightcycle is one of the standalone games in the DILARA side project D-ARCADE. It is maintained as an independent game repository and is not itself the DILARA desktop shell.
