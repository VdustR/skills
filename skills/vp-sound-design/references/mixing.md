# Build and compare a cue

Give music a job across time, such as sustaining uncertainty through a
pause. Give an effect a specific event, material and distance. If both
announce the same gesture, try dropping one. Keep deliberate silence.

Follow the rhythm of the story. Make room for what matters by reducing
or dropping the competing layer. A run of actions can carry the rhythm
while the music drops out, or an effect can give way to a key word.
Listen through the transition in the final export to check what stands out.

## Make an editable take

For a procedural score, sketch a motif as pitch, beat, length and velocity.
Repeat it with one change in register, spacing or harmony where the
meaning changes. Leave rests for speech. At a constant tempo, schedule
each onset from the section origin plus beat offset times 60 divided by
beats per minute. Sum elapsed sections when tempo changes. Round absolute
times to sample positions once to avoid accumulating rounding error.

For a struck object, shape a short noise burst with a fast attack and
decay. Band-pass it for contact texture. Add quieter decaying oscillators
at the body's resonances. Vary damping for material and roll off highs
for distance. Fade exposed clip edges, then audition the attack against
the visible point of contact. Save patch settings, random seed, tempo
map, sample rate and tool versions.

Track creator, origin, license evidence, permitted edits, redistribution
and credit placement for each input, including samples in patches and
generated material. Check permission to share isolated stems separately.
For restricted inputs, supply acquisition instructions when permitted.

## Compare in context

Print voice, music, effects and ambience from a common origin through
their tails. Check each alone, then together. Align the audible transient
with the intended event, allowing expressive offsets. Automate gain or
carve competing frequencies under speech. Check peaks after summing and
after encoding. Retain bus processing settings to rebuild the master.

Compare alternatives over the same passage with the same picture and
playback path. Measure each mix over that window, for example with
[FFmpeg's ebur128 filter](https://ffmpeg.org/ffmpeg-filters.html#ebur128-1).

```sh
ffmpeg -hide_banner -i passage.wav -af ebur128=peak=true -f null -
```

For comparison copies, turn the louder mix down by the integrated
loudness difference in dB. Recheck levels and listen in both orders.
Skip normalization of silence. Include a reduced arrangement or effects
alone when useful. Compare intelligibility, intent, sync and fatigue.
Keep the prior mix if neither improves the brief. Without playback,
report only measurements and leave the listening decision open.
