All 80 entries of the add menu, in the same order. Each link has a picture and explains every socket and setting.

[Documentation](https://github.com/Jeremy5909/procedural-studio/wiki) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [Examples](https://github.com/Jeremy5909/procedural-studio/wiki/Examples)

## How to read the pages

- **Type** says what a setting is. A *wireable* one has a socket, so another node can control it.
- **Range** is how far the slider goes. A typed value can go past it.
- **Inside the group** appears on nodes that are built from other nodes. Double-click one in the app to open it.
- Positions in a picture go from 0 to 1. X starts at the left and Y at the bottom.
- A gate is a number that is on above 0.5 and off below.
- A mask is a picture used for its brightness, and Factor is the usual name for one.

## [Input](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes)

| Node | What it does |
|---|---|
| [Number](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#number) | Sets a number, puts several together, or shows what a wire carries. |
| [Color](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#color) | A constant color from a picker. |
| [Time](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#time) | Seconds since start. |
| [Mouse](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#mouse) | Where the pointer is on screen, from 0 to 1, and whether a button is held. |
| [Keyboard](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#keyboard) | An on-screen piano you play with the mouse or your computer keyboard. Notes wired in light up their keys and are passed on. It can play several notes at once. |
| [Coordinates](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#coordinates) | Where each pixel is: X, Y, distance to the center and angle around it. |
| [Camera](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#camera) | The live camera picture. |
| [Microphone](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#microphone) | The live sound from the microphone. |
| [Motion](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#motion) | How the device is tilted, and how hard it is shaken. |
| [Sound File](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#sound-file) | A sound loaded from a file. It plays while Gate is on, or with Once, one time through whenever Gate turns on. |
| [Web Request](https://github.com/Jeremy5909/procedural-studio/wiki/Input-nodes#web-request) | Downloads a picture, a sound or data from a web address. |

## [Signal](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes)

| Node | What it does |
|---|---|
| [Oscillator](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#oscillator) | A repeating wave, from very slow to high pitched: sine, square, saw or triangle. |
| [Noise](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#noise) | A random signal: white, pink or brown. |
| [LFO](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#lfo) | A slow repeating wave. |
| [Envelope](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#envelope) | Rises when Gate turns on, settles to Sustain, and falls when Gate turns off. |
| [Clock](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#clock) | Pulses at a tempo: a gate on every step, the phase through the step and a running step count. |
| [Count](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#count) | How many times its gate has turned on. Reset sets it back to 0. |
| [Smooth](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#smooth) | Follows its input gradually over a set time. |
| [Change](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#change) | How fast its input is changing, per second or across a picture. |
| [Hold](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#hold) | Keeps its input as it was, either while Gate is on or until Gate turns on again. |
| [Random](https://github.com/Jeremy5909/procedural-studio/wiki/Signal-nodes#random) | A new random number Rate times a second, between Min and Max. |

## [Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes)

| Node | What it does |
|---|---|
| [Image Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#image-texture) | A picture loaded from a file. |
| [Text](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#text) | Words drawn as an image. |
| [Shape](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#shape) | A circle, ring, polygon or star. |
| [Curve Zone](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#curve-zone) | Draws a curve. The nodes between Start and End run for every point along it and give its X and Y. |
| [Gradient Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#gradient-texture) | A smooth gradient across the image. |
| [Noise Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#noise-texture) | Cloudy fractal noise. |
| [Voronoi Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#voronoi-texture) | Cell pattern with a random color per cell. |
| [Checker Texture](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#checker-texture) | Alternating squares of two colors. |
| [Mandelbrot Fractal](https://github.com/Jeremy5909/procedural-studio/wiki/Texture-nodes#mandelbrot-fractal) | A Mandelbrot set texture. |

## [Color](https://github.com/Jeremy5909/procedural-studio/wiki/Color-nodes)

| Node | What it does |
|---|---|
| [Hue / Saturation / Value](https://github.com/Jeremy5909/procedural-studio/wiki/Color-nodes#hue--saturation--value) | Shifts hue and changes saturation and brightness. |
| [Color Ramp](https://github.com/Jeremy5909/procedural-studio/wiki/Color-nodes#color-ramp) | Maps a number from 0 to 1 onto a gradient of any number of colors. |
| [Separate Color](https://github.com/Jeremy5909/procedural-studio/wiki/Color-nodes#separate-color) | Splits a color into Red, Green and Blue, or Hue, Saturation and Value. |
| [Combine Color](https://github.com/Jeremy5909/procedural-studio/wiki/Color-nodes#combine-color) | Builds a color from Red, Green and Blue, or Hue, Saturation and Value. |

## [Math](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes)

| Node | What it does |
|---|---|
| [Math](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes#math) | Adds, mixes, blends and compares numbers, sounds and colors. |
| [Map Range](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes#map-range) | Remaps its input from one range to another. |
| [Quantize](https://github.com/Jeremy5909/procedural-studio/wiki/Math-nodes#quantize) | Snaps a 0–1 value to the notes of a scale, as a frequency and a note number. |

## [Convert](https://github.com/Jeremy5909/procedural-studio/wiki/Convert-nodes)

| Node | What it does |
|---|---|
| [Sound to Spectrogram](https://github.com/Jeremy5909/procedural-studio/wiki/Convert-nodes#sound-to-spectrogram) | Draws the last few seconds of a sound: time goes right, pitch goes up, and louder is brighter. |
| [Spectrogram to Sound](https://github.com/Jeremy5909/procedural-studio/wiki/Convert-nodes#spectrogram-to-sound) | Plays a picture as sound, one column at a time: height is pitch and brightness is loudness. |

## [Analyze](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes)

| Node | What it does |
|---|---|
| [Level](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes#level) | How loud a sound is right now, as a number. |
| [Movement](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes#movement) | White where a picture is changing, black where it is still. |
| [Color Match](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes#color-match) | White where a picture is close to a color, fading to black as it gets further from it. |
| [Find Position](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes#find-position) | Where the bright part of a picture is, and how much of the picture it fills. |
| [Audio Analyzer](https://github.com/Jeremy5909/procedural-studio/wiki/Analyze-nodes#audio-analyzer) | Splits a sound into Bass, Mid, High and Loudness numbers. |

## [Utilities](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes)

| Node | What it does |
|---|---|
| [Group](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#group) | An empty group. |
| [Feedback Zone](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#feedback-zone) | Carries values from one step to the next: one frame for images, a few milliseconds for sound. |
| [Repeat Zone](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#repeat-zone) | Runs the nodes between Repeat Start and Repeat End many times, carrying values around the loop. |
| [Menu Switch](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#menu-switch) | Passes through the input picked in its dropdown. |
| [Index Switch](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#index-switch) | Passes through the input numbered Index. |
| [Reroute](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#reroute) | A dot for bending and splitting wires. |
| [Frame](https://github.com/Jeremy5909/procedural-studio/wiki/Utilities-nodes#frame) | A labeled box. Moving it moves the nodes inside. |

## [Effects](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes)

| Node | What it does |
|---|---|
| [Filter](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#filter) | Shapes a sound: lowpass, highpass, bandpass, notch and more. |
| [Delay](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#delay) | Plays its input back after a set time. |
| [Echo](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#echo) | Repeats its input with fading echoes. |
| [Reverb](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#reverb) | Room and hall ambience. |
| [Distortion](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#distortion) | Soft clip, hard clip, wavefold or tube saturation. |
| [Panner](https://github.com/Jeremy5909/procedural-studio/wiki/Effects-nodes#panner) | Places a sound left or right. |

## [Instruments](https://github.com/Jeremy5909/procedural-studio/wiki/Instruments-nodes)

| Node | What it does |
|---|---|
| [String](https://github.com/Jeremy5909/procedural-studio/wiki/Instruments-nodes#string) | A string struck by a felt hammer or plucked. It fades like a real one, and hitting it harder makes it brighter. |
| [Piano](https://github.com/Jeremy5909/procedural-studio/wiki/Instruments-nodes#piano) | A piano: struck strings that ring while the gate is on and are damped when it turns off. |
| [Acoustic Guitar](https://github.com/Jeremy5909/procedural-studio/wiki/Instruments-nodes#acoustic-guitar) | An acoustic guitar with steel or nylon strings, plucked when the gate turns on. |

## [Particles](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes)

| Node | What it does |
|---|---|
| [Particles Zone](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#particles-zone) | Thousands of dots. The nodes between Start and End run for every dot and decide how it moves and looks. |
| [Swarm](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#swarm) | Makes dots move as a swarm: they follow a point, avoid each other, copy their neighbors and wander. |
| [Follow](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#follow) | Steers dots toward a point, around it, or with a negative speed away from it. |
| [Crowd](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#crowd) | Makes dots keep apart and move like the ones around them. |
| [Springs](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#springs) | Ties dots that spawn in a grid to their neighbors, like cloth, rope or jelly, and squeezes, stretches or bends them. |
| [Wander](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#wander) | Makes dots drift in slowly changing directions. |
| [Push](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#push) | Pushes dots by an amount across and an amount up. |
| [Climb](https://github.com/Jeremy5909/procedural-studio/wiki/Particles-nodes#climb) | Steers dots toward the brighter parts of a picture. |

## [Transform](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes)

| Node | What it does |
|---|---|
| [Transform](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#transform) | Moves, rotates and stretches an image. |
| [Warp](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#warp) | Moves parts of its input by a second input. A picture moves by color, toward bright parts or around them; a sound moves in time. |
| [Sample](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#sample) | Its Color input at one point (X, Y), or averaged over the whole image. |
| [Tile](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#tile) | Repeats an image in a grid. |
| [Mirror](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#mirror) | Mirrors an image left-right and/or top-bottom. |
| [Kaleidoscope](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#kaleidoscope) | Folds an image into mirrored slices around the center. |
| [Emboss](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#emboss) | Lights a picture as if it had bumps. Without a Height, its own brightness is the height. |
| [Blur](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#blur) | Softens a color by averaging it with its surroundings, with Gaussian or even (Box) weighting. |
| [Sharpen](https://github.com/Jeremy5909/procedural-studio/wiki/Transform-nodes#sharpen) | Brings out edges and fine detail in a color by pushing it away from its blurred surroundings. |

## [Output](https://github.com/Jeremy5909/procedural-studio/wiki/Output-nodes)

| Node | What it does |
|---|---|
| [Image Output](https://github.com/Jeremy5909/procedural-studio/wiki/Output-nodes#image-output) | Shows an image. |
| [Speakers](https://github.com/Jeremy5909/procedural-studio/wiki/Output-nodes#speakers) | Plays a signal through your speakers. |
| [Oscilloscope](https://github.com/Jeremy5909/procedural-studio/wiki/Output-nodes#oscilloscope) | Shows a sound as a waveform, or as a spectrum of its pitches. |

## Custom

Your own saved groups. The entry **Save selected group** adds the selected group to this list. See [Groups](https://github.com/Jeremy5909/procedural-studio/wiki/Guide#groups).
