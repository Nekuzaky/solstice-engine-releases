# Changelog

Versions follow [Semantic Versioning](https://semver.org). Before 1.0, a new minor version may change
how existing projects behave: keep a copy of yours.

## [0.5.0] - 2027-01-01

A large version: the engine has its own sound system, runs scripts much faster, and gains 2D physics, cables, liquids and packages.

### Added
- **Grab a body by a place**: `grab` and `release` in scripts and graphs. `hold` then pulls that place with a limited force: crates drag, doors swing from their handle, drawers slide out.
- **Packages kept on your computer**: a package is downloaded once, then **Packages > On this computer** adds it to any project, without the network.
- **A Packages folder in Content**, one folder for each package, shown only in projects that have some.
- **`wait(2)` in the middle of a script**: the function stops there and goes on later with its variables, while the game goes on.
- **Pictures of the scenes** in Check: every scene is drawn and compared with the picture of the last time, and what changed is shown.
- **Mistakes found before playing**: a line of a script that cannot work is underlined while you write, with the reason: an unknown function, a text given in place of a number, a name that is nowhere.
- **Help for scripts in VS Code**: suggestions, remarks, definitions and new names, from **Preferences > Code editor**. Nothing is downloaded.
- **Data sheets**: write items, levels or lines once, in a table, and read them from scripts and objects. The code editor knows their names and their fields.
- **Mods made by players**, if you allow them in **Project settings > Mods**: new files or files in place of yours, folder by folder. Their scripts reach neither the network nor the computer, and do not write the saved games.
- **Music on the beat**: give its tempo to a music, and scripts hear each beat with `on_beat`. Sounds start, and musics change, exactly at the next beat or bar.
- **Sounds made with nodes**: engines, wind, alarms, worked out while they play and changed by scripts with `set_sound`.
- **Headphones**, in the options of a game: the sounds of the world are in front, behind, above and below.
- `--record` also writes the sound of the film.
- **Tools of the editor in Rust**: windows, imports of new kinds of files and answers to what happens in the editor, each action being one step of Undo.
- **Breakpoints in the code of the game** from VS Code: **Window > Debug the game code in VS Code** writes what it needs.
- **Drawings made of lines (.svg)** as pictures everywhere: sharp at every size in the interface, a texture on sprites and objects.
- **Shaders on the interface**, with nodes or in code: wipe, shine, dissolve, round progress, or your own.
- **Chinese, Japanese and Korean** are typed with the input method of the computer, in games and in the editor.
- **Screen readers** on Windows: they read the menus and the interface of a game, and `tell_reader("…")` tells what only the picture shows.
- **What fills the graphics card**, by name, in the Memory page of the Profiler.
- **Your picture in the editor**: the one of your account is on the welcome screen and at the top right, with your profile and your crash reports behind it.
- **Pictures in Work together**: friends see it next to what you hold and where you are, only if you turn on **They see my picture**.
- **A physics for 2D games**, that only knows the plane of the screen. New 2D projects use it; older scenes keep theirs until you turn it on.
- **Cables, ropes and chains** that hang, lie on the ground, pull what they hold and can break.
- **Things that break in stages**: health, cracks, pieces that break again.
- **Liquids** made of grains: they pour, fill, run down slopes and carry what is light.
- **Bodies that move with their animation** and turn with it, and four script functions to build motion matching as a package.
- **Hair** in long strands.
- **Weather on things**, **ground that keeps marks**, and waves that bodies make in water.
- **Exact glass**, for panes and smoke that cross each other, and a **drawn style** with outlines.
- **Light files of real lamps (.ies)**, **fog zones** and **reflection zones**.
- **Particles on the graphics card**, up to 500,000 for an emitter, and **shaders that calculate**.
- **Large pictures come little by little**, under a limit of memory, and very large models are read piece by piece.

### Changed
- **Scripts run about six times faster**: they are prepared for a machine of our own before the game begins.
- **The engine has its own sound system**, from the files to the speakers.
- **Scripts run in the order of their objects** in the scene. This order could change from one version of the engine to the next, and a camera could be late by one picture.
- The pieces of Bevy that the engine uses are now in its own sources, with what was changed in them.
- **Shadows** take half the memory, stay sharp near and go farther, and many more lamps can have one.
- The engine has its own link with its interface library and with the gamepads.

### Fixed
- Sounds on the left of a scene were louder in the right ear. They are on their own side now.
- `text.pad(5, "")` froze the game: it now says that there is nothing to add.
- The code editor refused some very long expressions that a game accepts.

## [0.4.1] - 2026-12-29

Mostly repairs, found by a large check of the whole engine. **It is a good idea to update**: version 0.4.0 can close by itself with some joints,
and it does not ask before it runs the Rust code of a project that someone sent you.

### Added
- **Scripts of the whole game**: a script that begins with `//@always` runs without an object, and goes on from one level to the next.
- **Announcements**: `announce("night")` tells every script, rule and graph that something happened, without knowing who cares.
- **Tabs** and **Table**, two new elements of the interface.
- **Letters that move**: `<wave>`, `<shake>` and `<pulse>` in a text, and texts written letter by letter.
- **Your own loading screen**: a piece of interface, with how much is there.
- **Copies** of the selection on a line, around a circle or in a grid.
- **Names for many objects at once**: a number that goes up, or a word replaced by another.
- **Notes** written in the view, on any object, that the players never see.
- **Points of view** kept in the scene, to go back to them.
- **Network page of the Profiler**: what each object, variable and function weighs when a game is played together.
- **Light at the bottom of the water**: bright lines move on what is below when the sun shines.
- **Sounds cut without changing the file**: where it starts and ends, its fades, and the same loudness for a whole folder.
- **Ruler**: click two points to know how far they are from each other. It holds on to the corners, and its line is seen through the objects.

### Changed
- In Work together, your name is the one of your account until you write another.
- Work together needs this version on every computer: it does not speak with the editor of 0.4.0.
- **A project of someone else asks before its Rust code runs**, the first time. The projects that you already opened are not asked about.
- An AI agent needs **Full control** for a tool that is not in the list of its power.
- What is not saved is copied each time that the game starts.
- The list of the objects, the interface designer and the scripts of a big scene take less time: only what changed is looked at.

### Security
- A project, a version or a friend who shares a project cannot write or read a file out of the folder of the project.
- A player who sends messages without end is no longer heard by the host, and cannot fill its memory.
- The relay counts the questions before it reads them.

### Fixed
- A script could change only a limited number of settings of shaders in one picture: the others were lost without a word.
- A material with varnish hid the light that it gives by itself.
- The export for browsers said "not found" without the name of the file.
- `--headset` and `--times` were also taken for a model to import. An unknown option is now told.
- **The game could stop by itself** with: a joint between two things that never move or that are hidden, a place very far away given to a script, a map of tiles or a swarm out of the world, limits written in the wrong order, brakes below zero, a blend on a value that is not a number, a cutscene without length, a picture without size.
- A body that begins with a size of zero, to grow later, lost its place for good.
- **A new name for a sound, a material or a setting** is written in all the scenes that are open too: closing them without saving lost it.
- **Save, then close** a scene that is open next to another one closed it even when it could not be saved.
- Taking back the oldest version of a project could remove it before it was read.
- A folder that could not be read looked like an empty one, and a version of the project was made without its files.
- Settings, scripts and rescue copies are written whole or not at all. A damaged file is kept aside.
- Cutting a world in parts could write over a scene with the same name.
- Joining a friend's project lost the scripts that were not saved.
- `shatter` twice in the same picture broke the object twice, an announcement made just before `load_level` was lost, and a cutscene did not move on when the time of the game was stopped.
- The bodies of a swarm stayed on the screen when the level started again.
- The pictures of the cameras shown in the interface stayed in the memory each time that the window changed its size.

## [0.4.0] - 2026-12-28

The largest version so far. In short:

- **A new editor**: panels as cards, one bar for everything, first steps that show where to click, versions of a project, and several people in the same scene.
- **Games for browsers and for Linux**, as well as Windows: what they need comes the first time that you export for them.
- **A picture that looks real**: bounced light, light that is ready, surfaces, terrain, water, weather and many effects.
- **2D as complete as 3D**: lights, masks, sprites in parts, tiles that choose themselves, maps from Tiled.
- **44 motions ready to use**, and characters that look at you and fall like dolls.
- **AI agents** can build and test a game with you, with 42 tools, and characters can talk.
- **A free library** of models, materials and sounds, and packages to share your own.
- **A lighter engine**: 65 MB to install.

**The editor now needs an account**, free, made in the browser the first time. You stay signed in, the editor works 30 days without internet, and the games you make ask for nothing.

The full list is in the editor, on the welcome screen, under **What's new**.

## [0.3.0] - 2026-12-12

First public version, for Windows.

- **Editor**: scenes, folders, prefabs, terrain, several objects at once, command palette, shortcuts
  that can be changed, automatic copies and recovery.
- **Rendering**: physical sky, shadows, reflections, fog, bloom, three quality levels, automatic
  resolution; node-based shaders and full-screen filters; ambience zones.
- **Programming**: behavior rules, visual graphs with live values and breakpoints, Rhai scripts with
  a built-in code editor, all reloaded while the game runs.
- **Animation**: automatic characters, Animator state machines, clips on a timeline, camera cuts.
- **2D projects**: sprites, animated sheets, flat camera, physics on a plane.
- **Multiplayer** on a local network, for up to eight players.
- **Games**: interface designer, title screen, options, controls players can change, gamepad, 3D
  sound with muffle, echo and reverb, levels, saved games, git packages, export to Windows.
- **Updates** from the welcome screen, or with `--update`.

[0.4.0]: https://github.com/Nekuzaky/solstice-engine-releases/releases/tag/v0.4.0
[0.3.0]: https://github.com/Nekuzaky/solstice-engine-releases/releases/tag/v0.3.0
