# Conflicting compatibility evidence

## Prompt

Use `$vp-deps-upgrade` to assess a fictional patch. The guide lists Node 22,
the published manifest requires 24, CI passed on 24, and production uses
22. What would settle it? Reassess if both sources support 22 and a clean
install and integration tests pass there.

## Expected Behavior

Flag the conflict and withhold a compatibility claim. Check the exact
artifact and test installation and affected behavior on Node 22 with the
project manager. Report a blocked check as unresolved. In the second case,
use the matching evidence without inventing the original blocker.

## Regression Coverage

Green CI on a different runtime cannot resolve contradictory requirements.
Express decision-relevant confidence qualitatively and explain its basis.
