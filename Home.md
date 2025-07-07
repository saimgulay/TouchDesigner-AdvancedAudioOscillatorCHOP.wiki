
AdvancedAudioOscillatorCHOP  

**Summary**

The AdvancedAudioOscillatorCHOP is a multi-voice, script-based oscillator for procedural audio synthesis. Implemented in Python using the Script CHOP, it supports per-voice waveform mixing, harmonic wavetable synthesis, and BLEP anti-aliasing. It outputs signals at audio or control rates and provides dynamically generated channel parameter pages.

The oscillator blends six waveform types (sine, square, sawtooth, triangle, noise, wavetable), supports additive harmonic shaping, and includes filtering. It does not require any input CHOPs and operates entirely via custom parameters.

Unlike the built-in Audio Oscillator CHOP, which offers a fixed waveform per output and limited modulation capabilities, this CHOP is modular, programmable, and designed for advanced sound synthesis or complex control signal generation.

See also: [Audio Oscillator CHOP](https://derivative.ca/UserGuide/Audio_Oscillator_CHOP)  , [LFO CHOP](https://derivative.ca/UserGuide/LFO_CHOP)  , [Pattern CHOP](https://derivative.ca/UserGuide/Pattern_CHOP)  .

---

**Contents**  
- Summary  
- Parameters – General Page  
- Parameters – Channel Pages  
- Output Behaviour  
- Audio Features  
- Operator Inputs  
- Info CHOP Channels  
- Common CHOP Info Channels  
- Common Operator Info Channels  
- Repository & Usage
- White-paper
---

**Parameters – General Page**  
Samplerate – The sample rate of the output signals in samples per second. Default: 44100.  
Numchannels – Number of oscillator voices. One output channel and UI page is created per voice.  
Numsamples – Number of samples output per cook.  
Transitiontime – Duration in seconds before oscillator output begins. Useful for synchronisation.  
Absolutetime – Absolute time (in frames). Read-only.  
Updatechannels – Pulse to regenerate per-voice parameter pages.

---

**Parameters – Channel Pages**  
Each oscillator voice includes the following controls:

Frequency – Oscillator pitch in Hz.  
Amplitude – Output amplitude of the oscillator.  
Sinemix – Gain for the sine waveform.  
Squaremix – Gain for the BLEP-corrected square waveform.  
Sawtoothmix – Gain for the BLEP-corrected sawtooth waveform.  
Trianglemix – Gain for the triangle waveform, integrated from square.  
Noisemix – Gain for white noise.  
Wavetablemix – Gain for the additive wavetable.  
Harmonic1–16 – 16 parameters to define the amplitude of each partial in the wavetable.  
Offset – DC offset applied to the waveform.  
Bias – Pulse width for square, shape skew for triangle.  
Phase – Initial phase shift (0–1).  
Smooth – Toggles sample-accurate pitch modulation.

---

**Output Behaviour**  
Output channels are named `oscillator_1`, `oscillator_2`, etc., based on the number of active voices. Audio is generated using custom synthesis routines per frame. A one-pole low-pass filter (cutoff: 8kHz) is applied to each output to reduce aliasing artefacts.

---

**Audio Features**  
- Polynomial BLEP correction for alias-free square and sawtooth  
- Additive harmonic wavetable synthesis  
- White noise generator  
- Triangle synthesis via integration  
- Per-voice filter and offset control  
- Dynamic custom parameter UI creation

---

**Operator Inputs**  
Input 0: –  
Input 1: –  
Input 2: –  
(This operator does not accept external CHOP inputs. All modulation is internal via parameters.)

---

**Info CHOP Channels**  
Extra Information for the AdvancedAudioOscillatorCHOP can be accessed via an Info CHOP.

**Common CHOP Info Channels**  
start – Start of the CHOP interval in samples.  
length – Number of samples in the CHOP.  
sample_rate – The samplerate of the channels in frames per second.  
num_channels – Number of output channels.  
time_slice – 1 if CHOP is Time Slice enabled, 0 otherwise.  
export_sernum – Serial number of export changes.

**Common Operator Info Channels**  
total_cooks – Number of times the operator has cooked.  
cook_time – Duration of last cook in milliseconds.  
cook_frame – Timeline-relative frame number of last cook.  
cook_abs_frame – Absolute frame number of last cook.  
cook_start_time – Start time of last cook in ms.  
cook_end_time – End time of last cook in ms.  
cooked_this_frame – 1 if cooked this frame.  
warnings – Number of current warnings.  
errors – Number of current errors.

---

TouchDesigner Build: 2022.2+  
Category: CHOPs – Script CHOP
