# Check motion on the delivery clock

Use the final file, the intended edit and a record of source events. Inspect
the actual streams and decode in presentation order. For example, with
[FFprobe](https://ffmpeg.org/ffprobe.html) and
[FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html):

```sh
ffprobe -v error -show_streams -show_format final.mp4
ffprobe -v error -select_streams v:0 -show_frames \
  -show_entries frame=best_effort_timestamp_time,duration_time -of csv final.mp4
ffmpeg -v error -xerror -i final.mp4 -map 0:v:0 -map '0:a?' -f null -
```

Map original event times through trims, speed changes and stream offsets
to the player clock. Compare start, intermediate anchors and end against
visible actions, audio onsets and subtitle text, in and out points. Equal
durations can hide a late action followed by a short hold. A constant
offset suggests a shifted origin. Growing error suggests a rate mismatch.
Verify against the edit before changing either. Keep intentional leads,
pauses, cuts and variable frame intervals.

Watch the whole export at speed. For continuous movement, inspect adjacent
frames across the shot, including secondary motion such as a reflection.
Track a landmark's position or compare successive crops. For example,
replace the crop with a region verified on this export:

```sh
ffmpeg -v error -i final.mp4 -vf \
  'crop=160:90:40:60,signalstats,metadata=print:key=lavfi.signalstats.YDIF:file=-' \
  -an -f null -
```

For a feature moving steadily to the right, subtract consecutive x
positions and divide by elapsed presentation time. A large forward
step followed by a backward step deserves inspection even if the next
position is back on course. For a synchronized cue, subtract the intended
onset from the actual onset. A positive value means the cue is late.

Luma differences locate candidates. Small moving details can disappear
in an average. Compare with neighboring motion in the same shot. Inspect
freezes, reversals and spikes at full resolution before, during and after
the event. A planned cut can produce the largest change in the file.

When a caption or foreground object crosses the region, track a clear
feature or repeat on an aligned pass without that layer. Mark hidden
intervals unknown if neither works. Check the composite separately for
readability. Compare source, render and decoded output at the same event
to find where the fault first appears. Keep suspected causes provisional.

For a repeatable check, apply the two test mutations from
[vp-test-design](https://github.com/VdustR/skills/tree/main/skills/vp-test-design).
Keep the check passing through a renderer refactor that preserves output.
Inject a one-frame displacement between samples and verify it is located.
Keep a clean move with a title crossing and a planned cut as controls.
After a fix, rerun both and replay the surrounding sequence on the new file.

## Sample the story for coverage

Check the opening, actions, cursor targets and final state.
Derive the sampling rate from the duration so the sheet spans the whole file. A
fixed `fps=2` into a 4x2 tile covers the first four seconds and nothing else,
which reads as a failed recording when the action starts at ten seconds.

```bash
# Twelve moments spread across the whole file
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 final.mp4)
ffmpeg -n -i final.mp4 -vf "fps=12/$DUR,scale=420:-1,tile=4x3" -frames:v 1 grid.png

# A specific moment at full resolution
ffmpeg -n -i final.mp4 -ss 1.5 -frames:v 1 frame.png
```

Crop to the region that changes before scaling. A full application window at
420 pixels wide is too small to read the text that proves the action worked.
