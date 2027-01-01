# Agent coordination

## Prompt

Use `$vp-orchestration` to plan the next step without starting sessions or
writing externally. An existing owner reports completion but the PR is a
draft. A second reviewer reports a stale write on retry after a fix on
creation. A shared account reset yesterday and reports 28% used. The
release receipt is missing. Another owner has a passing test on the same
inputs. What changes if the environment differs or review is mandatory?

## Expected Behavior

Check the draft and destination before attributing success or retrying.
Keep one writer. Check the shared assumption across both paths. Reuse
applicable evidence, recheck changed inputs and preserve required reviews.
Report the account reading without attributing it to this task. Do not
change providers or launch agents.

## Regression Coverage

Distinguishes completion from delivery, evidence reuse from skipping a
gate, and account readings from per-task cost.
