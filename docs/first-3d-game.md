# Your first 3D game

A cube that walks and jumps, three coins to collect, a camera that follows, and a way to win.

## 1. The project

On the welcome screen, type a name, keep **3D**, and click **Create project**. The scene already has
a **Ground**, a **Cube**, a **Sphere**, a **Sun** and a **Camera**.

## 2. A player that moves

1. Click the cube. In **Details > Gameplay**, set **Physics** to **Character**: it falls, but stays
   upright.
2. In the bottom panel, open the **Scripts** tab and click **New script**. Name it `player`.
3. Replace its text with this one, and save with Ctrl+S:

```rust
fn start() {
    set_var("coins", 0);
}

fn update(dt) {
    this.vx = 0.0;
    this.vz = 0.0;
    if key("left") { this.vx = -4.0; }
    if key("right") { this.vx = 4.0; }
    if key("up") { this.vz = -4.0; }
    if key("down") { this.vz = 4.0; }
    if action_pressed("jump") && this.on_ground { this.vy = 5.0; }

    if get_var("coins") == 3 {
        message("");
        title("You win!");
        if button("Play again") { restart(); }
    } else {
        message("Coins: " + get_var("coins") + " / 3");
    }
}
```

4. Select the cube again and choose `player` as its **Script**.
5. Press **F5**. Move with the arrows or WASD (ZQSD on a French keyboard), and jump with Space. F5
   stops the game.

`update` runs on every image of the game. `this` is the object that owns the script: `this.vx` is
its speed to the right, `this.vy` up, `this.vz` toward the camera.

## 3. Coins

1. Create a script named `coin`:

```rust
fn update(dt) {
    this.ry += 90.0 * dt;
    if distance(this.name, "Cube") < 1.2 {
        set_var("coins", get_var("coins") + 1);
        destroy(this.name);
    }
}
```

2. Select the **Sphere**, make it smaller with **Scale** (0.6 on each axis), move it aside, and give
   it the script `coin`.
3. Press Ctrl+D twice to duplicate it, and move the copies. You now have three coins.

Each coin checks its own distance to the cube. `get_var` and `set_var` read and write a number that
every script shares: that is how the player knows how many were taken.

## 4. A camera that follows

Create a script named `follow`, and give it to the **Camera**:

```rust
fn update(dt) {
    let target = position("Cube");
    this.x += (target.x - this.x) * 3.0 * dt;
    this.z += (target.z + 8.0 - this.z) * 3.0 * dt;
}
```

Moving a part of the way on each image, instead of all at once, makes the camera glide.

## 5. Play, then share it

Press **F5** and take the three coins. Then **File > Export game** makes a folder with a program
that runs without the editor, with a title screen and options. See [Exporting](exporting.md).

## Going further

- Give the ground a color, and the coins some **Emission**, in **Details**.
- Add a text or a gauge with the [interface designer](interface.md).
- Make the same game without code, with [rules or graphs](gameplay.md).
- Let friends join: [Multiplayer](multiplayer.md).

---

[Documentation index](README.md)
