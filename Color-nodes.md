Changing, splitting and building colors. To mix or blend two colors, use [Math](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes#math).

[All nodes](https://github.com/Jeremy5909/procedural-studio/wiki/All-nodes) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [Examples](https://github.com/Jeremy5909/procedural-studio/wiki/Examples)

[Hue / Saturation / Value](#hue--saturation--value) · [Invert Color](#invert-color) · [Color Ramp](#color-ramp) · [Separate Color](#separate-color) · [Combine Color](#combine-color)

## Hue / Saturation / Value

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/hue-saturation-value.png" width="468" alt="The Hue / Saturation / Value node">

Shifts hue and changes saturation and brightness.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The changed color. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Hue | Number, wireable | 0 to 1 | 0.5 | Shifts the hue around the color wheel. 0.5 leaves it alone. |
| Saturation | Number, wireable | 0 to 2 | 1 | 0 is grey, 1 leaves it alone and 2 is twice as colorful. |
| Value | Number, wireable | 0 to 2 | 1 | Brightness. 0 is black and 1 leaves it alone. |
| Factor | Number, wireable | 0 to 1 | 1 | Blends between the original at 0 and the changed color at 1. |
| Color | Color, wireable |  | `#e8643c` | The color or picture to change. |

**Inside the group:** Separate Color and Combine Color with Math in between.

## Invert Color

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/invert-color.png" width="468" alt="The Invert Color node">

Flips colors to their opposite.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The flipped color. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Factor | Number, wireable | -10 to 10 | 1 | 0 leaves the color alone and 1 flips it fully. |
| Color | Color, wireable |  | `#ffffff` | The color or picture to flip. |

**Inside the group:** white minus the color, blended by Factor.

## Color Ramp

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/color-ramp.png" width="508" alt="The Color Ramp node">

Maps a number from 0 to 1 onto a gradient of any number of colors.

The bar has a marker for each color, called a stop. Drag a marker to move it, and double-click it to pick its color. ⌘ click or double-click the bar to add a stop where you clicked.

| Button | What it does |
|---|---|
| **+** | Adds a stop between the picked one and the next. |
| **−** | Removes the picked stop. |
| **Flip** | Mirrors the gradient. |
| **Even** | Spaces the stops evenly. |
| **Presets** | Replaces the stops with a ready-made gradient: Black to white, Blackbody, Fire, Cold to hot, Wavelength, Rainbow, Viridis or Magma. |

Position and the color next to it belong to the picked stop. With a marker selected, the arrow keys nudge it, Delete removes it and Enter opens its color.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The color at Fac. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Interpolation | Menu |  | Linear | How colors blend between stops. **Linear** is even, **Ease** is smoother near each stop and **Constant** makes hard steps. |
| Fac | Number, wireable | 0 to 1 | 0.5 | Where to look on the gradient, from 0 at the left to 1 at the right. |

**Used in:** [Marble](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#marble), [Wobbly Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#wobbly-piano), [Reaction Diffusion](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#reaction-diffusion), [Swarm](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#swarm)

## Separate Color

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/separate-color.png" width="232" alt="The Separate Color node">

Splits a color into Red, Green and Blue, or Hue, Saturation and Value.

**Outputs**

| Name | Carries | |
|---|---|---|
| Red | Number | The red part, or Hue. |
| Green | Number | The green part, or Saturation. |
| Blue | Number | The blue part, or Value. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Mode | Menu |  | RGB | **RGB** or **HSV**. The outputs are renamed to match. |
| Color | Color, wireable |  | `#e8643c` | The color or picture to split. |

## Combine Color

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/combine-color.png" width="232" alt="The Combine Color node">

Builds a color from Red, Green and Blue, or Hue, Saturation and Value.

**Outputs**

| Name | Carries | |
|---|---|---|
| Color | Color | The finished color. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Mode | Menu |  | RGB | **RGB** or **HSV**. The inputs are renamed to match. |
| Red | Number, wireable | 0 to 1 | 0.8 | The red part, or Hue. |
| Green | Number, wireable | 0 to 1 | 0.4 | The green part, or Saturation. |
| Blue | Number, wireable | 0 to 1 | 0.2 | The blue part, or Value. |

**Used in:** [Keyboard Synth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#keyboard-synth), [Generative Music](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#generative-music), [Julia Morph](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#julia-morph), [Lissajous Curve](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#lissajous-curve), [Touch the Words](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#touch-the-words), [Eel](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#eel)

---

Previous: [Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes) · Next: [Math](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes)
