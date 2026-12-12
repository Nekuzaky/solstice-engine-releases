# 2D games

![A 2D scene in the editor](images/2d-editor.jpg)

New to this? Start with [your first 2D game](first-2d-game.md).

The welcome screen asks for the kind of a new project: **3D** or **2D**. A 2D project starts with a flat
camera and sprites; a scene of any project becomes 2D with **Details > Game > 2D scene**, with
nothing selected. In a 2D scene the editor looks from the front: the wheel zooms, the middle or
right button moves the view, and bodies stay on the plane of the screen.

- **Add > Sprite** shows an image of `assets/images` on a flat rectangle. **Pixels per unit** gives
  its size, **Smooth** off keeps pixel art sharp, and its position on the depth axis (Z) decides
  what is drawn in front.
- A sprite sheet is cut in **Columns** and **Rows**: the sprite plays the images of one row in a
  loop, at **Frames per second**. A script picks the row with `this.row = 1`, mirrors the image
  with `this.flip = true` and changes the speed with `this.fps`.
- A sprite takes a **Physics** body like any object: its collision is its rectangle.
- A **Camera** set to **Flat (2D)** shows a fixed height of the scene, whatever the window; a
  script zooms with `this.view_height`.

Scripts, graphs, interface, sounds, menus, export and multiplayer work as in 3D.

## A sprite sheet from a script

![A small platformer](images/2d-game.jpg)

With a sheet of three rows (standing, running, jumping), this picks the right one:

```rust
fn update(dt) {
    let side = 0.0;
    if key("left") { side -= 1.0; }
    if key("right") { side += 1.0; }
    this.vx = side * 5.0;
    if side < 0.0 { this.flip = true; }
    if side > 0.0 { this.flip = false; }
    if action_pressed("jump") && this.on_ground { this.vy = 9.5; }
    this.row = if !this.on_ground { 2 } else if side != 0.0 { 1 } else { 0 };
}
```

## Limits in this version

- A level is made of one sprite per block: there are no tile maps yet.
- The background is black where no sprite covers it.

---

[Documentation index](README.md)
