# Objects and rendering

![Materials and lighting](images/showcase.jpg)

## Objects

The **Add** menu creates an object in front of the view:

| Object | Use |
| --- | --- |
| Cube, Sphere, Cylinder, Plane | Simple shapes, for blocking out a level or as props |
| Sun | The light of the day. Rotate it to change the time of day |
| Point light, Spotlight | Lamps |
| Camera | The game is seen through the first visible camera of the scene |
| Particles | Fire, smoke, sparks, rain, snow, magic, dust |
| Terrain | Sculpted and painted ground |
| Text | Text in the 3D world |
| Empty | Nothing to see: a parent for other objects, or a place for a script |
| Ambience zone | A box that changes fog, exposure, bloom and the other scene settings inside it |
| Model | Imported from the **Models** tab |

A selected camera shows what it sees in a corner of the view. It also has **Align with view**, which
puts it where the view is looking, and **Look through**, which moves the view to it.

## The picture

Physical sky and atmosphere, sky lighting, shadows, ambient occlusion, reflections, volumetric fog,
bloom and temporal anti-aliasing. **Quality** is set at the top right. The mood of a scene is set in
**Details** when nothing is selected.

**Resolution**, at the top right, renders 3D into a smaller image, then scales it up. On **Auto**,
the setting used by exported games, it only drops when the computer cannot keep up.

On a computer with an integrated graphics card, the editor and the games start in **Low** quality
at 67 % resolution; both can be changed at the top right. Low keeps the sky, the shadows and the
filters, and drops reflections, ambient occlusion and temporal anti-aliasing.

Only the nearest point lights cast shadows: 1 on Low, 2 on High, 4 on Ultra, and twice as many
spotlights.

## Materials

A shape has a **Surface** (a material of the Materials tab), a color, a tiling and an emission (it
glows). To add a material, create a folder in `assets/materials` with `color.png` and, if possible,
`normal.png` (OpenGL) and `orm.png` (occlusion, roughness, metallic); `.jpg` works too.

## Shaders

![A shader graph and the sphere it draws](images/shader.jpg)

A shape can also get a **Shader**: a look built with nodes instead of fixed settings. In Details,
the button next to **Shader** opens the Graph tab in shader mode. Wires carry values from inputs
(**Object color**, **UV**, **Time**, **World position**, **Rim**), through math and patterns
(**Noise**, **Clouds**, **Cells**, **Checker**, **Stripes**, **Tile and scroll**), into the
**Surface** node: color, emission, roughness, metallic, opacity and UV. An input of Surface left
free keeps the object's own setting, so the Surface and Color of the object still work. The result
is lit, shadowed and fogged like any other material, and the object updates while you edit.

A value is four numbers: a color uses three, a plain number repeats itself. Linking **opacity**
makes the object see-through. A shader is saved in `assets/shaders/<name>.json` and can be shared by
several objects. Shaders work on shapes and on
imported models. The **Texture** node reads an image of the project, such as
`materials/Bricks/color.png` or `images/noise.png`: four different images at most per graph.

## Filters

A **filter** changes the whole picture of the game: vignette, black and white, big pixels, waves,
grain. It is a graph too. The scene settings (Details with nothing selected) list the **Filters**
of the scene: they are applied one after the other, each with its own amount, and there is no limit
to their number. **Edit** opens the Graph tab in filter mode. The **Image** node reads the picture,
the **Screen** node shows the result, and the math, pattern and texture nodes of shaders work in
between. Filters are saved in `assets/filters`.

## Ambience zones and changes during the game

Add > **Ambience zone** makes a box that changes the scene settings while the camera is inside:
exposure, sky light, fog, bloom, saturation, contrast, temperature, the strength of the sun and of
the lamps, the sound, music and effects volumes, the sound effects (muffled, echo, reverb) and the
amount of each filter. Tick the settings
the zone changes; **Fade distance** is how far inside the box the change is complete. Fly into the
box in the editor to see it. The scene itself keeps its own settings.

A script changes the same settings with `set_ambience("fog", 0.6, 2.0)`: the setting, the value and
the seconds the change takes. The names are `exposure`, `sky`, `fog`, `bloom`, `saturation`,
`contrast`, `temperature`, `sun`, `lamps`, `volume`, `music`, `effects`, `muffle`, `echo`, `reverb`,
and `filter:` followed by
the name of a filter, which turns on a filter the scene does not list. `reset_ambience()` returns
to the settings of the scene. One light is changed with `set_light("Lamp", 0.0, 1.0)` and
`set_light_color("Lamp", 1.0, 0.2, 0.1, 1.0)`. Graphs have the **Set ambience**, **Set light** and
**Play music** nodes. Stopping the game undoes all of it.

The **Profiler** tab shows the time of each image, how much of it goes to scripts, graphs and rules
and to the paths of walking objects, and the slowest programs of the running game.

## Terrain and particles

**Add > Terrain**, then use the tools in Details while the terrain is selected:

- **Raise, Lower, Smooth, Flatten** shape the ground, **Random hills** starts from a landscape.
- **Paint** spreads up to three materials over the base one. Rock appears by itself on slopes.
- **Plant** scatters a model over the ground, in the folder Vegetation. With **Solid trunks**, the
  player bumps into their trunk but walks under the leaves.

Choose **Select** to get the normal mouse back.

**Add > Particles**, then pick a preset in Details: fire, smoke, sparks, rain, snow, magic or dust.

## Text in the world

**Add > Text** puts text in the 3D world, for signs, titles, name tags and damage numbers. It stays
sharp and readable with effects that do not depend on the lighting. In Details:

| Setting | Effect |
| --- | --- |
| Text | Several lines are allowed |
| Font | The built-in font, or any `.ttf` / `.otf` file put in `assets/fonts` |
| Size | Height of a line, in meters |
| Color, Gradient | One color, or a gradient from the color at the top to another at the bottom |
| Outline, Outline color | A border around the letters |
| Shadow | A dark copy behind the text |
| Halo, Halo color | A soft colored light around the text |
| Glow | Makes the text bright enough to bloom |
| Align, Letter gap, Line gap | Layout |
| Face camera | The text always turns towards the camera, for name tags |

Tags change part of a text:

```text
<color=#ff8800>orange</color>   <size=150%>bigger</size>   <b>bold</b>   first line<br>second line
```

A script changes the text of its object with `this.text = "Score: " + get_var("score");`.

Texts of the game **interface** (see [Game interface](interface.md)) have an outline and a
shadow too.

## Measuring speed

`solstice-editor "path\to\scene.json" --play --benchmark` runs the scene and reports the time of each
stage. See the [command line](command-line.md).

---

[Documentation index](README.md)
