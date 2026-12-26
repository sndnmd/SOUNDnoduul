# SOUNDnoduul

A synthesizer and step sequencer that lives in one HTML file and runs in the browser –
on a phone, a tablet or a laptop, online or offline.

**Play it:** https://sndnmd.github.io/SOUNDnoduul/
(add it to your home screen to use it as an app)

## What it does

- **4 synth voices + 1 percussion voice**, each with its own 16/32-step pattern,
  parameter locks per step (pitch, wave, filter, ratchets, chords), swing and scale lock
- **Sound engines:** classic waves (saw, square, pulse, organ, FM, kalimba, vocal …) and
  physically modelled instruments – a concert grand (Lune Physical from Open Grand),
  a plucked string and a modal percussion bank (marimba, vibes, bell, bowl, wood, glass)
- **FUGUE mode:** couple the tracks to one clock with per-track tempo, transposition and direction
- **XY tab:** a photo or the live camera as a touch surface with visual effects; one finger plays
  the theremin, two fingers shape the image; gestures can be recorded as modulation lanes
- **LFOs, macros, performance FX, tape delay, reverb**, pattern and macro chains
- **MIDI out** (Web MIDI) to send the sequences to other apps or hardware
- **Presets as photos:** a pattern is embedded invisibly in a picture – share the photo,
  load the sound. Audio and video recording built in.

## Running it

No build, no install: open `index.html` in a browser, or serve the folder from any static host.
The `piano/` folder holds the piano engine (loaded on first use); everything else is inline.

## Credits

Piano: [Open Grand](https://github.com/o-zhu/open_grand) – Lune Physical engine (MIT),
bitKlavier Grand calibration (CC BY 4.0). See `piano/NOTICE.txt`.

## License

GPL-3.0
