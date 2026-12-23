Hearing and seeing the result.

[All nodes](https://github.com/Jeremy5909/procedural-studio/wiki/All-nodes) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [Examples](https://github.com/Jeremy5909/procedural-studio/wiki/Examples)

[Image Output](#image-output) · [Speakers](#speakers) · [Number](#number) · [Oscilloscope](#oscilloscope)

## Image Output

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/image-output.png" width="292" alt="The Image Output node">

Shows an image.

**Show as background** fills the window with the picture, behind the nodes. Only one can be the background at a time. Make the node bigger to see the picture more clearly.

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Color | Color, wireable |  | `#808080` | The picture to show. It also takes numbers, shown as grey. |

**Used in:** [Keyboard Synth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#keyboard-synth), [Talking Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#talking-piano), [Generative Music](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#generative-music), [Julia Morph](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#julia-morph), [Spectrogram](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#spectrogram), [Marble](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#marble), [Wobbly Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#wobbly-piano), [Reaction Diffusion](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#reaction-diffusion), [Swarm](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#swarm), [Lissajous Curve](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#lissajous-curve), [Touch the Words](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#touch-the-words), [Cloth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#cloth), [Eel](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#eel), [Motion Paint](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#motion-paint)

## Speakers

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/speakers.png" width="252" alt="The Speakers node">

Plays a signal through your speakers.

Several Speakers play together. A limiter keeps the total from getting too loud.

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to play. Several values in one wire are mixed. |
| Volume | Number, wireable | 0% to 100% | 50% | How loud it is. |

**Used in:** [Keyboard Synth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#keyboard-synth), [Talking Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#talking-piano), [Generative Music](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#generative-music), [Spectrogram](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#spectrogram), [Wobbly Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#wobbly-piano), [Motion Paint](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#motion-paint)

## Number

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/number.png" width="232" alt="The Number node">

Shows the live value wired into it, with a short history, and passes it on.

Handy for finding out what a wire carries.

**Outputs**

| Name | Carries | |
|---|---|---|
| Value | Number | The same number, passed on. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Value | Number, wireable | -10 to 10 | 0 | The number to show. A picture shows the value in its middle. |
| Decimals | Whole number | 0 to 6 | 3 | Digits after the decimal point. |

**Used in:** [Swarm](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#swarm)

## Oscilloscope

<img src="https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/nodes/oscilloscope.png" width="252" alt="The Oscilloscope node">

Shows a sound as a waveform, or as a spectrum of its pitches.

**Outputs**

| Name | Carries | |
|---|---|---|
| Through | Sound | The same sound, passed on. |

**Inputs and settings**

| Name | Type | Range | Default | |
|---|---|---|---|---|
| Audio | Sound input | | | The sound to show. |
| View | Menu |  | Waveform | **Waveform** shows the shape of the sound and **Spectrum** shows how loud each pitch is. |

**Used in:** [Keyboard Synth](https://github.com/Jeremy5909/procedural-studio/wiki/Examples#keyboard-synth)

---

Previous: [Transform](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes)
