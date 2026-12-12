# Animation

![A character scene](images/character.jpg)

## Animated characters

Import a `.glb` that contains a skeleton and animations (converted Mixamo, Meshy, Blender…). An
**Animation** section appears in Details:

- **Automatic** plays idle, walk, run or jump depending on how the object moves. It recognizes the
  names `Idle`, `Walk`, `Run` and `Jump`, and blends walk and run smoothly with the speed.
- **Animator: name** uses an animator made in the Animator tab.
- Otherwise, pick an animation: it loops.

**Preview** plays any animation of the selected object in the viewport, without starting the game.
Click or drag the bar to scrub, and use the pause button to stop on a frame.

Animations can also come from other files: put them in an `animations` folder next to the model, for
example `models/hero/animations/Dance.glb`. Each file adds its animations, named after the file. They
must use the same skeleton, as Mixamo exports of the same character do.

For a playable character, also set **Physics** to **Character** and give it a script such as this
one, which walks, runs, jumps and turns toward where it goes:

```rust
fn update(dt) {
    let dx = 0.0;
    let dz = 0.0;
    if key("left") { dx -= 1.0; }
    if key("right") { dx += 1.0; }
    if key("up") { dz -= 1.0; }
    if key("down") { dz += 1.0; }

    let speed = if action("run") { 5.0 } else { 1.8 };
    let length = (dx * dx + dz * dz).sqrt();
    if length > 0.0 {
        dx /= length;
        dz /= length;
        let gap = atan(dx, dz).to_degrees() - this.ry;
        while gap > 180.0 { gap -= 360.0; }
        while gap < -180.0 { gap += 360.0; }
        this.ry += gap * min(10.0 * dt, 1.0);
    }
    this.vx = dx * speed;
    this.vz = dz * speed;
    if action_pressed("jump") && this.on_ground { this.vy = 6.0; }
}
```

## Animator

![The Animator](images/animator.jpg)

The **Animator** tab is a state machine like Unity's Animator Controller. Select an object and click
**Create animator**: for a model, it starts with idle, walk, run and jump, as Automatic does. The
animator is saved in `assets/animators/<name>.json` and can be shared by several objects. Any object
can have one, not only models: choose it under **Animation** in Details.

- **States** play an animation of the model or a clip of the Animation tab, or a **blend** of
  several animations driven by a number parameter, for example walk at 1.7 m/s and run at 5 m/s.
  The orange state is where the animator starts.
- **Transitions** switch from one state to another when their **conditions** are met, with a blend
  time. With an **exit time**, they wait for that moment of the animation. A transition without
  condition switches when the animation ends. Transitions from **Any State** start from every state.
- **Parameters** are numbers, booleans or triggers. `speed` and `grounded` are filled in by the
  engine. Scripts set the others with `this.animator.name = value;`, graphs with *Set animator
  value* and *Fire trigger*. A trigger stays on until a transition uses it.
- **Events** play a sound or call `on_animation(message)` at a precise moment of a state's
  animation, for footsteps or the moment a punch lands.

Right-click the graph to add a state, right-click a state to make a transition or choose the default
state. Drag the background to pan, use the wheel to zoom, Del deletes, Ctrl+Z undoes. While the game
runs, the active state shows its progress and the parameters their live values; **Fire** tests a
trigger. Every change is saved at once and applies to the running game.

While the Animator tab shows an object, the states that use clips made of keys play in the view
too. The scene itself is not changed: the objects return to their place when you leave the tab.

## Animation clips and cutscenes

![The Animation tab](images/animation.jpg)

The **Animation** tab animates objects with keys on a timeline, like Unity's Animation window: a
door that opens, a light that flickers, a camera move.

1. Select the object and click **New clip**. The clip is saved in `assets/clips/<name>.json`.
2. Press **Rec**, move the playhead, then move or turn the object, or change its color or its light:
   a key is added at the playhead. Move the playhead and change it again.
3. Press play to watch the result in the viewport. The stop button puts everything back.

Keys can be dragged along the timeline, deleted with Del, and edited on the right: time, value and
curve (smooth, linear, or hold then jump). Double-click a track to add a key, **Add track** to animate
another property: position, rotation, scale, color, intensity, emission or visible.

**Cutscenes.** A clip can animate several objects: while recording, select another object and move
it, and it gets its own tracks, found by name when the clip plays. Use it to move the camera, open a
door and switch a light in one timeline. With several cameras, the game shows the first visible one,
so keys on **Visible** cut from one camera to another. The **Events** row plays sounds or calls
`on_animation(message)` in the object's script at a precise time.

To play a clip: choose it as **Clip at start** in Details, use the **Play clip** rule or node, or
write `this.clip = "open";` in a script (`play_clip("Door", "open")` for another object).
`clip_playing("Director")` tells whether a cutscene is still running.

## Camera cuts

A scene can hold several camera objects. The game looks through the first one unless a cut says
otherwise: in the Animation tab, add an event to a clip and choose **Camera**, then type the name of
the camera object. With the tracks that move objects and the sound events, this is enough to build a
cut scene. Scripts do the same with `use_camera("name")`, graphs with the **Use camera** node. An
empty name goes back to the main camera.

---

[Documentation index](README.md)
