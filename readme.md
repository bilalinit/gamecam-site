# Gamecam — Camera Navigator CHAIN

**Game-style first-person camera control for After Effects.**

Fly through your 3D scenes with WASD + mouse, just like a video game. The plugin records your movement as editable keyframes on the timeline — no more manually placing hundreds of position and rotation keyframes.

![After Effects 2020+](https://img.shields.io/badge/After%20Effects-2020%2B-blue)
![Windows](https://img.shields.io/badge/platform-Windows-0078D4)
![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C)

---

## What It Does

Traditional camera animation in After Effects means:
- Manually setting position keyframes at different times
- Manually setting rotation keyframes for each axis
- Trying to imagine what the camera path looks like
- Spending hours tweaking timing and easing

**Gamecam replaces all of that.** You click START, fly through your scene with game controls, and the plugin generates smooth keyframes automatically. When you're done, the keyframes are on the timeline — fully editable like any normal AE animation.

### Key Features

- **FPS-style navigation** — WASD movement + mouse look in your AE viewport
- **Auto-keyframing** — Movement is recorded as position and rotation keyframes in real time
- **Manual snapshots** — Insert a keyframe at the current time with one click
- **Chain motion system** — Stack multiple independent motion segments on top of each other
- **Speed & sensitivity controls** — Adjust movement speed and mouse sensitivity from the panel
- **Draft mode** — Auto-switches to quarter resolution during navigation for performance
- **Camera selection** — Dropdown to pick which camera to control
- **Undo support** — All operations grouped for clean undo

---

## The Chain System

The standout feature. Instead of one continuous camera path, you create **multiple motion segments** stacked on top of each other:

```
Motion 3 (Purple)  ← Active motion, you're flying this
  Motion 2 (Green)  ← Frozen, keyframes locked
    Motion 1 (Red)  ← Frozen, keyframes locked
      Camera
```

Each motion is an independent animation segment with its own color label. This lets you:
- Build complex multi-stage camera movements piece by piece
- Edit one segment without affecting others
- Create different speeds or styles for each part of the path
- Chain together flythroughs of different areas in one shot

Under the hood, each motion is a YAW/PITCH null pair. The two-null approach prevents gimbal lock when looking straight up or down.

---

## Controls

| Input | Action |
|-------|--------|
| **W** | Move forward |
| **S** | Move backward |
| **A** | Strafe left |
| **D** | Strafe right |
| **Q** | Move down |
| **E** | Move up |
| **Shift** (held) | Sprint (2× speed) |
| **Mouse drag** | Look around |
| **ESC** | Stop navigation |

Speed and mouse sensitivity are adjustable via sliders in the panel.

---

## Quick Start

1. Open a composition with 3D layers
2. Open the panel: **Window → Extensions → Camera Navigator CHAIN**
3. Create a camera (or use an existing one)
4. Click **START**
5. Fly through your scene with WASD + mouse
6. Click **[+] Snapshot** to insert keyframes, or enable **Auto-Key** for automatic recording
7. Click **STOP** when done
8. Edit the keyframes on the timeline as needed

---

## Architecture

Three processes communicating via Windows shared memory:

```
┌─────────────────┐    named pipe    ┌──────────────────────┐    shared memory    ┌─────────────────┐
│   CEP Panel      │ ──────────────► │  cameranav_bridge.exe │ ──────────────────► │   Gamecam.aex    │
│   (HTML/JS/CSS)  │                 │   (pipe → SHM bridge) │                     │   (AEGP plugin)  │
└─────────────────┘                  └──────────────────────┘                      └─────────────────┘
```

- **CEP Panel** — Dockable panel in AE's UI. Captures keyboard/mouse input and sends commands.
- **cameranav_bridge.exe** — Standalone Win32 process that translates named-pipe text commands into shared memory reads/writes.
- **Gamecam.aex** — C++ AEGP plugin with an idle hook running at AE's refresh rate. Reads shared memory and manipulates the AE DOM directly via the AEGP SDK.

The hot path (movement/rotation/keyframing) runs entirely in C++ — the panel is just a thin input capture layer.

---

## Installation

See the full guide: [docs/INSTALLATION.md](docs/INSTALLATION.md)

**Quick version:**

1. Right-click `install.bat` → **Run as administrator**
2. Copy `Gamecam.aex` to your AE Plug-ins folder
3. Restart After Effects
4. Open via **Window → Extensions → Camera Navigator CHAIN**

**Requirements:** After Effects 2020+ (tested on 2020, 2023, 2025) · Windows 10/11

---

## Documentation

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Full system architecture and data flows |
| [docs/INSTALLATION.md](docs/INSTALLATION.md) | Install guide (pre-built and from source) |
| [docs/IPC-PROTOCOL.md](docs/IPC-PROTOCOL.md) | Shared memory layout and pipe protocol |
| [docs/CHAIN-MOTION-SYSTEM.md](docs/CHAIN-MOTION-SYSTEM.md) | Null hierarchy, chain operations, keyframe math |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Build, deploy, debug, and extend the plugin |
| [TUTORIAL.md](TUTORIAL.md) | End-user controls and workflow guide |

---

## Building from Source

```bash
# Plugin (Gamecam.aex)
cd aftereffects-camera-nav && mkdir build && cd build
cmake .. -DAEGP_SDK_PATH="C:/AEGP" -G "Visual Studio 17 2022"
cmake --build . --config Release

# Bridge (cameranav_bridge.exe)
cd bridge && mkdir build && cd build
cmake .. && cmake --build . --config Release
```

**Prerequisites:** Visual Studio 2019+ with C++ CMake tools · CMake 3.20+ · After Effects SDK

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for full build instructions.

---

## Project Structure

```
├── aftereffects-camera-nav/       # Main plugin project
│   ├── src/                       # C++ source (7 modules)
│   ├── include/                   # Headers (Config, SharedCommandBuffer, etc.)
│   ├── CEP/com.cameranav.chain/   # CEP panel (HTML/JS/CSS)
│   └── CMakeLists.txt
├── bridge/                        # cameranav_bridge.exe source
│   ├── cameranav_bridge.cpp
│   └── CMakeLists.txt
├── AEGP/                          # Adobe AEGP SDK headers
├── docs/                          # Documentation
├── ARCHITECTURE.md
├── CLAUDE.md
└── TUTORIAL.md
```

---

## License

MIT License
