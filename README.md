# SLK_3D_SPATIALIZER

**A binaural scene panner for REAPER** (Windows), by Sailok Audio. Place the tracks of a project
around the listener, hear them in 3D on headphones, move them with the mouse, ready-made shapes,
LFOs and drawn paths, and automate everything in REAPER.

![The plugin window: the sources on the left, the scene seen from above, the selected source's settings on the right](images/window.png)

*Version française du tutoriel : [TUTORIEL_FR.md](TUTORIEL_FR.md).*

> **Windows only for now** (64-bit, REAPER 7). No macOS or Linux build yet.

## Download and install

**[Download SLK_3D_SPATIALIZER for Windows (zip)](https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases/latest/download/SLK_3D_SPATIALIZER-win64.zip)**

1. Unzip it and copy the folder **`SLK_3D_SPATIALIZER.vst3`** into
   `C:\Program Files\Common Files\VST3` (Windows asks for an administrator's permission there).
2. In REAPER: **Options > Preferences > Plug-ins > VST**, click **Re-scan**.
3. Insert **VST3: SLK_3D_SPATIALIZER (Sailok Audio)** on a track and listen on headphones.

The three HRTF sets come inside the plugin's folder. To update, close REAPER and replace the
`SLK_3D_SPATIALIZER.vst3` folder with the new one. Step by step: [TUTORIAL.md](TUTORIAL.md).
Every version: [Releases](https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases).

**Requirements**: Windows 64-bit, REAPER 7 (tested with 7.82). It is made for **REAPER only**: it
uses REAPER's API to route the tracks into the scene; no other host is supported.

## What it does

- **One instance, up to 32 stereo sources.** Insert it on one track (the scene track); a right
  click on its map adds any track of the project as a source. The plugin does the routing for you
  (a send to the scene track, the track's own master send off) and undoes it when the source is
  removed.
- **Binaural rendering** with the Spatial Audio Framework: direction (a built-in HRTF set, or a
  SOFA file: three measured sets come with the plugin), distance (level, air absorption, near
  field), stereo width, Stereo / Mono / Left / Right per source, the listener's yaw.
- **A map seen from above, or in 3D**: drag the sources, set their height, width and gain, select
  several, see their level and their motion; the camera comes down to the ears' height to read
  the heights.
- **Motion**: twenty-one ready-made **Shapes** set with knobs (Circle, Star, Figure of eight,
  Spiral, Orbit, Flyover, Vortex...), or **Custom** oscillators per axis and **paths drawn on the
  map**, free-running or synced to the tempo.
- **Everything automatable**: every setting is a REAPER parameter, and each gesture in the window
  is one REAPER undo point.
- **Three output modes**: Binaural (the 3D scene, for headphones), Speakers (a classic stereo pan
  of the same scene) and Bypass (to compare).
- **A room around the listener**, with presets: first reflections that follow each source, then a
  tail, shaped by an EQ (a low cut and a high cut with their slopes, a bell) drawn over the room's
  sound; each source has its room send.
- **A master strip**: an output limiter (on by default, every sample under -1 dBFS), the meter and
  the master fader.

![The Motion section: a star of the Shapes mode, set with its knobs](images/motion.png)

![The ROOM tab: the room's size, its reflections and tail, its EQ](images/room.png)

## What the download contains

| File | What it is |
|---|---|
| `SLK_3D_SPATIALIZER.vst3` | The plugin (VST3, Windows 64-bit), with three HRTF sets in `Contents/Resources/SOFA` (their credits in `CREDITS.txt` beside them); *LOAD SOFA...* opens that folder |
| `INSTALL.txt` | How to install, update and remove it |
| `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` | The plugin's licence and those of the components it contains |

The plugin also writes your own room presets to `%APPDATA%\SLK_3D_SPATIALIZER\RoomPresets.xml`,
and whether the welcome cards show at startup to `Preferences.xml` beside it. Nothing else on your
computer is touched; the routing it makes lives in your REAPER projects.

## Credits and licenses

- **SLK_3D_SPATIALIZER** © 2026 Sailok Audio. **Freeware**: free to use, including in commercial
  productions; it may not be sold, redistributed or modified without permission ([LICENSE](LICENSE)).
  Please share the link to this page rather than the files.
- Built with [JUCE](https://juce.com) and the [Spatial Audio Framework](https://github.com/leomccormack/Spatial_Audio_Framework)
  by Leo McCormack; the other components and their licenses:
  [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
- HRTF sets: **SADIE II** (Audio Lab, University of York, Apache License 2.0) and the **ARI HRTF
  database** (Acoustics Research Institute, Austrian Academy of Sciences, CC BY-SA 3.0); details in
  `CREDITS.txt` beside the sets, inside the plugin's folder.
