<div align="center">

<img src="docs/images/logo.png" alt="" width="110">

# Solstice Engine

**A game engine and editor for 3D and 2D games, written in Rust.**
Simple to pick up, good-looking by default, and fast.

[![Latest version](https://img.shields.io/github/v/release/Nekuzaky/solstice-engine-releases?label=version&color=ec7a34)](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest)
![Windows 11](https://img.shields.io/badge/editor-Windows%2011-0078d4)
![Games for Windows, Linux and browsers](https://img.shields.io/badge/games-Windows%20%7C%20Linux%20%7C%20web-3a3f47)
[![License: proprietary](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

**[Download](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest)** · **[Documentation](https://solstice-engine.nekuzaky.com/docs/)** · **[Website](https://solstice-engine.nekuzaky.com/)** · **[Report a problem](https://github.com/Nekuzaky/solstice-engine-releases/issues/new/choose)**

![The editor, with a pool and a metal sphere](docs/images/editor.jpg)

</div>

## What it does

- **A complete editor.** Scene list with folders, prefabs, several objects at once, undo and redo, one bar to search,
  create or ask the AI, versions of a project, several people in the same scene, and recovery after a crash.
- **Good-looking by default.** Physical sky, bounced light, shadows, reflections, water, fog and weather, in three quality
  levels, with a resolution that adapts to the computer.
- **Four ways to program.** "When… then…" rules, visual graphs, [Rhai](https://rhai.rs) scripts with a debugger, or Rust.
  Changes apply while the game runs.
- **Go back in time.** Rewind the game to see what happened, value by value.
- **2D and 3D.** Lights, masks, sprites in parts and tiles that choose themselves, or terrain, models, physics and
  characters that walk, look at you and fall like dolls.
  Cables, liquids, and things that break in stages.
- **Sound** of its own: music on the beat, sounds made with nodes, and an option for headphones.
- **Animation.** State machines, keys on a timeline, cutscenes, and 44 motions ready to use.
- **Playing together**, on a local network or far away.
- **AI agents** can build, test and look at a game with you, over MCP.
- **A free library** of models, materials and sounds, and packages to share your own.
- **Export in one click** to Windows, to Linux, or to a page that runs in a browser.

<table>
  <tr>
    <td width="50%"><img src="docs/images/views.jpg" alt="The scene and the game side by side"></td>
    <td width="50%"><img src="docs/images/rewind.jpg" alt="A wall that falls, seen again in the past"></td>
  </tr>
  <tr>
    <td align="center">The scene and the game side by side</td>
    <td align="center">Going back in time</td>
  </tr>
  <tr>
    <td><img src="docs/images/debugger.jpg" alt="A script stopped on a line, with its values"></td>
    <td><img src="docs/images/2d.jpg" alt="A 2D platformer at night, lit by torches"></td>
  </tr>
  <tr>
    <td align="center">Scripts, with a debugger</td>
    <td align="center">Lights in 2D</td>
  </tr>
</table>

## Install

1. Download [`solstice-setup.exe`](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest/download/solstice-setup.exe).
2. Open it and click **Install**. It does not ask for an administrator.
3. Create your account the first time: it is free and opens in the browser. You stay signed in, the
   editor works 30 days without internet, and the games that you make ask for nothing.

It needs Windows 11 and a graphics card with DirectX 12 or Vulkan. Windows 10 was not tried yet. The program is not signed, so Windows may ask
for a confirmation the first time. New versions are offered on the welcome screen.

What makes games for browsers and for Linux comes from the internet the first time that you export for them.

## A first script

```rust
fn update(dt) {
    this.vx = 0.0;
    if key("left") { this.vx = -4.0; }
    if key("right") { this.vx = 4.0; }
    if action_pressed("jump") && this.on_ground { this.vy = 5.0; }
}
```

Put it on a cube whose **Physics** is **Character**, press F5, and it walks and jumps.

## Documentation

The [documentation](https://solstice-engine.nekuzaky.com/docs/) is on the website: the [editor](https://solstice-engine.nekuzaky.com/docs/the-editor-window.html), the
[scripts](https://solstice-engine.nekuzaky.com/docs/scripts.html), the [graphs](https://solstice-engine.nekuzaky.com/docs/graphs-visual-scripting.html), [Rust](https://solstice-engine.nekuzaky.com/docs/rust.html),
[every setting](https://solstice-engine.nekuzaky.com/docs/every-setting.html), the [exports](https://solstice-engine.nekuzaky.com/docs/exporting-a-game.html) and
[what to do when something goes wrong](https://solstice-engine.nekuzaky.com/docs/troubleshooting.html).

## Known limits

- The editor is for Windows. It makes the games for Linux too, but one with gameplay in Rust needs that code built on a Linux computer.
- Not tried yet: Windows 10, a real phone, a real gamepad, Firefox and Safari.
  [What was tried, and on what](https://solstice-engine.nekuzaky.com/docs/exporting-a-game.html#what-was-tried).
- The example games in these pictures are not part of the download.
- Before version 1.0, expect changes, and keep copies of your projects. The editor makes one by itself when a project
  comes from an older version.

## Help and support

Read [what to do when something goes wrong](https://solstice-engine.nekuzaky.com/docs/troubleshooting.html), then
[open an issue](https://github.com/Nekuzaky/solstice-engine-releases/issues/new/choose). See also [how to contribute](CONTRIBUTING.md) and the
[security policy](SECURITY.md).

If the engine is useful to you, you can support its development through
[GitHub Sponsors](https://github.com/sponsors/Nekuzaky) or
[Buy Me a Coffee](https://buymeacoffee.com/nekuzaky).

## License

Copyright © 2026 the Solstice Engine authors. All rights reserved: read the [LICENSE](LICENSE). This
repository holds the compiled versions; the source code is not public. The
engine is built with [Bevy](https://bevy.org), [Avian](https://github.com/avianphysics/avian),
[egui](https://github.com/emilk/egui), [Rhai](https://rhai.rs) and other libraries, whose licenses are
in `THIRD_PARTY_LICENSES.txt` inside the download.
