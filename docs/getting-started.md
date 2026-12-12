# Getting started

## What you need

- Windows 10 or 11, 64-bit.
- A graphics card with DirectX 12 or Vulkan. On integrated graphics the engine starts by itself in
  Low quality.
- About 300 MB of disk space.
- [Git](https://git-scm.com), only to install [packages](packages.md).

There is no build for Linux or macOS yet.

## Install

1. Open the [latest release](https://github.com/Nekuzaky/solstice-engine-releases/releases/latest)
   and download `solstice-…-windows.zip`.
2. Extract it into a folder of your own, for example `Documents\Solstice`. Avoid `Program Files`:
   the engine could not update itself there.
3. Run `solstice-editor.exe`.

The program is not signed, so Windows SmartScreen may stop it the first time: **More info**, then
**Run anyway**. Only do this for a file downloaded from this repository.

| File | What it is |
| --- | --- |
| `solstice-editor.exe` | The editor |
| `solstice-player.exe` | Runs the games you export. Keep it next to the editor |
| `update.json` | The address where the editor looks for new versions |
| `LICENSE`, `THIRD_PARTY_LICENSES.txt` | The licenses |

To uninstall, delete the folder. Your projects are elsewhere, and settings are in
`%APPDATA%\Solstice Engine`.

## Create a project

The welcome screen lists your projects and creates new ones. Type a name, choose **3D** or **2D**,
and click **Create project**. The editor opens on a first scene: a ground, a cube, a sphere, a sun
and a camera in 3D; a square, a ground and a flat camera in 2D.

Press **Play** or F5 to run the scene, and F5 again to stop.

> The download does not include ready-made materials or models yet, so **Include starter materials**
> has no effect. See [adding materials](rendering.md#materials) and [importing models](animation.md).

## Next

- [Your first 3D game](first-3d-game.md), about ten minutes
- [Your first 2D game](first-2d-game.md), about five minutes
- [The editor](editor.md): window, controls, shortcuts

## Updates

When the welcome screen opens, it checks whether a newer version exists. If so, **Update to …**
appears at the bottom left: one click downloads it, checks that the file is intact, replaces the
programs and restarts. Projects are not touched.

From a terminal, `solstice-editor --update` does the same without a window. To stay on a version
and never check, delete `update.json`. Games you exported do not update: export them again.

---

[Documentation index](README.md)
