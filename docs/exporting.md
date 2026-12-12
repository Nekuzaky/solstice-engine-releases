# Exporting a game

**File > Export game** makes a folder with everything the game needs, and nothing else:

| File | What it is |
| --- | --- |
| `My_game.exe` | The game, named after the project or the scene |
| `game.json` | Its title and its first scene |
| `assets` | Scenes, scripts, sounds, images, and the models and materials that are used |

The folder runs on another Windows computer without installing anything: zip it to share it. The
assets are ordinary files, so players can read them.

`solstice-player.exe` must stay next to the editor, since exported games are made from it.

## Title screen, options and icon

The title screen, its colors and its texts are set in **Details** when nothing is selected. Players
get a pause menu, sound, mouse, graphics, resolution and full screen options, and can change their
controls.

Put a square `icon.png` of 256 pixels or more in `assets` to give the game its own icon.

## Before you distribute a game

- Read the [LICENSE](../LICENSE) of the engine, and ask for permission.
- Copy `THIRD_PARTY_LICENSES.txt` from the engine folder into the game folder: the game contains the
  same libraries, and their licenses ask for it. Exporting does not do it by itself yet.
- Check the licenses of the models, sounds and fonts you used.
- Windows may warn players that the program is not signed.

---

[Documentation index](README.md)
