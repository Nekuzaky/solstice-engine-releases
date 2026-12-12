# Interface, sound, menus and saved games

## Game interface

![The interface designer](images/interface.jpg)

The **Interface** button, in the tools at the top left of the view, switches the view to the game's
interface. Add texts, images, buttons, gauges and panels from the bar at the bottom, then drag them,
and drag their corners to resize them. Each one is held by an **anchor**: in a corner, it stays in
that corner whatever the size of the window. Details shows the list of widgets and the settings of
the chosen one: font, size, alignment, colors, **outline** and **shadow** of the text.

- A text can show a variable of the scripts: `Score: {score}`.
- A gauge can follow a variable: `health`, full at 5.
- Scripts use `show_ui`, `hide_ui`, `set_text`, `set_value` and `clicked`. Rules and graphs have the
  same actions.

Images go in `assets/images`.

## Sounds

Sounds are `.wav` files in `assets/sounds`. `play_sound("scream", 0.8)` plays one once,
`loop_sound("wind", 0.5)` keeps it playing. With the name of an object as third value, the sound
comes from that object and gets quieter with distance. Animator states and clips can play sounds at
a precise moment with **events**.

`play_music("theme", 0.8)` plays a looping music in place of the one playing, and `stop_music()`
stops it. The scene settings have a **Sound** section: the general volume, the volume of the music
and of the other sounds, and three effects applied to every sound of the game. **Muffled** removes
the high sounds, as behind a wall or under water. **Echo** repeats the sound a third of a second
later. **Reverb** makes it ring as in a cave or a hall. Ambience zones and `set_ambience` change
all of them with a fade: see [Ambience zones](rendering.md#ambience-zones-and-changes-during-the-game).

## Menus, levels and saved games

Exported games start with a title screen, set up in **Details** when nothing is selected. Escape
pauses the game, in the editor too; F5 stops it. Options are remembered. Games can be played with a
gamepad, with no change to their scripts.

A script changes level with `load_level`, and saves everything with `save_game`: positions, variables
and fields of scripts. The title screen then offers **Continue**.

## Several scenes at once

A project holds as many scenes as you want, in `assets/scenes`. `load_level` replaces the current
scene. `add_scene("Cave")` adds the objects of another scene to the running game without removing
anything, and `remove_scene("Cave")` takes them away: use it to load the inside of a house when the
player comes near, or to share a set between levels. Rules and graphs have **Add scene** and
**Remove scene** too.

In the editor, right-click a scene in the **Scenes** tab and choose **Add to this scene** to copy
its objects into the scene you are editing.

---

[Documentation index](README.md)
