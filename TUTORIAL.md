# SLK_3D_SPATIALIZER - tutorial

From nothing to a first moving source, in about ten minutes. You need Windows 64-bit, REAPER 7
and headphones.

## 1. Download

Download the zip: <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases/latest/download/SLK_3D_SPATIALIZER-win64.zip>
(or the latest version on <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/releases>).
Windows only for now: there is no macOS or Linux build yet.

## 2. Install

1. Unzip it. Copy the folder **`SLK_3D_SPATIALIZER.vst3`** into
   `C:\Program Files\Common Files\VST3`, the usual folder of VST3 plug-ins (Windows asks for an
   administrator's permission there).
2. In REAPER: **Options > Preferences > Plug-ins > VST**, click **Re-scan**, then **OK**.

That folder is in REAPER's VST paths by default. If you keep your plug-ins elsewhere, copy it there
instead: REAPER only loads the plug-ins of the folders listed in *VST plug-in paths*.

The three HRTF sets come inside the plugin's folder (`Contents\Resources\SOFA`).

## 3. A first scene

1. Create a track named **Scene** and insert **VST3: SLK_3D_SPATIALIZER (Sailok Audio)** on it.
   Put your headphones on: the plugin starts in **Binaural** mode.
2. The window opens on an empty map, with three welcome cards that leave at your first gesture
   (*Skip* closes them; *Don't show at startup* keeps them away next time, and **SETTINGS > SHOW
   WELCOME CARDS** brings them back). **Right click on the map > Add source** and pick a track of
   your project (or select several tracks in REAPER and choose *Add selected tracks*). The source
   appears in front of you; that track is now heard only through the scene.
3. Play. **Drag the source** around the listener (the head in the middle, looking up the map): it
   moves left, right, behind you. **Ctrl + drag** sets its height. The wheel zooms the map.
4. In the column on the right, **SOURCE** shows the selected source: its position, its channel
   (Stereo, Mono, Left, Right), its level and its motion.

## 4. Make it move

1. In **MOTION**, switch the motion on: a **Circle** of the **Shapes** mode plays around the
   source's place.
2. Pick another tile (a Star, a Figure of eight, a Flyover over your head...) and turn its knobs:
   Width, Depth, Height, Rotate, Tilt, then Rate (in cycles per second) or **Sync** with a
   division of the tempo.
3. For your own motion: **Custom**, then an LFO per axis, or **Path** and **Draw** to draw it on
   the map.
4. Every knob is a REAPER parameter: touch one and create its envelope (*Last touched parameter*)
   to automate it.

## 5. Go further

- **Top / 3D** over the map shows the scene obliquely, each source at its height. From above, a
  **drag with the right button** brings the camera down to the ears' height.
- **ROOM** puts the scene in a room (presets, or your own); each source has its room send. Its
  **EQ** shapes the room's sound: drag the points of the curve, the wheel on a cut changes its
  slope.
- **SETTINGS > LOAD SOFA...** opens the plugin's SOFA folder: try the three sets on a bright
  sound moving up and down, and keep the one where you hear the height best. *DEFAULT* goes back
  to the built-in set.
- **Speakers**, in the bar over the map, renders the same scene for loudspeakers; **Bypass** lets you compare.
- **?** over the map shows every gesture of the map.
- **Ctrl + Z** undoes one gesture at a time, through REAPER's undo.

## Removing it

Select every source (**Ctrl + A** on the map) and remove them (**Delete**): the tracks get their
routing back. Then delete the plugin from the track. To uninstall it, close REAPER and delete the
`SLK_3D_SPATIALIZER.vst3` folder.

## Updating

Close REAPER, download the new zip and replace the `SLK_3D_SPATIALIZER.vst3` folder with the new
one. Your projects keep their scenes.

## Something does not work?

- **The plugin is not in the FX browser**: check that the `SLK_3D_SPATIALIZER.vst3` folder is in
  `C:\Program Files\Common Files\VST3` (the whole folder, not only what is inside it), then
  *Re-scan* in *Preferences > Plug-ins > VST*.
- **"REAPER API" message in the plugin's bar**: the plugin needs REAPER 7.
- **No sound from a source**: is the scene track playing, and the source not muted or silenced by
  another source's solo (its disc is dimmed)?
- Report a problem: <https://github.com/sailok-audio/SLK_3D_SPATIALIZER/issues>.
