<div align="center">

# so_long

**A small 2D game developed in C with the MLX42 graphics library.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Graphics](https://img.shields.io/badge/Graphics-MLX42-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

<div align="center">

**Preview of the game**

</div>

https://github.com/AyoubLafdili/so_long/assets/132847230/73aa3b3b-aa21-4f97-9bc3-206957d679ca

---

## 01 / Overview

This is my first 1337 project, where I explore basic gameplay elements, textures, and sprites. It's a small 2D game inspired by ***Fireboy & Watergirl***, serving as a basic illustration of how 2D games are built.

The player moves through a map, picks up every collectible, then reaches the exit to win. The map is loaded from a `.ber` file.

**Mandatory features**

- Move with `W` `A` `S` `D` or the arrow keys
- Walls block the player
- The move count is printed in the terminal
- Clean exit with `ESC` or the window's close button
- Strict map checks with clear error messages

**Bonus features**

- Enemy patrols: touching one makes you lose
- Animated exit door and a player sprite that faces the direction of movement
- The move count is shown on screen

## 02 / Objectives

- Build a first graphical program with windows, images and events
- Load and draw textures with a graphics library
- Parse and validate a map file
- Check that a path exists with the flood fill algorithm
- Manage memory cleanly, even when the program exits early

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| MLX42 | Window, images, textures and input |
| GLFW | Window backend used by MLX42 |
| libft | My own C library |
| Make + CMake | Builds the project and MLX42 |

## 04 / Project Structure

```text
so_long/
├── mandatory/
│   ├── so_long.h
│   └── src/          # Parsing, path check, drawing, moves, cleanup
├── bonus/
│   ├── so_long_bonus.h
│   └── src/          # Bonus versions + enemies and on-screen text
├── lib/
│   ├── libft/
│   └── MLX42/        # Git submodule
├── maps/             # Example .ber maps
├── textures/         # Game images
└── Makefile
```

## 05 / How It Works

```text
.ber file ─▶ check the map ─▶ flood fill ─▶ draw the tiles ─▶ wait for keys
```

- **Check the map:** it must be rectangular, surrounded by walls, use only valid characters, and have one player, one exit and at least one collectible.
- **Flood fill:** starting from the player, the program marks every tile it can reach. If a collectible or the exit is left unmarked, the map has no valid path and is rejected.
- **Draw:** each character in the map becomes a texture in the window.
- **Move:** each key press moves the player one tile, unless a wall is in the way. Collectibles are picked up on contact, and the exit only works once all of them are collected.

## 06 / Installation

**Requirements:** `cc`, `make`, `cmake`, GLFW

The Makefile looks for GLFW in `/Users/alafdili/.brew/opt/glfw/lib/`, the Homebrew path on the 1337 Macs. Change it to match your machine.

MLX42 is a git submodule, so clone with `--recursive`:

```bash
git clone --recursive git@github.com:AyoubLafdili/so_long.git
cd so_long
make            # builds so_long
make bonus      # builds so_long_bonus
```

## 07 / Usage

```bash
./so_long maps/map.ber
./so_long_bonus maps/map_bonus.ber
```

**Controls**

| Key | Action |
|:----|:-------|
| `W` `A` `S` `D` / arrows | Move |
| `ESC` | Quit |

**Map file (`.ber`)**

```text
1111111111111111111
1P10100001000100001
101000000C000C00011
100000C0000000C0001
1E0010C0C1000000001
1111111111111111111
```

| Char | Meaning |
|:-----|:--------|
| `1` | Wall |
| `0` | Floor |
| `P` | Player start |
| `C` | Collectible |
| `E` | Exit |
| `I` | Enemy (bonus) |

## 08 / Testing

There are no automated tests. Try the maps in `maps/`, then broken ones: not rectangular, not closed, two players, no collectible, or no path to the exit. Each error prints `Error` followed by a message.

## 09 / Challenges

- **Checking the path:** flood fill runs on a copy of the map, so the real map stays untouched for the game.
- **Exiting cleanly:** the game can end in many places (win, lose, `ESC`, error), and every path has to free the map and the MLX42 images.

## 10 / Resources

- [MLX42 documentation](https://github.com/codam-coding-college/MLX42/tree/master/docs)
- [Flood fill algorithm](https://en.wikipedia.org/wiki/Flood_fill)

## 11 / Author

<img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>so_long · 1337 Coding School · 42 Network</sub>

</div>
