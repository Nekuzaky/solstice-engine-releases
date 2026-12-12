# The editor

![The editor](images/editor.jpg)

## The window

- **Top bar:** File, Edit and Add menus, the name of the scene, the **Play** button, and the
  **Resolution** and **Quality** of the rendering.
- **Scene** (left): every object of the scene, in folders. Search at the top.
- **View** (middle): the 3D scene. The tool column at its top left holds Move, Rotate, Scale,
  world or object axes, the grid menu, the interface designer and Save.
- **Details** (right): the settings of the selected object. With nothing selected, the settings of
  the scene: sky, fog, image, title screen.
- **Bottom panel:** the assets of the project (Materials, Models, Prefabs, Scripts, Scenes), the
  **Animator**, **Animation** and **Graph** editors, the **Console** and the **Profiler**.
- **Status bar:** the last message of the editor, and the frames per second.

The **grid menu** shows or hides the ground grid, turns snapping on, and sets the move step (0.1 to
5 m) and the rotation step (5° to 90°). The grid squares take the size of the move step.

## Controls and shortcuts

Every shortcut below can be changed in **Edit > Keyboard shortcuts…**. Click a shortcut, press the
new keys, and it is saved for all projects. A shortcut used twice is shown in red.

### View

| Action | Control |
| --- | --- |
| Fly | Hold right-click + ZQSD, E / A to go up / down, Shift to speed up |
| Turn around the point in front of the view | Alt + left-drag |
| Slide the view | Middle-drag, or left-drag with the Hand tool |
| Move forward and back | Wheel, or Alt + right-drag |
| Focus the selection | F, or double-click in the hierarchy |
| Follow the selection while it moves | Shift+F, again to stop |
| Maximize the panel under the pointer | Shift+Space, again to restore |

### Tools

| Action | Control |
| --- | --- |
| Hand / move / rotate / scale / rect / all three | A / Z / E / R / T / Y |
| Snap to the grid while dragging | Hold Ctrl (reversed when snapping is already on) |
| Snap a vertex onto another object | Hold V, drag a corner of the selection onto the other object |

The **Rect** tool draws a rectangle around the selection, on the side facing the view. Drag a corner
to resize from the opposite corner, an edge to resize one side, or inside to move.

The **all three** tool moves, rotates and scales without changing tool: the arrows move, the outer
circle rotates, and the center scales.

### Selection and editing

| Action | Control |
| --- | --- |
| Select | Left-click in the view or the hierarchy |
| Add to the selection | Ctrl+click or Shift+click in the view, Ctrl+click in the hierarchy |
| Select a range | Shift+click in the hierarchy |
| Select all | Ctrl+A |
| Undo / redo | Ctrl+Z / Ctrl+Y |
| Cut / copy / paste / duplicate / delete | Ctrl+X / Ctrl+C / Ctrl+V / Ctrl+D / Del |
| Rename | F2 |
| New empty object | Ctrl+Shift+N |
| Hide or show in the view only | H. With nothing selected, shows everything again |
| Activate or deactivate | Alt+Shift+A. An inactive object is not in the game at all |
| Drop the selection to the ground | End |
| Align the selection with the view | Ctrl+Shift+F |

### Files and game

| Action | Control |
| --- | --- |
| New / open / save / save as | Ctrl+N / Ctrl+O / Ctrl+S / Ctrl+Shift+S |
| Find anything: objects, scripts, scenes, commands | Ctrl+P |
| Play / stop | F5 / Escape |
| Pause the game / advance one frame | Ctrl+Shift+P / Ctrl+Alt+P |
| Import a `.glb` / `.gltf` | Import model, or drop the file on the window |
| Place a model or prefab where you want | Drag it from the bottom panel into the view |
| Give a material or script to an object | Drag it onto the object in the view |

Keys are given for an AZERTY keyboard. Tool keys follow the position of the key, so they are
Q / W / E / R / T on a QWERTY keyboard. In the Animator, Animation and Graph tabs, Ctrl+Z and Ctrl+Y
undo the changes of that tab while the pointer is over it.

## Organizing a scene

**Several objects.** Ctrl+click selects several objects. They move together with the gizmo, and what
you change in Details (color, material, physics, script…) applies to all of them.

**Folders** keep the hierarchy tidy. They never move anything in the scene.

- The folder button above the list creates one, with the selected object in it.
- Drag an object onto a folder to put it there, or right-click it > **Move to folder**.
- Right-click a folder to rename or remove it. Removing it keeps its objects.
- **Edit > Organize scene into folders** sorts every object that has no folder yet.

**Parents.** To put an object inside another, drag it onto it in the hierarchy, or choose its
**Parent** in Details. It then follows its parent, and its position is relative to it.

**Prefabs.** A prefab is a reusable object, with its children:

1. Select an object, then **Create prefab** in Details.
2. In the **Prefabs** tab, click it to add copies (blue in the hierarchy).
3. Change a copy. **Apply to all** updates the prefab and every copy, in every scene; **Revert**
   discards the changes; **Unpack** breaks the link.

A copy keeps what you changed on it alone. In the view, a first click selects the whole prefab, a
second one its part. A prefab placed inside another is merged into it when applied.

## Projects and their folders

Each game has its own folder, with its scenes, models, scripts and sounds. To switch projects from the editor: **File > Projects…**

Removing a project from the list deletes nothing. To copy a project, copy its folder, then use
**Open folder**. To open one directly:

```powershell
solstice-editor --project "C:\path\to\project"
```

A project folder contains `project.json`, an optional `packages.json`, and `assets`:

| Folder in `assets` | Content |
| --- | --- |
| `scenes` | Scenes and levels (`.json`) |
| `models` | One folder per model (`.glb`, `.gltf`), with an optional `animations` folder |
| `materials` | One folder per material: `color.png`, `normal.png`, `orm.png` |
| `prefabs` | Reusable objects |
| `scripts` | Rhai scripts (`.rhai`) |
| `graphs` | Visual scripts |
| `animators` | Animator state machines |
| `clips` | Animation clips made of keys |
| `images` | Pictures for the game interface |
| `sounds` | Sounds (`.wav`) |
| `fonts` | Fonts for text objects (`.ttf`, `.otf`) |
| `packages` | Installed git packages |

## Autosave, recovery and live reload

The scene being edited is copied every 90 seconds into the `autosave` folder of the project. If the
editor closes without saving, opening the scene again offers to recover the changes.

Models and textures changed by another program (Blender…) update in the editor by themselves.
Scripts, graphs and animators changed while the game runs are applied at once.

---

[Documentation index](README.md)
