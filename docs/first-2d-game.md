# Your first 2D game

A character that runs and jumps on a platform.

1. On the welcome screen, choose **2D** and create the project. The scene has a **Player** (an
   orange square), a **Ground** and a flat **Camera**.
2. Select **Player**. In **Details > Gameplay**, set **Physics** to **Character**.
3. In the **Scripts** tab, create a script named `hero`, with this text:

```rust
fn update(dt) {
    this.vx = 0.0;
    if key("left") { this.vx = -5.0; this.flip = true; }
    if key("right") { this.vx = 5.0; this.flip = false; }
    if action_pressed("jump") && this.on_ground { this.vy = 8.0; }
    if this.y < -10.0 { restart(); }
}
```

4. Select **Player**, choose `hero` as its **Script**, and press **F5**. Run with the arrows, jump
   with Space. Falling off restarts the level.
5. Build the level: select **Ground**, press Ctrl+D, and move the copy. Hold Ctrl while dragging to
   snap to the grid.

## Use your own images

Put a `.png` in the `assets/images` folder of the project, then choose it as the **Image** of a
sprite. For pixel art, untick **Smooth**. If the image holds several frames, set **Columns** and
**Rows**, and the sprite plays a row in a loop: see [2D games](2d-games.md).

The background of a 2D scene is black for now: put a large sprite behind the level, with a lower
**Z** position.

---

[Documentation index](README.md)
