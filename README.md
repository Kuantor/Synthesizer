# Synthesizer

A playable subtractive synthesizer in the browser, built on the Web Audio API. Plain HTML and JavaScript: nothing to install, no build step.

**Play it:** https://kuantor.github.io/Synthesizer/

## How it works

A subtractive synthesizer works by routing the oscillator through a low‑pass filter and then shaping the sound with an amplitude envelope. Its operating principle is similar to vintage models such as the Yamaha CS‑5 and the Moog Prodigy.

## Pages

- **Keyboard** (`volta-synth.html`): two oscillators → resonant low-pass filter → amp envelope; polyphonic.
- **Keyboard + Sequencer** (`volta-synth-plus-seq.html`): the same synth with a step sequencer.
- **Workstation** (`volta-workstation.html`): three synth voices plus drums.

## Playing

Use the mouse or your computer keyboard: **A S D F G H J K** are the white keys and **W E T Y U** the black ones. Hold several keys at once to play chords. Drag the faders, or focus one and use the arrow keys.
