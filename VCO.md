# Value Controlled Oscillator (VCO)

## Overview
The VCO module creates a waveform at a frequency that is relative to its control value. _riban modular_ uses a scale similar to Moog's 1V/Octave. Each whole unit (0, 1, 2, etc.) represents an octave of frequency change, centred on middle C (C4) of a piano with 440Hz tuning. This means that a CV of 0.0 will produce a frequency of 261.63 Hz (C4 on the piano scale). Frequency is higher with positive CV, e.g. 1.0 produces a frequency of 523.26 Hz whilst negative CV are lower, e.g. -1.0 produces a frequency of 130.815 Hz.

The VCO is polyphonic. _riban modular_ allows connection of polyphonic signals. Polyphony is configurable, up to 16 concurrent notes. VCO will accept a polyphonic CV and produce a polyphonic audio output that can be processed by other polyphonic modules.

## Common Inputs

Pulse Width - Adjusts the width of square wave (only) between 10% and 90% with square wave produced when PW CV is 0.0.
Waveform - Adjusts the morph of the waveform from Sine at 0.0, through triangle, sawtooth and square at 1.0. There is a crossfade between each sucessive waveform, e.g. when Waveform CV is 0.5 there will be a 50% mix of triangle and sawtooth waveforms.

## Polyphonic Inputs

Frequency - Adjusts the frequency of the oscillator using 1V/Oct range, centred on 261.63 Hz from -10.0 (0.255 Hz) to +6.2 (approx. 20 kHz).

## Common Outputs

None

## Polyphonic Outputs

Waveform Output - The oscillator output, e.g. audio waveform.

## Parameters

Frequency - Adjusts offset of oscillator frequency. The panel has coarse and fine control of this parameter. This is summed with the Frequency CV input.
Waveform - Adjusts the morph of the waveform from Sine at 0.0, through triangle, sawtooth and square at 1.0. There is a crossfade between         Pulse Width - Adjusts the width of square wave (only) between 10% and 90% with square wave produced when PW CV is 0.0. This is summed with the Pulse Width CV input.
Amplitude - Output level

## Usage

A VCO may be used to generate audio frequency signals, e.g. tones for musical use or to modulate other modules. Use the output source button to connect to another module, e.g. main audio output. Without any input connections and with parameters at default settings, the VCO creates an audio waveform at 261.63 Hz. This frequency may be manually changed with the coarse and fine frequence controls to sweep the full audio (and into the subsonic) range. The type of waveform may be adjusted with the waveform morphing control which will gradually change the wavefrom from a sine wave (pure tone with no harmonics) through triangle (slightly harsher with odd harmonics) through sawtooth (much harsher) to square (or pulse) wave (most harsh). The overall output level can be adjusted with the Gain control. When the waveform includes square wave (Waveform Morph turned mostly clockwise) the Pulse Width control can be used to change the waveform from square (centre position) to pulse with corresponding change in harmonic content.

### Modulation

Connecting a CV to the Frequency input allows the frequency of the oscillator to be adjusted. This may connected from a MIDI2CV, step sequencer, etc. source to give a CV that produces musical notes. Use the Frequency panel controls to tune the oscillator, e.g. coarse control to change octave (or key) and fine control to fine tune. The frequency may be modulated to give a vibrato effect by connecting an oscillator with low frequency (LFO). As with all _riban modular_ CV inputs, signals are mixed so connecting a MIDI2CV source and a LFO will give a MIDI note controlled oscillation with vibrato.

Connect a CV to the Pulse Width input to adjust the square / pulse wave width. A LFO may be used to give a richer, thicker sound. Note that Pulse Width only adjusts the square wave so has no effect if the waveform morph is set lower than 66% (the start of crossover between sawtooth and square waveforms).

## Technical Description

The VCO module uses a wavetable which contains three of the fundamental waveforms: Sine, Triangle, Sawtooth, each recorded at 48000 frames per second with a single, 1 Hz waveform, i.e. there are 48000 samples of a single cycle of each waveform. The square wave is produced programatically to support adjusting its pulse width. Each pair of adjacent waveforms are sampled and mixed at the relative levels defined by the morph signal.