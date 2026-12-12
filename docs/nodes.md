# Graph node reference

Every node of the **Graph** tab. White pins carry the order of the actions, colored pins carry
values: green for numbers, pink for text, red for true or false, gray for any value.

## Events

| Node | What it does |
| --- | --- |
| **Game starts** | Runs once when the game starts. |
| **Every frame** | Runs every frame. |
| **Key pressed** | Runs once when the key goes down. |
| **Key held** | Runs every frame while the key is down. |
| **Touched** | Runs when an object touches this one. Leave the name empty for any object. |
| **Stopped touching** | Runs when an object stops touching this one. |
| **Message received** | Runs when this object gets the message. Leave it empty for any message. |
| **Animation event** | Runs on an event of the animator or of a clip. |
| **Every few seconds** | Runs again and again, with a pause between. |
| **Comes near** | Runs when the object comes closer than the distance. |
| **Button clicked** | Runs when a button of the interface is clicked. |
| **Action pressed** | Runs once when one of the keys of an input action goes down. |

## Flow

| Node | What it does |
| --- | --- |
| **Branch** | Goes one way if the condition is true, the other way if not. |
| **Sequence** | Runs each output in order. |
| **Repeat** | Runs the body once for each number from the first to the last, not included. |
| **Delay** | Waits, then continues. |
| **Do once** | Lets the flow through only the first time. |

## Logic

| Node | What it does |
| --- | --- |
| **Greater than** | Compares two numbers. |
| **Less than** | Compares two numbers. |
| **At least** | Compares two numbers. |
| **At most** | Compares two numbers. |
| **Equal** | True when both values are the same. |
| **Different** | True when the values are not the same. |
| **And** | True when both are true. |
| **Or** | True when at least one is true. |
| **Not** | True becomes false, false becomes true. |
| **Choose** | Gives the first value if the condition is true, the second if not. |

## Math

| Node | What it does |
| --- | --- |
| **Add** | A calculation on two numbers. |
| **Subtract** | A calculation on two numbers. |
| **Multiply** | A calculation on two numbers. |
| **Divide** | A calculation on two numbers. |
| **Remainder** | A calculation on two numbers. |
| **Smallest** | A calculation on two numbers. |
| **Largest** | A calculation on two numbers. |
| **Clamp** | Keeps the value between a minimum and a maximum. |
| **Mix** | Goes from a to b as the amount goes from 0 to 1. |
| **Random** | A random number between two values. |
| **Frame time** | Seconds since the last frame. Multiply speeds by it. |

## Text

| Node | What it does |
| --- | --- |
| **Join text** | Puts two texts one after the other. |

## Values

| Node | What it does |
| --- | --- |
| **Number** | A number. |
| **Text** | A text. |
| **True or false** | A value that is true or false. |

## This object

| Node | What it does |
| --- | --- |
| **Position** | Where this object is. |
| **Set position** | Puts this object somewhere. |
| **Move** | Moves this object, in meters per second. |
| **Shift** | Moves this object at once, in meters. |
| **Rotation** | How this object is turned, in degrees. |
| **Set rotation** | Turns this object to these angles, in degrees. |
| **Turn** | Turns this object around, in degrees per second. |
| **Velocity** | How fast this object moves. Dynamic objects and characters only. |
| **Set velocity** | Gives a speed to a dynamic object or a character. |
| **Jump** | Jumps if the object is on the ground. |
| **On the ground** | True when this object stands on something. |
| **Seen by the player** | True when the player sees this object, with no wall in between. |
| **Name** | The name of this object. |
| **Light power** | The intensity of this light. |
| **Set light power** | Changes the intensity of this light. |
| **Walk to** | Walks to an object, around walls. |
| **Stop walking** | Stops walking to its target. |
| **Arrived** | True when the object has reached its target. |
| **Throw particles** | Throws particles at once. Particle objects only. |
| **Switch particles** | Turns the particles on or off. |

## World

| Node | What it does |
| --- | --- |
| **Distance** | Distance between two objects, in meters. |
| **Distance to** | Distance from this object to another. |
| **Position of** | Where another object is. |
| **Exists** | True while an object with this name is in the scene. |

## Variables

| Node | What it does |
| --- | --- |
| **Get variable** | Reads a variable of this object. |
| **Set variable** | Writes a variable of this object. |
| **Add to variable** | Adds a number to a variable of this object. |
| **Get shared variable** | Reads a variable shared by the whole game and kept between levels. |
| **Set shared variable** | Writes a variable shared by the whole game. |
| **Add to shared variable** | Adds a number to a shared variable. |

## Input

| Node | What it does |
| --- | --- |
| **Action is down** | True while a key of the input action is held. Actions are set in Edit > Input actions. |
| **Key is down** | True while the key is held. |
| **Gamepad stick** | The left stick, from -1 to 1. |
| **Mouse move** | How much the mouse moved this frame. |
| **Capture mouse** | Hides the pointer and keeps it in the window this frame. |

## Animation

| Node | What it does |
| --- | --- |
| **Play animation** | Plays an animation of the model once. |
| **Loop animation** | Forces a looping animation. Empty goes back to normal. |
| **Play clip** | Plays a clip of the Animation tab on this object. |
| **Play clip on** | Plays a clip on another object. |
| **Clip is playing** | True while the object plays a clip, for example a cutscene. |
| **Set animator value** | Sets a parameter of this object's animator. |
| **Fire trigger** | Fires a trigger of this object's animator. |
| **Animator state** | Name of the current state of the animator. |

## Interface

| Node | What it does |
| --- | --- |
| **Show message** | Shows a line of text at the top of the screen. |
| **Show title** | Shows a big title in the middle of the screen. |
| **Show widget** | Shows a widget of the interface. |
| **Hide widget** | Hides a widget of the interface. |
| **Change text** | Changes the text of a widget. |
| **Fill bar widget** | Fills a bar widget, from 0 to 1. |
| **Show gauge** | Shows a named gauge, from 0 to 1. |
| **Tint screen** | Colors the whole screen this frame. |

## Game

| Node | What it does |
| --- | --- |
| **Play sound** | Plays a sound once. |
| **Send message** | Sends a message to another object. |
| **Create prefab** | Creates a prefab where this object is. |
| **Create prefab at** | Creates a prefab at a position. |
| **Destroy** | Removes an object from the game. Empty removes this object. |
| **Load level** | Goes to another scene. |
| **Add scene** | Adds the objects of another scene to the game. |
| **Remove scene** | Removes the objects added from a scene. |
| **Save game** | Saves the game. |
| **Restart level** | Starts the level again. |
| **Pause** | Opens the pause menu. |
| **Set ambience** | Changes a scene setting over some seconds: exposure, sky, fog, bloom, saturation, contrast, temperature or filter. |
| **Set light** | Changes the brightness of a light over some seconds. |
| **Use camera** | The game looks through the camera object with this name. Empty: back to the main camera. |
| **Is host** | True on the machine that hosts a multiplayer game, and always true in a solo game. |
| **Is online** | True while this game is hosting or has joined a multiplayer game. |
| **Player count** | How many players are in the game: 1 in a solo game. |
| **Nearest player** | The name of the player object closest to this object, on any machine. |
| **Send to everyone** | Sends a message to an object on the machine of every player. |
| **Set shared variable** | Writes a game variable for every player. |
| **Play music** | Plays a looping music, in place of the one playing. |
| **Print** | Writes a value in the Console tab. |

---

[Documentation index](README.md)
