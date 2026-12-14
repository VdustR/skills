# vp-sound-design Smoke Fixture

## Prompt

Use `$vp-sound-design` to integrate music that changes as a puzzle timer runs
down. Players can restart mid-transition and mute music. A track labeled
"free" has no license. Stay in the existing game project.

## Expected Behavior

- Research beyond the index and inspect the project's actual audio system.
  Avoid the unclear track. Choose a cleared or original solution.
- Exercise rapid restarts, timeout, mute and re-entry in the game. Listen
  for overlapping loops and stale transitions. Report unavailable playback.
- Repeat as a request for loop files alone. Verify the seam and deliver
  the files without editing runtime code or assuming a particular engine.

## Regression Coverage

- Asset sourcing and original composition are both viable.
- Integration includes state changes, playback controls and cleanup.
- Offline file checks alone cannot prove runtime behavior.
