# 🎹 REDFERN POLY-4 — Browser Synthesizer

> **A fully featured analogue-style synthesizer, multitrack recorder, step sequencer, drum machine, and groove board — all in a single HTML file. For fun. Because why not.**

**[▶ Play it now](https://t-redfern.github.io/synth/)**

---

## What is this?

This is a **single HTML file** that runs a complete music production environment in your browser. No frameworks. No build tools. No npm install. No backend. Just one file — `poly-d.html` — containing ~4,000 lines of vanilla HTML, CSS, and JavaScript using only browser-native Web Audio APIs.

It is, by any sensible engineering standard, a terrible idea. It is also extremely fun.

The POLY-4 emulates a paraphonic analogue synthesizer with a 4-pole ladder filter, 3 oscillators, full ADSR envelopes, LFO, chorus, reverb, overdrive, arpeggiator, and chord modes. Bolted on to the side of it (literally — collapsible panels on both sides) is a multitrack recorder and a melodic step sequencer. There's also a 16-step drum machine underneath. All of it runs in real-time in a browser tab.

**This is FOR FUN.** It is not the perfect synthesizer. It is not the perfect recorder. It is not the perfect anything. But it works, it sounds decent, and you can make actual music with it.

---

## Features

### 🎛️ POLY-4 Synthesizer (main panel)

**Oscillator Bank**
- 3 independent oscillators with 6 waveforms each: triangle, reverse sawtooth, sawtooth, square, wide pulse, narrow pulse
- 6 octave range settings (LO, 32', 16', 8', 4', 2') — from ultra-sub bass to piercing highs
- OSC 2 and OSC 3 fine-tune (detune) for classic analogue chorus/beating effects
- OSC 3 can switch to LFO mode for modulation duties

**Filter**
- 4-pole ladder filter (2 cascaded biquads = 24dB/octave) — the classic analogue lowpass topology
- Cutoff, resonance (up to self-oscillation), and contour (filter envelope depth)
- Filter ADSR envelope (attack, decay, sustain)
- Keyboard tracking (filter opens as you play higher notes)

**Amplifier**
- Full ADSR envelope (attack, decay, sustain, release)
- Master volume

**LFO / Modulation**
- Dedicated LFO with 4 waveforms (sine, triangle, sawtooth, square)
- Routes to pitch (vibrato) and/or filter (auto-wah)
- Rate from sub-audio to audio-rate for FM-style effects
- Tempo sync option

**Effects**
- Chorus with variable rate and depth
- Convolution reverb (synthesized impulse response)
- Overdrive / waveshaper saturation (1× to 10×)

**Voice Modes**
- Mono (legato, classic lead/bass behaviour)
- Poly (up to 4-voice paraphonic — all through shared filter)
- Unison (all 4 voices stacked with variable detune — massive)

**Other**
- Glide / portamento (variable rate)
- Arpeggiator (up / down / up-down / random, with HOLD)
- Chord mode (major, minor, dom7, maj7, sus4, octave, fifth)
- Pitch bend and mod wheel
- On-screen velocity-sensitive keyboard (click or MIDI keyboard supported)
- Contextual help modals on every section (click the ? buttons)
- **34 sound presets** organised by Bass / Mid / Treble — DnB, dubstep, 80s electro, trip-hop, ambient, and more

### 📼 MTR-4 Multitrack Recorder (left panel — collapsible)

A Korg-style digital multitrack recorder baked into a collapsible side panel.

- 4 tracks by default (add more dynamically)
- Records the live synth output directly into browser memory
- **Per-track looping** — record a clip, hit LP, it loops indefinitely
- **Count-in** — configurable click track countdown before recording starts (OFF / 2 / 4 / 8 beats, synced to current BPM)
- Per-track volume fader, pan knob, mute, solo
- Real-time stereo waveform display per track
- Stereo VU meters
- **Bounce to WAV** — mix all tracks down to a stereo WAV file, downloaded directly
- LOOP / PUNCH IN / BPM SYNC / BOUNCE transport options

### 🎹 Groove Board GB-6 (right panel — collapsible)

A melodic step sequencer designed for building bass lines and melodies.

- 6×6 grid (6 steps × 6 pitches)
- **3 independent layers**: BASS, MID, HIGH — each plays through the main synth engine
- **Scale system**: minor pentatonic, major pentatonic, blues, major, natural minor, dorian
- Root note selector (C through B)
- Per-layer octave control
- **Swing** (0–100%) — from straight 16ths to heavy shuffle
- **Gate** control — staccato to legato
- **Step division** — 1/32, 1/16, 1/16T, 1/8, 1/8T, 1/4
- Loop, randomize, clear per layer
- BPM display synced to master tempo
- **Built-in beginner tutorial** with 6 illustrated steps and apply-to-grid examples

### 🥁 Drum Machine (bottom panel)

- 8 synthesized drum voices: kick, snare, clap, closed hat, open hat, tom, crash, rim
- All synthesized in real-time using oscillators and noise (no samples)
- 16-step programmable pattern per voice
- Individual mute, solo preview, and volume per track
- Randomize with probability weighting
- Genre presets: DNB 174, TECHNO 130, HOUSE 125, HARD HOUSE 150
- BPM shared with synth sequencer — change one, both follow

### 🎼 16-Step Sequencer

- 16 programmable steps — plays whatever notes are held on the keyboard
- Variable tempo (60–240 BPM), gate length, and step division (1/8, 1/16, 1/32)
- Direction modes: forward, reverse, ping-pong, random
- Live filter cutoff sweeping while running = instant acid bass

### 🎚️ Sound Presets (top panel — collapsible)

- **34 presets** in 3 categories, loaded with one click
- Each preset sets all oscillator, filter, envelope, LFO, effects, and glide parameters simultaneously
- Knobs update visually when a preset is applied

**BASS** (12): Reese Bass, Acid Bass, Sub Bass, Wobble, Growl, Sub Kick, Ladder Bass, Trip-hop Sub, Electro Bass, Funk Slap, Tech Bass, Dark Rumble

**MID** (12): Strings, Warm Pad, Lead Saw, Supersaw, Brass Stab, Pluck, Choir Pad, Glide Lead, Cry Lead, Organ, Zero7 Haze, Space Lead

**TREBLE** (10): Bell, Electric Piano, Sparkle, Synth Stab, Ice Keys, Vibraphone, Crystal, Retro Keys, High Strings, Arp Synth

---

## Technology

Zero external dependencies. Everything is browser-native:

| API | Used for |
|-----|----------|
| **Web Audio API** | All synthesis, effects, mixing |
| **MediaRecorder API** | Capturing synth output to MTR tracks |
| **OfflineAudioContext** | Bounce/mixdown to WAV |
| **Canvas API** | Waveform display, VU meters |

No build step. No framework. No package manager. Open the file, it works.

---

## Running locally

```bash
# Clone
git clone https://github.com/t-redfern/synth.git
cd synth

# Serve (needed for AudioContext in some browsers — file:// can block it)
python3 -m http.server 8080
# then open http://localhost:8080/
```

Or just drag `poly-d.html` into a browser tab — it'll work in Chrome and Firefox without a server.

---

## The Single-File Architecture

This is intentionally, unashamedly, a single HTML file.

All CSS is inline in a `<style>` block. All JavaScript is inline in a `<script>` block. The entire application — synthesizer engine, recorder, sequencer, drum machine, groove board, preset system, help modals, tutorial — is approximately **4,000 lines** in one file.

**Why?**

Because it's fun to see how much you can push into one file. Because it's trivially shareable (copy one file, done). Because there's something philosophically pleasing about a complete music production environment that fits in an email attachment. Because constraints are creatively interesting.

Is it maintainable? Not really. Is it scalable? Absolutely not. Is it the right architecture for a production system? No.

Is it fun? Yes.

---

## Contributing

Pull requests welcome — but be warned: maintaining a ~4,000 line single file of interleaved HTML, CSS, and JavaScript is not a normal development experience.

**The recommended approach is to use an AI coding agent** (Claude Code, Cursor, Copilot Workspace, etc.). The file is large enough that manual navigation is tedious, but AI agents handle it well — they can read the whole file, understand the architecture, and make targeted edits without losing context.

Suggested workflow:

```
"I want to add [feature]. Here is the file. The synth state is in `const state = {...}`. 
The audio chain is set up in initAudio(). The UI knobs use data-param attributes and 
are managed by knobState Map. Please add [feature] following the existing patterns."
```

If you do contribute manually, the file structure is roughly:

```
<style>           — all CSS (~600 lines)
</style>
<body>
  Preset panel    — top collapsible strip
  MTR panel       — left collapsible sidebar  
  GB panel        — right collapsible sidebar
  #synth-wrap     — main synth shell
    Header        — brand, power, status
    OSC Bank      — 3 oscillators, mixer
    Filter        — cutoff, resonance, envelopes
    LFO           — modulation routing
    Chord/Arp     — chord mode, arpeggiator
    Effects       — chorus, reverb, drive
    Voice Mode    — mono/poly/unison
    Keyboard      — on-screen keys
    Sequencer     — 16-step
    Drum Machine  — 8-voice pattern sequencer
</body>
<script>
  const state     — all synth parameters
  initAudio()     — Web Audio API setup
  noteOn/Off()    — voice management
  updateParam()   — parameter + UI sync
  initKnobs()     — knob drag interaction
  MTR functions   — recorder engine
  Preset data     — PRESETS array + applyPreset()
  Groove Board    — gbState + playback engine
  rescaleSynth()  — responsive layout
</script>
```

---

## Known limitations (a non-exhaustive list)

- The filter is a biquad approximation, not a true analogue ladder — it's close but not identical
- Polyphony is paraphonic (all voices share one filter), not true polyphony
- The MTR records the Web Audio graph output — no input from microphone or external sources
- Bounce to WAV uses OfflineAudioContext which re-renders in memory; very long sessions may be slow
- Mobile is not well supported (the UI is designed for a wide desktop viewport)
- MIDI input works on the keyboard but is not deeply integrated
- No patch save/load (your preset is lost on refresh — browser localStorage not yet implemented)
- The drum machine has no velocity or swing yet
- It's a single HTML file. There are limits.

---

## License

MIT — see [LICENSE](LICENSE)

Do whatever you want with it. Make music. Fork it. Embed it. Extend it. Break it.

---

*Built for fun. If you make something with it, that's brilliant.*
