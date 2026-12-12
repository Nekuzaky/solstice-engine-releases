# Scripting reference

Objects can also be programmed without code, with [rules or graphs](gameplay.md).

Game logic is written in [Rhai](https://rhai.rs), a small scripting language with a syntax close to Rust.

## Editing

Double-click a script in the **Scripts** tab, or click the `</>` button next to the script
in Details. It opens in a tab next to the scene, with colors, line numbers, and errors underlined as
you type. Suggestions appear as you type, or with Ctrl+Space: engine functions, fields of `this`,
names of the script. Hovering a function shows what it does. Ctrl+F finds, Ctrl+/ (Ctrl+: on
AZERTY) turns lines into comments and back, Ctrl+S saves. **New script** in the Scripts tab creates
one. Clicking an error in the **Console** opens the script at its line. Pressing Play saves the scripts first.

## Live reload

While the game runs, a saved script is reloaded at once, keeping the values of `this`: change a
speed, save, and see the result without restarting. A script with an error keeps its previous
version.

## Script files

Scripts are `.rhai` files in `assets/scripts` (or `assets/packages/<package>/scripts`), attached from Details and read again each time
the game starts. `update(dt)` is called every frame, and these functions when they exist:
`start()`, `on_enter(other)` and `on_exit(other)` for contacts, `on_message(text)`, and
`on_animation(message)` for events of an animator. `print` and errors
go to the **Console** tab.

```rust
fn update(dt) {
    if key("right") { this.x += 3.0 * dt; }
}
```

## Fields of `this`

| Field | Content |
| --- | --- |
| `x` `y` `z` | Position, relative to the parent if there is one |
| `rx` `ry` `rz` | Rotation in degrees |
| `vx` `vy` `vz` | Velocity (dynamic objects and characters) |
| `name`, `on_ground` | Name of the object, and whether it touches the ground |
| `seen` | True if the player sees the object, with no wall in between |
| `animation` | Looping animation to force, or `""` for the one set in Details |
| `action` | Animation to play once. Becomes `""` again when it ends |
| `text` | Text of a Text object |
| `clip` | Clip of the Animation tab to play. Becomes `""` again when it ends |
| `animator` | Parameters of the object's animator: `this.animator.punch = true;` |
| `animation_state` | Name of the current state of the animator |
| `intensity` | Power of a light |
| `go_to`, `go_speed`, `go_stop`, `arrived` | Walks to an object (its name) or to `[x, y, z]`, around walls |
| `looking_at`, `looking_distance` | Name and distance of what is straight ahead |
| `emitting`, `burst` | Particles: on or off, and how many to throw at once |

Any other field added to `this` is kept from one frame to the next.

In a 2D scene, a sprite also has `this.row` (the row of its sheet being played), `this.flip`
and `this.fps`, and a flat camera has `this.view_height`.

## Functions

| Function | Effect |
| --- | --- |
| `key("up")` | The key is held: `up` `down` `left` `right` `space` `shift` `enter`, or a letter |
| `key_pressed("space")` | It was just pressed |
| `position("Name")`, `distance("A", "B")`, `exists("Name")` | Other objects |
| `destroy("Name")` | Removes an object until the end of the game |
| `create("Ball", x, y, z)` | Adds a copy of a prefab and returns its name. Optional fifth value: its rotation `ry` |
| `get_var("score")`, `set_var("score", 1)` | Variables shared by all scripts |
| `message("Well done")`, `title("Game over")` | Text at the top, or large in the center |
| `tint(1.0, 0.0, 0.0, 0.5)` | Color over the image: red, green, blue, opacity |
| `set_ambience("fog", 0.6, 2.0)` | Changes a scene setting over some seconds: `exposure`, `sky`, `fog`, `bloom`, `saturation`, `contrast`, `temperature`, `sun`, `lamps`, `volume`, `music`, `effects`, `muffle`, `echo`, `reverb` or `filter:name` |
| `reset_ambience()` | Back to the settings of the scene |
| `set_light("Lamp", 0.0, 1.0)` | Brightness of a light, over some seconds |
| `set_light_color("Lamp", 1.0, 0.2, 0.1, 1.0)` | Color of a light, over some seconds |
| `play_music("theme", 0.8)` / `stop_music()` | A looping music, in place of the one playing. Its volume follows the `music` setting |
| `play_sound("scream", 0.8)`, `loop_sound("wind", 0.5)` | Plays a `.wav` from `assets/sounds`, once or looping. With an object name as third value, the sound comes from it |
| `capture_mouse()`, `mouse_x()`, `mouse_y()` | First-person view |
| `random(0.0, 1.0)` | Random number |
| `send("Door", "open")` | Calls `on_message` in the script of another object |
| `button("Try again")` | Shows a button; true when it is clicked |
| `bar("Health", 0.7)`, `hide_bar("Health")` | Shows or hides a gauge |
| `add_scene("Cave")`, `remove_scene("Cave")` | Adds the objects of another scene to the running game, and removes them |
| `play_clip("Door", "open")`, `stop_clip("Door")`, `clip_playing("Door")` | Plays or stops a clip on another object, and tells whether it is still playing |
| `load_level("Level 2")`, `restart()` | Changes or restarts the level. Variables are kept from one level to the next |
| `save_game("slot")`, `load_game("slot")`, `has_save("slot")` | Saved games |
| `pause_game()`, `main_menu()` | Menus |
| `stick_x()`, `stick_y()` | Left stick of the gamepad |
| `look_x()`, `look_y()` | Right stick of the gamepad |
| `mouse_wheel()` | Wheel movement this frame |
| `use_camera("Close up")` | The game looks through the camera object with this name; `use_camera("")` goes back to the main camera |
| `action("jump")`, `action_pressed("jump")` | An input action is held, or has just been pressed. Actions are named in Edit > Input actions and the player can change their keys |
| `key("mouse_left")`, `key("ctrl")` | Mouse buttons (`mouse_left`, `mouse_right`, `mouse_middle`) and `ctrl`, `alt`, `tab`, `backspace` work like any key |
| `is_online()`, `is_host()` | A multiplayer game is running; this machine hosts it (also true in a solo game) |
| `player_count()`, `player_id()` | Number of players, and the number of this one: 1 for the host |
| `players()`, `nearest_player(this.name)` | Names of the player objects, the others being `Name#2`, `Name#3`…; the one closest to an object |
| `send_all("Door", "open")` | `send` on the machine of every player. A plain `send` to `Name#2` or to a shared object already goes where its script runs |
| `set_var_all("score", 3)` | `set_var` for every player, and for those who join later |
| `show_ui("Name")`, `hide_ui("Name")` | Shows or hides a widget of the Interface |
| `set_text("Name", "text")`, `set_value("Gauge", 0.5)` | Changes a widget |
| `clicked("Name")` | A button of the Interface was just clicked |

## Good to know

- `key("up")`, `left`, `down` and `right` also answer to WASD, or ZQSD on a French keyboard.
- Numbers with a decimal point and whole numbers are different kinds: `5 / 2` is `2`, `5.0 / 2.0` is
  `2.5`.
- A `const` or a `let` at the top of the file is not visible inside functions. Keep values in `this`,
  set them in `start()`.
- Scripts cannot read files or reach the network, and one that never ends is stopped with an error
  in the **Console**.

---

[Documentation index](README.md)
