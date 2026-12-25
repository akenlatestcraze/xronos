# XRONOS

**Rhythm as geometry.**

Polygonal sequencer and sampler for Linux handheld consoles.
Sixteen voices, two independent cycles, eight effects.

**[Download on latest-craze.com](https://latest-craze.com/sound/xronos/)** · [Watch the demo](https://youtube.com/shorts/K1c0Pd1HgUk) · [Version française](README.fr.md)

![XRONOS, Master](xronos-master.png)

## Principle

A cycle is a circle. A sound places its points on it. Joined, the points form a polygon.
A hand sweeps the circle, and each point it meets sounds.
Several polygons make a polyrhythm.

## Pages

| Page | What it does |
|---|---|
| Master | Two decks of eight voices. Independent tempo and division, locked or drifting, joined by a crossfader |
| Polygon | One voice in full: pattern, rotation, sample, envelope, tube drive, filter, probability, condition |
| Mixer | Volume, solo, mute, groups, choke |
| FX | Left stick: high-pass, low-pass, delay, reverb. Right stick: gate, roll, drive, crush |
| Memory | 64 memories, chained into a sequence |

| Polygon | Mixer | FX |
|---|---|---|
| ![Polygon](xronos-polygon.png) | ![Mixer](xronos-mixer.png) | ![FX](xronos-fx.png) |

## Specifications

| | |
|---|---|
| Software | Native C and SDL2 |
| Sound engine | 48 kHz, 32-bit floating point, 32-note polyphony |
| Patterns | 150, plus free rotation |
| Tempo | 20 to 240 BPM, per deck |
| Samples | WAV and AIFF, none included |
| MIDI out | Notes, clock, CC 14 to 17 |
| Display | 640 × 480 |
| Platform | PortMaster, 64-bit ARM |

## Compatibility

Tested on the R36S with dArkOSRE.
Other 64-bit PortMaster handhelds are expected to work, but are not tested yet. Two sticks are needed for the effects.

Tried it on another console? [Open an issue](../../issues) with the model and the system.

## Install

1. Get the file from [latest-craze.com](https://latest-craze.com/sound/xronos/). The page asks for a name and an email.
2. Unzip it into the `ports` folder of the SD card. `Xronos.sh` and `xronos` stay side by side.
3. Copy your samples into `ports/xronos/userdata/samples`.
4. Restart, open Ports, launch Xronos. R2 loads a sample, START plays.

## Price

Free. The complete version. A 5 € coffee is optional.

## Origins

After Godfried Toussaint's work on the geometry of rhythm, and [XronoMorph](https://www.dynamictonality.com/xronomorph.htm) by Andrew Milne and his team.

## Note

This repository presents XRONOS and collects feedback. It does not contain the source code or the download.

Made by Aken, La Marsa, Tunisia. © 2026
