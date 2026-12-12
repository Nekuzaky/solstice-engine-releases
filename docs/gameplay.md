# Gameplay: physics, rules, graphs and scripts

## Physics

In Details: **Static** (ground, wall), **Dynamic** (falls and rolls), **Character** (falls but stays
upright), **Moving** (moved by its script, pushes others) or **Trigger** (blocks nothing, but tells
its script what enters it).

A model that is not a character also has a **Shape**: **Exact** follows the model, **Box** is the box
around it, **Trunk** is a thin column in its middle, for trees.

## Three ways to program a game

| Way | For | Where |
| --- | --- | --- |
| **Behavior rules** | Simple reactions: "when touched, add 1 to the score and disappear" | Details > Behavior |
| **Graphs** | Real logic without writing code: conditions, loops, timers, variables | Graph tab |
| **Scripts** | Everything, written in Rhai, with an integrated code editor | Scripts tab |

An object uses one of them: a script if it has one, else a graph, else its rules. All three can do
the same things, send each other messages and share variables. Graphs and rules are turned into a
script when the game starts, so they run as fast as hand-written code.

## Behavior rules

An object without a script or a graph has a **Behavior** section in Details. Each rule reads
"when… then…": when the player touches it, then show a message, add 1 to the score and destroy it.

- **When:** the game starts, always, a key is held or pressed, something touches or leaves it,
  something is near, every few seconds, it gets a message, a button is clicked.
- **Then:** move, turn, jump, follow, play an animation or a clip, show a message or a title, play a
  sound, set or add to a variable, send a message, create a prefab, destroy, load a level, add or
  remove a scene, save, restart, show or hide a widget, change a text.
- **Only if** adds a condition on a variable.

## Graphs: visual scripting

![A graph and the object it drives](images/graph.jpg)

The **Graph** tab programs an object with nodes linked by wires, like Unreal's Blueprints or Unity's
Visual Scripting. Select the object and click **Create graph**: the graph is saved in
`assets/graphs/<name>.json` and can be shared by several objects. In Details, **Graph** chooses the
graph of an object.

**How to read a graph.** A red **event** node starts a chain: *Game starts*, *Every frame*, *Key
pressed*, *Touched*, *Message received*… The **white wire** gives the order of the actions. The
**colored wires** carry values: green for numbers, pink for text, red for true or false. A value that
is not linked is typed directly on the node.

**Editing.**

- Right-click the background to add a node. Type to search, Enter picks the first result.
- Drag from a pin to another to link them. Dropping the wire on the background offers the nodes
  that fit that pin, and links the one you choose.
- Right-click a pin to remove its links. Right-click a node to delete it. Del deletes the selected
  node.
- On a text pin called *object*, right-click the field to pick an object of the scene.
- Drag the background to pan, use the wheel to zoom out. Ctrl+Z and Ctrl+Y undo and redo.

**While the game runs,** the nodes that run light up, and every change is applied at once, without
restarting. A node with a problem is outlined in red, with the reason in its tooltip.

**Flow nodes.** *Branch* goes one way or the other. *Sequence* runs several chains in order.
*Repeat* runs its body several times. *Delay* waits before continuing; a chain that comes back to its
own Delay makes a timer. *Do once* lets the flow through only the first time.

**Variables.** *Set variable* and *Get variable* keep values on the object. The *shared* versions
keep values for the whole game, between levels, and can be shown by the interface.

The full list is in the [graph node reference](nodes.md).

### Debugging a graph

Keep the Graph tab open and press Play. Nodes that run light up, and each linked input shows the
value it received last. Right-click a node and choose **Pause the game here (breakpoint)**: a red
dot marks it, and the game pauses the next time the node runs, with the node outlined in red. Use
the pause and step buttons of the toolbar to go on. Breakpoints are not saved with the graph.

## Scripts

![The script editor](images/script-editor.jpg)

Scripts are written in [Rhai](https://rhai.rs), a small language close to Rust, in the integrated
editor: double-click a script in the **Scripts** tab, or click `</>` next to the script in Details.

```rust
fn update(dt) {
    if key("right") { this.x += 3.0 * dt; }
}
```

The editor has colors, errors underlined as you type, completion, help on hover, Ctrl+F and live
reload while the game runs. Every callback, field and function is in the
[scripting reference](scripting.md).

## Input actions

A game should ask for an **action**, not for a key: `action("jump")` instead of `key("space")`.
Edit > **Input actions…** lists the actions of the project with their keys and gamepad buttons; they
are saved in `assets/input.json`. New projects start with jump, run, interact, light and attack.
Scripts read them with `action` and `action_pressed`, graphs with **Action is down** and **Action
pressed**. In the game, Options > **Controls** lets the player choose another key or button for each
action; the choice is saved with the other options of the player.

---

[Documentation index](README.md)
