# Command line

```powershell
.\solstice-editor.exe --project "C:\Games\My game" --play
```

| Option | Effect |
| --- | --- |
| a `.json` path | Opens that scene, and its project |
| `--project <folder>` | Opens a project |
| `--hub` | Shows the welcome screen. So does no option at all |
| `--play`, `--title` | Starts the game, or starts it from its title screen |
| `--host`, `--join <address>` | With `--play`: hosts a multiplayer game, or joins one |
| `--select <name>` | Selects an object |
| `--edit <script>` | Opens a script in the code editor |
| `--interface`, `--packages` | Opens the interface designer or the packages window |
| `--animator`, `--animation`, `--graph` | Opens that tab of the bottom panel |
| `--export <folder>` | Exports the game into that folder |
| `--size 1600x900` | Size of the window |
| `--quality low`, `high` or `ultra` | Rendering quality |
| `--resolution 75` | Rendering resolution, in percent |
| `--screenshot <file>` | Saves a picture after a few seconds, then quits |
| `--benchmark` | Measures the speed and the cost of each effect |
| `--record <folder> <seconds>` | Saves the game image by image, at 30 per second, without the panels |
| `--orbit x,y,z,radius,height,angle,speed` | With `--record`: turns the camera around a point |
| `--update` | Installs the latest version without a window. Must be the first option |

Exported games accept `--host`, `--join <address>` and `--screenshot <file>`.

---

[Documentation index](README.md)
