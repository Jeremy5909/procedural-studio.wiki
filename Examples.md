Open the menu at the top right and choose **Examples** to load one. It takes the place of your current patch, and **⌘ Z** brings yours back.

Every example is made from the same nodes you have in the add menu. Frames show what the parts are for. A few examples have groups of their own, and those can be opened as well.

[Documentation](https://github.com/Jeremy5909/procedural-studio/wiki) · [Guide](https://github.com/Jeremy5909/procedural-studio/wiki/Guide) · [All nodes](https://github.com/Jeremy5909/procedural-studio/wiki/All-nodes)

- **Sound:** [Keyboard Synth](#keyboard-synth) · [Talking Piano](#talking-piano) · [Generative Music](#generative-music) · [Drifting Chord](#drifting-chord) · [Spectrogram](#spectrogram) · [Wobbly Piano](#wobbly-piano)
- **Images:** [Marble](#marble) · [Julia Morph](#julia-morph) · [Lissajous Curve](#lissajous-curve) · [Reaction Diffusion](#reaction-diffusion) · [Motion Paint](#motion-paint) · [Black Hole](#black-hole) · [Falling Pendulum](#falling-pendulum) · [Ink](#ink)
- **Particles:** [Touch the Words](#touch-the-words) · [Swarm](#swarm) · [Cloth](#cloth) · [Eel](#eel)

## Keyboard Synth

![The Keyboard Synth example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/keyboard-synth.jpg)

Click the piano keys or use your computer keyboard. Every note sends out a colored ripple.

**How it works.** Two sawtooth Oscillators tuned slightly apart play each note, with a square wave below them. One Envelope sets the loudness and also opens a Filter, so each note starts bright and gets darker. Echo and Reverb come last.

The same Envelope draws a ring around the center, colored by the note. A Feedback Zone makes the picture a little bigger, turned and darker on every frame, which moves the ring outward.

**Things to try**

- Hold several keys for a chord.
- Raise Resonance on the Filter.
- Set Rotate on the Transform to 10.

## Talking Piano

![The Talking Piano example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/talking-piano.jpg)

A piano says a line from a 1961 speech, using only piano notes. Read the words in the picture as you listen.

**How it works.** A Sound File plays the recording, and a Filter makes the high parts louder so that consonants come through. Then **Sound to Notes**, a group made for this example, measures how loud the recording is at 62 piano keys with a Repeat Zone. It picks the keys that are louder than their neighbors.

Those notes go through a Keyboard, which only shows them, to an ordinary Piano. Open Sound to Notes to see the steps: Key Pitch, Key Loudness, Pick Key and Strike.

**Things to try**

- Open your own recording in the Sound File. Clear, slow speech works best.
- Swap the Piano for an Acoustic Guitar.
- Raise Threshold on Sound to Notes to keep only the loudest notes.

## Generative Music

![The Generative Music example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/generative-music.jpg)

Music that writes itself, with a glow in the color of each note.

**How it works.** Three wires run from Random to Quantize. The output of Random is a hollow diamond, so each wire carries its own number, and Quantize turns them into three notes of a pentatonic scale. One Oscillator plays all three. Math with Minimum cuts the tops off the wave, which makes it a little rougher, and a low Oscillator holds a drone underneath.

The same three notes make three pictures. Low notes put their glow on the left and high ones on the right, and the note sets the color. The last Math adds the three pictures into one.

**Things to try**

- Pull another wire from Random to Quantize for a chord of four.
- Change Scale and Root on Quantize.
- Change Rate on Random.
- Bring Min and Max on Random closer together to stay on fewer notes.

## Drifting Chord

![The Drifting Chord example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/drifting-chord.jpg)

Three pitches play as a chord, and every note swells on its own.

**How it works.** One Number holds three pitches and sends them out in one wire. A slow Oscillator adds a little vibrato to all of them, and one Oscillator plays the chord. Another Number takes the chord apart, and each note gets its own slow swell before Speakers mixes them.

**Things to try**

- Press **+** on Three pitches to add a note. To hear it swell too, click it in Each note and wire it up like the others.
- Change the slow Frequencies on the right.

## Spectrogram

![The Spectrogram example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/spectrogram.jpg)

Play the piano and watch the notes appear in Before. Hear them run together in After.

**How it works.** Sound to Spectrogram draws the Piano. Blur smears the picture sideways, which is time, so each note runs into the next. Spectrogram to Sound plays the blurred picture.

**Things to try**

- Turn Gate on Hold up to 1 while a note is ringing to freeze it.
- Set Size X to 0 and raise Size Y to blur the pitch.
- Put a Transform after the Blur and change Offset Y.

## Wobbly Piano

![The Wobbly Piano example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/wobbly-piano.jpg)

Play the piano and move the mouse to the right. The pitch wobbles like an old tape, and the stripes wobble too.

**How it works.** There are two Warps. One warps the sound of the Piano with a slow Oscillator, and the other warps a striped picture with a moving wave. Mouse X sets the Amount of both.

**Things to try**

- Raise Frequency on Wobble. Above about 30 Hz it turns into a new tone.
- Swap the Oscillator for Noise and a low Filter for an uneven wobble.

## Marble

![The Marble example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/marble.jpg)

Stripes that flow like marble.

**How it works.** X from Coordinates goes through a sine to make straight stripes, and a Color Ramp colors them. A Warp then moves the stripes by a Noise Texture. Time slowly changes the noise.

**Things to try**

- Set Amount on the Warp to 0 to see the plain stripes, then bring it back.
- Pick another preset on the Color Ramp.
- Change the number of stripes.

## Julia Morph

![The Julia Morph example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/julia-morph.jpg)

A Julia fractal that keeps changing shape.

**How it works.** The formula is z² + C. A Repeat Zone runs it 110 times for each pixel, with the squaring done in a frame called Square + C, and counts how long the pixel stays inside a limit. The count becomes the color. Time moves C around a circle, which changes the shape.

**Things to try**

- Change Radius in the frame called C.
- Lower Size in the Zoom frame to look closer.
- Lower Iterations to see the shape appear step by step.

## Lissajous Curve

![The Lissajous Curve example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/lissajous-curve.jpg)

A line from two equations, slowly turning.

**How it works.** In a Curve Zone, X is the cosine of T × 3 and Y is the sine of T × 2. Time is added to the first one, which turns the curve. The T output of Curve End sets the hue along the line.

**Things to try**

- Change the 3 and the 2 to other whole numbers.
- Set Draw to Filled.
- Wire something that depends on T into Thickness.

## Reaction Diffusion

![The Reaction Diffusion example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/reaction-diffusion.jpg)

The camera picture grows into maze-like patterns. Movement stirs them up.

**How it works.** A Feedback Zone blurs and then sharpens the picture on every frame. Doing that over and over makes stripes and spots of an even size, much like the markings on some animals. The Movement node adds new camera picture only where something is moving.

The picture above uses a Noise Texture where the Camera normally is.

**Things to try**

- Change Size on the Blur and Sharpen for wider or narrower stripes.
- Change Amount on the Sharpen.
- Press Reset loop on Feedback Start.

## Motion Paint

![The Motion Paint example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/motion-paint.jpg)

Move in front of the camera to paint and play a tone. Higher movement plays higher.

**How it works.** Movement finds what is changing in the camera picture, and Find Position gives its middle. Smooth steadies the position. A soft Shape is drawn there into a Feedback Zone that fades slowly, which leaves the trail. The height sets the frequency of an Oscillator, and the amount of movement sets its loudness.

The picture above shows the patch before the camera is started.

**Things to try**

- Change the color added in the Feedback Zone.
- Swap Movement for Color Match to paint with a colored object.
- Put a Quantize before the Oscillator to stay in a scale.

## Black Hole

![The Black Hole example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/black-hole.jpg)

Light bends around a black hole with a ring of glowing gas.

**How it works.** Each pixel follows a ray of light backward from the camera. A Repeat Zone moves the ray 70 steps, and at each step gravity turns it a little. It remembers the first two places where the ray goes through the disk of gas. After the zone, the sky is drawn in the direction the ray ended up going, and the gas goes on top. A wide Blur adds the glow.

The yellow wires carry positions in 3D: red is X, green is Y and blue is Z.

**Things to try**

- Change Height on the Camera to look from higher up or from the edge.
- Change Distance on the Camera to get closer.
- Raise Milky Way on Night Sky.

## Falling Pendulum

![The Falling Pendulum example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/falling-pendulum.jpg)

Four arms are stacked straight up. They tip over and swing, and the tip traces a glowing line. Hold the mouse button to pull the tip.

**How it works.** Gravity pulls each joint down in small steps. After every step, Keep the Length moves the joints until each arm has its own length again. That is enough to make the whole stack swing like a real one. A Feedback Zone keeps the line and fades it slowly. A new round starts every 60 seconds.

**Things to try**

- Press **R** to stack the arms again.
- Change Gravity on Falling Stack.
- Pick other colors on the Color Ramp.

## Ink

![The Ink example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/ink.jpg)

Ink that drifts and curls like a real liquid. Hold the mouse button and drag to pull it around.

**How it works.** A Feedback Zone keeps two pictures: the ink, and how fast each spot is turning. Two Warps set to Around move both of them along with the swirls. The Color Ramp comes after the zone, so its bands stay sharp. An Emboss makes the ink look wet.

**Things to try**

- Pick another preset on the Color Ramp.
- Change Size on Drag to grab more or less ink.
- Change Depth and Shine on Emboss.

## Touch the Words

![The Touch the Words example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/touch-the-words.jpg)

Words made of 16,000 dots. Move the mouse through them.

**How it works.** The Text is the spawn mask, so dots are born on the letters. One Follow brings each dot back to where it was born. Another has a negative speed and a short Reach, so dots near the mouse run away. Wander adds a little drift. The color of each dot depends on how far across the picture it was born.

**Things to try**

- Type your own words in the Text node.
- Raise Reach on the second Follow.
- Turn Swirl up.

## Swarm

![The Swarm example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/swarm.jpg)

Glowing dots chase the mouse. Hold the button to push them apart.

**How it works.** A soft circle around the mouse is the spawn mask, so dots appear near it. The Swarm group moves them. The mouse button starts an Envelope that raises Avoid, and the dots burst apart. A Color Ramp gives each one a color from its Random number.

**Things to try**

- Raise Swirl.
- Change Look to Solid.
- Pick another preset on the Color Ramp.

## Cloth

![The Cloth example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/cloth.jpg)

A sheet hanging in the wind. Hold the mouse button to grab it and throw it around.

**How it works.** The dots are a grid of 60 columns tied by Springs. The top row has Hold on, so it stays put. A Push pulls everything down, a Wander is the wind, and a Follow near the mouse pulls while the button is down. Look is set to Surface, which stretches a Checker Texture over the grid.

**Things to try**

- Put your own picture in place of the Checker Texture.
- Set Look to Lines to see the ties.
- Lower Stiffness for a stretchy sheet.

## Eel

![The Eel example](https://raw.githubusercontent.com/wiki/Jeremy5909/procedural-studio/images/examples/eel.jpg)

A springy body swims after the mouse. Hold the button to make it dart.

**How it works.** The body is a strip of dots, three across, tied by Springs. A wave travels from head to tail through Bend, so the body flexes. Slow down with Sideways only makes it hard to move sideways and easy to move along the body, and that turns the flexing into swimming. Only the head turns to the mouse, using a Follow.

**Things to try**

- In the Travelling Wave frame, change the 9 on the first Multiply to get more or fewer waves.
- Raise Count for a longer body.
- Lower Sideways only and see what happens to the swimming.
