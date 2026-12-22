# Music Maker

A bedroom music studio in a single web page. Play a riff on the keyboard, loop it, stack layers, build a beat, sing over the top — no account, no install, no backend. Everything runs in the browser with the Web Audio API.

**Live version:** https://franzferdinan51.github.io/music-maker/

## What it does

- **Playable piano** — two octaves, on touch, mouse, your computer keyboard (A–K rows), or a USB MIDI keyboard (Chrome/Edge on desktop)
- **Four sounds** — Keys, Bass, Lead, Pad
- **Scale lock** — pick a key and scale and every note you play is in key (on by default)
- **Chord pads** — one tap plays a full chord from the current scale
- **Drum machine** — 16 steps with presets (Four on the Floor, House, Hip Hop, Trap) and swing
- **Layers + looper** — record up to 4 instrument layers plus drums; the looper is bar-aligned with a count-in metronome and overdub, so parts stack in time
- **Voice layer** — record yourself singing or rapping for exactly one loop; it plays back in sync with the track
- **Tempo** — BPM slider plus tap tempo
- **Export** — download the finished loop as a WAV file

## Windows & iOS

- **Windows (Chrome/Edge):** full feature set, including USB MIDI keyboards. Add it to the desktop from the browser's install prompt.
- **iPhone/iPad (Safari):** tap Play once to wake the audio, use the Share button to save the WAV (Share → Save to Files), and add it to the Home Screen from the Share menu to run it like an app. Safari has no Web MIDI, so USB keyboards need desktop Chrome/Edge.

## In the works

- **LM Studio songwriting assistant** — describe a vibe and a local model builds the starter track (key, tempo, chords, drums, bassline, melody) right into the grid, with per-part help after that
- **Local music AI handoff** — send lyrics and style to ACE-Step running on the same network and pull the generated full song back into the app

## Tech

One self-contained `index.html` — hand-rolled Web Audio, no frameworks, no build step. Open it, serve it, or host it anywhere static.

Personal project.
