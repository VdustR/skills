---
name: vp-sound-design
description: >-
  Design, source, compose, synthesize and mix music and sound effects for
  films, games, interfaces and sonic branding. Integrate adaptive music,
  spatial sound and procedural audio into the project's game engine or
  runtime when requested.
---

# Sound Design

Decide what listeners should feel or recognize and what they must still hear.
For each creation, research relevant work and techniques online beyond the
[sound index](references/awesome.md). Link useful sources, note any access
limits and check the actual project's tools and constraints.

Choose the sound palette and the role of silence. Decide independently
whether to compose, synthesize, record, generate or source material. Music
is optional. For film, time cues to the picture and leave room for dialogue.
For an interface, make important feedback distinguishable on repeated use.

Check rights for the intended use, edits and distribution before using each
asset, sample or generated output. Retain source links, license evidence and
required credits. Replace unclear material. Stay within authorization for
costs, installations, external processing and publication.

For composition, synthesis or mix decisions, read the
[cue and mix guide](references/mixing.md). Compare alternatives at matched
loudness. If you cannot listen, leave the choice pending and say so.
Loudness alone cannot establish a creative preference.

## Interactive sound

For integration, follow the existing engine and mixer conventions and check
documentation for the project's version. Map events and state changes to
audible responses. Decide when a cue starts, changes, yields or stops.
Respect user volume and mute settings. Give loops, pending transitions and
event listeners an owner that releases them on exit or restart.

On a fresh launch, distinguish a platform blocking playback from a listener
choosing silence. If playback needs a gesture, make the available action clear
and verify that sound actually starts when requested. Preserve mute across
unrelated input and resume. Test a failed start followed by a retry for
duplicate or stale cues.

When a cue should follow the picture, listen as its source crosses the frame
and the camera moves. Compare the perceived direction with the visible
position after framing. Keep dialogue or music centered when the mix calls
for it.

Play through normal and rapid changes, interruption, pause, resume and
re-entry where applicable. Listen for late cues, stacked playback, abrupt
seams and sounds that mask important feedback. Keep asset-only work separate
from runtime changes.

## Listen and deliver

Audition the result in context on the intended playback path. Check balance,
distortion, timing and loop boundaries as applicable. Verify the actual export
or game build. Distinguish file measurements from listening and runtime tests.
Report untested paths. Preserve editable sources, cue or event mappings,
reproduction steps and rights records with the requested deliverable.

## Related skills

- [`vp-creative-video`](https://github.com/VdustR/skills/tree/main/skills/vp-creative-video)
  coordinates picture timing and reviews the combined film.
