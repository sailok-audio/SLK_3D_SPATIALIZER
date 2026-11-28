# Changelog

## 1.0.0 - 2026-11-25

First public release, for Windows 64-bit and REAPER 7: a zip with the VST3 plugin, its three
HRTF sets inside it, and its licences.

- A binaural scene panner: one instance on a scene track, up to 32 stereo sources, each a track of
  the project routed into the scene by the plugin (and given its routing back when removed).
- Binaural rendering with the Spatial Audio Framework: direction, distance (level, air absorption,
  near field), stereo width, per-source channel mode, the listener's yaw; a built-in HRTF set or a
  SOFA file, three measured sets included (SADIE II KU100 and H3, ARI nh2), loaded in the
  background.
- The map, from above or in 3D, with the camera brought down to the ears' height; selection,
  heights, widths, gains, levels and motions drawn on it.
- Motion: twenty-one Shapes set with knobs, Custom oscillators per axis, paths drawn on the map,
  free-running or synced to the tempo.
- Every setting automatable as a REAPER parameter; one REAPER undo point per gesture.
- Output modes Binaural, Speakers and Bypass; a room with presets and its EQ (low cut, high cut
  with their slopes, a bell, the room's sound drawn behind the curve); an output limiter, a meter
  and a master fader.
- Welcome cards at the first opening, which can be kept away at startup and shown again from the
  settings.
