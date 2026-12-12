<div align="center">

<img src="docs/images/logo.png" alt="" width="140">

# Solstice Engine

**A game engine and editor for 2D and 3D games.**
Simple to pick up, good-looking by default, and fast: it is written in Rust.

[![Latest version](https://img.shields.io/github/v/release/Nekuzaky/solstice-engine-releases?label=version&color=e4752f)](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
[![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

**[Download](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest)** · **[Documentation](docs/README.md)** · **[Your first game](docs/first-3d-game.md)** · **[Report a problem](https://github.com/Nekuzaky/solstice-engine-releases/issues/new/choose)**

![Adventure, a game made with Solstice Engine](docs/images/adventure.jpg)

</div>

## What it does

- **A complete editor.** Hierarchy with folders, prefabs, several objects at once, undo and redo,
  a command palette, shortcuts you can change, and recovery after a crash.
- **Good-looking by default.** Physical sky, shadows, ambient occlusion, reflections, volumetric fog
  and bloom, in three quality levels, with a resolution that adapts to the computer.
- **Three ways to program.** "When… then…" rules, visual graphs with live values and breakpoints, or
  [Rhai](https://rhai.rs) scripts in the built-in code editor. Changes apply while the game runs.
- **2D and 3D.** Sprites and animated sheets with a flat camera, or terrain, models, physics and
  characters that blend their walk, run and jump animations by themselves.
- **Animation.** State machines, keys on a timeline, cutscenes with camera cuts.
- **Shaders and filters** built with nodes, for an object or for the whole picture.
- **Local multiplayer.** One player hosts, up to seven others join from the title screen. No server.
- **Everything around the game.** Interface designer, title screen, pause, options, controls players
  can change, gamepad, 3D sound, levels, saved games.
- **Export in one click** to a Windows game that runs without the editor.

<table>
  <tr>
    <td width="50%"><img src="docs/images/editor.jpg" alt="The editor, with a character selected"></td>
    <td width="50%"><img src="docs/images/graph.jpg" alt="A visual graph that makes a crate jump"></td>
  </tr>
  <tr>
    <td align="center">The editor</td>
    <td align="center">Visual graphs</td>
  </tr>
  <tr>
    <td><img src="docs/images/2d-editor.jpg" alt="A 2D platformer in the editor"></td>
    <td><img src="docs/images/script-editor.jpg" alt="The built-in script editor"></td>
  </tr>
  <tr>
    <td align="center">2D scenes</td>
    <td align="center">Built-in script editor</td>
  </tr>
  <tr>
    <td><img src="docs/images/showcase.jpg" alt="Columns and lamps at sunset"></td>
    <td><img src="docs/images/horror.jpg" alt="A path to a house in a dark forest"></td>
  </tr>
  <tr>
    <td align="center">Materials and lighting</td>
    <td align="center">A first-person horror game</td>
  </tr>
</table>

The example games in these pictures are not part of the download.

## Install

1. Download `solstice-…-windows.zip` from the [latest release](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest).
2. Extract it into a folder of your own, such as `Documents\Solstice`, not into `Program Files`.
3. Run `solstice-editor.exe`.

It needs Windows 10 or 11 and a graphics card with DirectX 12 or Vulkan. The program is not signed,
so Windows may ask for a confirmation the first time. New versions are offered on the welcome
screen. More in [Getting started](docs/getting-started.md).

## A first script

```rust
fn update(dt) {
    this.vx = 0.0;
    if key("left") { this.vx = -4.0; }
    if key("right") { this.vx = 4.0; }
    if action_pressed("jump") && this.on_ground { this.vy = 5.0; }
}
```

Put it on a cube whose **Physics** is **Character**, press F5, and it walks and jumps. The
[ten-minute tutorial](docs/first-3d-game.md) turns it into a game with coins and a way to win.

## Documentation

| | |
| --- | --- |
| **Start** | [Getting started](docs/getting-started.md) · [First 3D game](docs/first-3d-game.md) · [First 2D game](docs/first-2d-game.md) |
| **Guides** | [Editor](docs/editor.md) · [Rendering](docs/rendering.md) · [Gameplay](docs/gameplay.md) · [Animation](docs/animation.md) · [Interface and sound](docs/interface.md) · [2D](docs/2d-games.md) · [Multiplayer](docs/multiplayer.md) · [Packages](docs/packages.md) · [Exporting](docs/exporting.md) |
| **References** | [Script functions](docs/scripting.md) · [Graph nodes](docs/nodes.md) · [Command line](docs/command-line.md) · [Troubleshooting](docs/troubleshooting.md) |

## Known limits

- Windows only for now.
- The download has no ready-made materials, models or example projects.
- Multiplayer is made for a local network, between players who trust each other.
- Version 0.3 is young: keep copies of your projects, and expect changes.

## Help and support

Read [Troubleshooting](docs/troubleshooting.md), then
[open an issue](https://github.com/Nekuzaky/solstice-engine-releases/issues/new/choose). See also [how to contribute](CONTRIBUTING.md) and the
[security policy](SECURITY.md).

If the engine is useful to you, you can support its development through
[GitHub Sponsors](https://github.com/sponsors/Nekuzaky) or
[Buy Me a Coffee](https://buymeacoffee.com/nekuzaky).

## License

Copyright © 2026 the Solstice Engine authors. All rights reserved: read the [LICENSE](LICENSE). This
repository holds the compiled versions and their documentation; the source code is not public. The
engine is built with [Bevy](https://bevy.org), [Avian](https://github.com/avianphysics/avian),
[egui](https://github.com/emilk/egui), [Rhai](https://rhai.rs) and other libraries, whose licenses are
in `THIRD_PARTY_LICENSES.txt` inside the download.
