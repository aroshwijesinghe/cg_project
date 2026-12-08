# Space Odyssey: Rogue Starship

Defend a starbase in a 2D OpenGL shooter: pick a ship, survive escalating waves, and spend scrap between fights.

A 2D space shooter built with **C++** and **OpenGL (freeGLUT)** for a university Computer Graphics course (Semester 4, University of Moratuwa).

![Language](https://img.shields.io/badge/Language-C%2B%2B11-blue)
![Graphics](https://img.shields.io/badge/Graphics-OpenGL%20%7C%20freeGLUT-green)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

## What it does

You pilot one of three starships and stop enemy waves from reaching the bottom of an 800×600 window. Ships that slip past drain the starbase shields. Destroyed enemies drop scrap credits. Between waves, the Rogue Upgrade Station spends that scrap on weapons (100 scrap, up to level 3), hull repair (30 scrap), and extra shields (50 scrap).

Every fifth wave is a boss. Clearing the Level 1 Heavy Carrier opens the Nebula Zone. Beating the Level 2 Nebula Overlord wins the run. Losing your hull, or letting the base shields hit zero, ends it. Upgrades carry into Level 2.

The loop is a freeGLUT timer at 16 ms, with a double-buffered RGB window and an orthographic projection (`gluOrtho2D`).

## Key features

- Three selectable starships with different speed, hull, and shields
- Two levels: open space, then the Nebula Zone
- Eight enemy types, including the Heavy Carrier and a three-phase Nebula Overlord
- Upgrade shop between waves, plus a HUD for score, scrap, hull, shields, and base shields
- Refract (`F`): reflects enemy shots and damages nearby ships, then waits out a 360-frame cooldown
- Particle explosions, muzzle flashes, thruster flicker, screen shake, and floating combat text
- Scrolling star field, and a nebula background on Level 2
- Main menu, how-to-play screen, pause, level transition, and victory screen
- Hand-written Bresenham lines and midpoint circles, with AABB collision checks covered by unit tests

## Controls

| Key | Action |
|-----|--------|
| `Arrow Keys` / `WASD` | Move ship |
| `Spacebar` | Fire weapons |
| `F` | Refract super power |
| `P` | Pause / Unpause |
| `ESC` | Exit game |
| `1` `2` `3` | Menu selections, ship choice, or shop upgrades |
| `B` | Back to the previous menu |
| `Enter` | Launch the next wave (shop) or start Level 2 |
| `R` | Restart after game over, retry Level 2, or return to the menu after a win |

On the main menu, `1` opens ship select, `2` opens the how-to-play screen, and `3` quits.

## Ship classes

Every ship starts at weapon level 1 (one forward shot). The shop raises that to a twin shot at level 2 and a three-shot spread at level 3. Speed, hull, and shields are what differ at launch. The select screen also shows a weapon label for each hull.

| Ship | Speed | Hull | Shields | Select-screen label |
|------|-------|------|---------|---------------------|
| **Interceptor** | Fast (6.5) | 3 | Weak (2) | Focused |
| **Aegis Tank** | Slow (4.5) | 5 | Heavy (4) | Standard |
| **Vanguard** | Medium (5.8) | 3 | Light (1) | Triple |

Level 1 fields three regular enemies (a basic hull, a shooter, and a faster ship) and the Heavy Carrier on wave 5. Level 2 adds the Phantom, Sentinel, and Wraith, then the Nebula Overlord.

## Graphics

The drawing code is immediate-mode OpenGL, which is the point of the course project:

- Quads, triangles, polygons, and line loops for ships, menus, and HUD bars
- Bresenham's line algorithm and the midpoint circle algorithm, plotted as `GL_POINTS` (used by the Refract ring)
- Alpha blending for particles, thrusters, and the Wraith's fade
- `glTranslatef` / `glRotatef` on the Overlord's spinning turrets
- Axis-aligned bounding boxes for bullets, ships, and scrap

## Project structure

```
├── main.cpp                 Entry point, freeGLUT callbacks, 16 ms loop
├── Game.h / Game.cpp        State, waves, combat, menus, HUD
├── Entities.h / Entities.cpp    Ships, enemies, particles, raster primitives
├── test_suite.cpp           Unit tests for AABB, player bounds, and particles
├── spaceshooter.cbp         Code::Blocks project (Debug and Release)
├── LICENSE                  MIT License
└── README.md                This file
```

## Getting started

### Dependencies

- A C++11 compiler. On Windows, MinGW (g++ 8.1.0 or later), as bundled with Code::Blocks
- **freeGLUT**, **OpenGL**, and **GLU**

Debian/Ubuntu:

```bash
sudo apt install g++ freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev
```

### Code::Blocks

1. Open `spaceshooter.cbp`
2. Press `F9` to build and run

The project links `freeglut`, `opengl32`, and `glu32`.

### Command line

Windows (MinGW):

```bash
g++ main.cpp Game.cpp Entities.cpp -o spaceshooter.exe -lglut32 -lopengl32 -lglu32 -std=c++11
```

If `g++` is not on `PATH` and you use the Code::Blocks MinGW:

```bat
set PATH=C:\Program Files\CodeBlocks\MinGW\bin;%PATH%
```

Linux:

```bash
g++ -std=c++11 -Wall main.cpp Game.cpp Entities.cpp -o spaceshooter -lGL -lGLU -lglut
./spaceshooter
```

### Unit tests

The suite checks AABB overlap, player movement clamped to the window, and particle updates. It links freeGLUT because the entity code does, and it does not open a window.

Windows (MinGW):

```bash
g++ test_suite.cpp Entities.cpp -o run_tests.exe -lglut32 -lopengl32 -lglu32 -std=c++11
.\run_tests.exe
```

Linux:

```bash
g++ -std=c++11 -Wall test_suite.cpp Entities.cpp -o run_tests -lGL -lGLU -lglut
./run_tests
```

## Team

University of Moratuwa — Semester 4, Computer Graphics course.

- Arosh Wijesinghe
- Chamathka Ranathunga
- Kaushani Rasadika
- Shen Sandaru
- Vibhath Kalsara

## License

This project is licensed under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.
