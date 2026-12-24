Loops, groups, switches and tools for keeping a patch tidy.

[All nodes](https://github.com/Jeremy5909/procedural-studio/wiki/All-nodes) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [Examples](https://github.com/Jeremy5909/procedural-studio/wiki/Examples)

[Group](#group) · [Feedback Zone](#feedback-zone) · [Repeat Zone](#repeat-zone) · [Menu Switch](#menu-switch) · [Index Switch](#index-switch) · [Reroute](#reroute) · [Frame](#frame)

## Group

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/group.png" width="232" alt="The Group node">

An empty group.

Double-click it to go inside, and add nodes there. Drop a wire on the dashed socket of Group Input or Group Output to give the group a socket. You can also select nodes and press **⌘ G** to group them. See [Groups](https://github.com/Jeremy5909/procedural-studio/wiki/Guide#groups).

A new group has no sockets until you add some.

## Feedback Zone

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/feedback-zone.png" width="504" alt="The Feedback Zone nodes">

Carries values from one step to the next: one frame for images, a few milliseconds for sound.

Adding it gives you two nodes. Whatever you wire into Feedback End comes back out of Feedback Start on the next step. This is the only way to make a loop, and [the guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide#feedback-zone) has an example.

To carry a value, drop its wire on the dashed socket of either node. Double-click the name of a value to rename it and press **×** to remove it. Every value has an input on Start, which is what it begins with. In a picture, each pixel keeps its own value.

### Feedback Start

**Outputs**

| Name | Carries | |
|---|---|---|
| Delta Time | Number | The length of one step in seconds. Multiply by it to keep a speed steady. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Steps per frame | Whole number | 1 to 32 | 1 | How many times the loop runs for each frame of a picture. Sound ignores it. |

**Reset loop** starts the zone again from its first values. **R** does the same for every zone.

### Feedback End

It has an input and an output for each value you carry.

**Used in:** [Keyboard Synth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#keyboard-synth), [Reaction Diffusion](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#reaction-diffusion), [Motion Paint](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#motion-paint)

## Repeat Zone

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/repeat-zone.png" width="484" alt="The Repeat Zone nodes">

Runs the nodes between Repeat Start and Repeat End many times, carrying values around the loop.

Adding it gives you two nodes. The nodes between them run Iterations times, all at once, and each pass gets what the pass before it sent to Repeat End. [The guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide#repeat-zone) has an example.

To carry a value, drop its wire on the dashed socket of either node. Its input on Start is what the first pass gets. When sound goes through the zone, every pass has its own copy of the nodes.

The outputs of Repeat End are circles that give the last pass. Click one to turn it into a diamond that gives every pass at once. With a diamond, Iterations stops at 31. This works for sound and for numbers used by sound.

### Repeat Start

**Outputs**

| Name | Carries | |
|---|---|---|
| Iteration | Number | The number of the current pass, counting from 0. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Iterations | Whole number, wireable | 1 to 256 | 32 | How many times to run. |

### Repeat End

It has an input and an output for each value you carry.

**Used in:** [Julia Morph](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#julia-morph)

## Menu Switch

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/menu-switch.png" width="242" alt="The Menu Switch node">

Passes through the input picked in its dropdown.

Drop a wire on the dashed socket to add an input. Double-click an input to rename it, and the menu changes to match. The menu can be wired to a Group Input, which puts it on the outside of the group. Many of the built-in groups get their menus this way.

**Outputs**

| Name | Carries | |
|---|---|---|
| Output | Number | The chosen input. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| A | Number input | | | The first choice. |
| B | Number input | | | The second choice. |
| Type | Menu |  | Value | **Value** or **Color**. It changes by itself when you wire a color in. |
| Menu | Menu |  | A | Which input to pass through. |

## Index Switch

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/index-switch.png" width="232" alt="The Index Switch node">

Passes through the input numbered Index.

The inputs are numbered from 0. Press **+** on the node to add another and **×** to remove one. It works on numbers, sound and pictures. A diamond wired in is opened up: three values take the numbers 0, 1 and 2.

**Outputs**

| Name | Carries | |
|---|---|---|
| Output | Number | The chosen input. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Type | Menu |  | Value | **Value** or **Color**. It changes by itself when you wire a color in. |
| Index | Whole number, wireable | 0 to 31 | 0 | Which input to pass through. |
| 0 | Number, wireable | -1,000 to 1,000 | 0 | The first input. |
| 1 | Number, wireable | -1,000 to 1,000 | 0 | The second input. |

## Reroute

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/reroute.png" width="54" alt="The Reroute node">

A dot for bending and splitting wires.

Drag the dot to move it. Pull from just outside it to start a wire. Option-drag across wires to add dots where you cross them. It takes the color of the wire that feeds it and changes nothing.

**Outputs**

| Name | Carries | |
|---|---|---|
| Output | Any | The same as the input. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Input | Any input | | | Any kind of wire. |

## Frame

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/frame.png" width="432" alt="The Frame node">

A labeled box. Moving it moves the nodes inside.

Drag its corner to resize it. Double-click its title to rename it. A node belongs to the frame when it is completely inside.

It has no sockets.

## Group Input and Group Output

Every group has one of each inside. Group Input holds the sockets on the left of the group and Group Output the ones on the right.

Drop a wire on the dashed socket to add one. It takes the name, type and range of the socket at the other end. Double-click a name to change it, and press **×** to remove it. They cannot be added from the menu, deleted or copied on their own.

---

Previous: [Analyze](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes) · Next: [Effects](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes)
