# Rotating waves, heard

A wave that turns in the cortex makes no sound. Here it is given one.

**Open it:** https://mattsmear.github.io/browser_visond_spirals/ in Chrome, and press **Play**. The first visit fetches the instrument file (148 MB); please wait
for it once.

![The page: the movie with the wheel and its key, the lanes, the waves](docs/page.png)

One minute of widefield imaging of mouse cortex, from Nick Steinmetz's laboratory (Ye et al., below). Every
rotating wave in it is played as music, slowed twenty times, so that the ear may follow what the eye cannot.

## What you see

- **The movie.** Every pixel of the camera, frame by frame. Hue is the phase of the wave; the depth of the color is its
  amplitude. Where the cortex is quiet, the picture is white. At the top right, a wheel holds the colors, and the circle
  beside it names the two axes: r, amplitude; θ, phase.
- **The dot.** Each sounding wave has one source of sound, on its rim, where the phase is zero. The dot marks it, in the
  colors' negative. The same dot moves in the wheel, to the phase and amplitude under it.
- **The lanes.** Time runs to the right. In **x-t**, each row is one column of the camera image (72 of them, left
  to right, from the top of the lane down); in **y-t**, each row is one row of the image (127, top to bottom). A row
  is all its blocks of cortex taken together, as phase and amplitude at once; where they disagree, it fades.
- **Waves.** Each of the 233 rotating waves the authors found in this minute, as a bar.

## What you hear

Eight bars stand around the centre of each wave, 45 degrees apart. When the source crosses one, a note sounds: eight
notes of C pentatonic minor, C4 to F5, or of another scale named under **Scale** in Sound settings. A wave turning
one way climbs the scale; turning the other way, it descends. Two ears sit on the cortex, 2 mm
apart. Each hears the source softer and a little later with distance. So each wave also travels between your ears.
**Doppler**, in Sound settings, starts at 0; raised, the source sounds higher as it approaches an ear (3 semitones at
32 mm/s, at 3).

The instrument is a marimba. **Sound settings** offers the organ the sound was first made with, and every other
instrument of the General MIDI set. Where a wave is barely there (its amplitude at the source under the 1st percentile,
averaged over three frames), it is silent.

## To listen

- **Play**, or the space bar. **Speed** begins at 1/20 of real time; 1/40 to twice real time are offered.
- **Sound settings** opens with the page and covers the wheel. Close it with the same button.
- Mouse wheel: zoom in time. Drag: move. Point at a lane to read its phase and amplitude.
- **Sound settings**, under Waves: the instrument, the scale, Doppler, the time difference between the ears, glide, skipping the
  silence between waves, looping one wave.
- **Help** tells the rest.

## The data, and what was done to them

- Ye et al., "Brain-wide topographic coordination of rotating waves", *Science* 392, eadx1369 (2026); preprint,
  bioRxiv 10.1101/2023.12.07.570517. Data: https://doi.org/10.6084/m9.figshare.25884259 (part 1 of
  https://doi.org/10.6084/m9.figshare.27850707). Their code: https://github.com/zhiwen10/YE-et-al-2023-spirals.
- Session ZYE_0067_20221023_2, 2517 to 2577 s, left hemisphere; 2,100 frames, 35 a second.
- Phase, as the authors take it: the 2 to 8 Hz band of the frame-to-frame change, from 200 components of their
  decomposition, and its Hilbert angle. Amplitude: the size of that same signal over the mean image, in percent.
  The colors run from white at 0.030 % (the 1st percentile of every block and frame) to full color at 3.29 % (the
  99th).
- The waves, their centres and their radii are the authors'. Where on the rim the phase is zero is fitted here, frame by
  frame.
- The lanes: 8,139 blocks of 4 x 4 pixels inside the left hemisphere, taken together by column and by row,
  then drawn smoothed in time the way a place map is smoothed (each frame ten columns wide, then a Gaussian of half a
  frame). The movie and the sound are not smoothed.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, `visond_clip.js`,
  `save_files.js`, `roll_dots.js`, `spiral_sound.js`, `video_panel.js`, edits to `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the lanes (`img_*.u8`), the waves (`waves.json`), and `player.json`.
- `video/`: the movie (22 MB, 560 x 560, 35 frames a second; its time is the recording's).
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.
- `docs/page.png`: the picture above.

Made with ViSoND, https://github.com/Smear-Lab/ViSoND.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
