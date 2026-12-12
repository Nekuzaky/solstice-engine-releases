# Troubleshooting

| Problem | What to check |
| --- | --- |
| The scripts of an object do nothing | An object runs its script, or its graph, or its rules: only one. Errors are in the **Console** tab |
| A graph node is outlined in red | Hover it: the tooltip says why. A loop of white wires needs a **Delay** |
| An animation name is not found | The Console lists the names the model has. Names are matched without case |
| A clip does not move anything | Tracks find objects by name: check that the names still exist |
| Text shows squares | The font does not have these characters: put another font in `assets/fonts` |
| A package does not install | Git must be installed and the address must open in a browser |
| Exporting says the player is missing | Put `solstice-player.exe` back next to the editor |
| The image is slow | Lower **Quality** or **Resolution** at the top right |
| Windows blocks the program | It is not signed: **More info > Run anyway**, for a file from this repository only |
| "Could not check for updates" | No connection, or GitHub cannot be reached. The editor works without it |
| The update fails | The engine folder must be writable: move it out of `Program Files` |
| Nobody finds my multiplayer game | Same network, and Windows must allow the game through the firewall. Typing the address shown on the host also works |
| The editor closed by itself | Open the scene again: it offers to recover your changes. Then [report it](https://github.com/Nekuzaky/solstice-engine-releases/issues/new/choose) |

## Where things are

| What | Where |
| --- | --- |
| Settings, shortcuts, list of projects | `%APPDATA%\Solstice Engine` |
| Options and saved games of a game | `%APPDATA%\<name of the game>` |
| Copies of the scene being edited | The `autosave` folder of the project |

## Questions

**Does it work on Linux or macOS?** There is no download for them yet.

**Is it open source?** No. This repository holds the compiled versions and their documentation.

**Can I write game code in Rust?** Not in this version: games use [Rhai](scripting.md) scripts, graphs
or rules.

**Can I sell a game made with it?** See the [LICENSE](../LICENSE): ask for permission first.

## Glossary

| Word | Meaning |
| --- | --- |
| Asset | A file the game uses: model, picture, sound, script |
| Scene | A level: a list of objects, with its sky and its interface |
| Object | Anything placed in a scene |
| Prefab | A reusable object whose copies stay linked |
| Animator | A state machine that chooses which animation plays |
| Clip | An animation made of keys on a timeline |
| Key | A value at a precise time in a clip |
| Graph | A visual script made of nodes and wires |
| Rule | A "when… then…" line of the Behavior section |
| Trigger | A physics body that detects without blocking, or an animator parameter used once |
| Widget | An element of the game interface: text, image, button, gauge, panel |

---

[Documentation index](README.md)
