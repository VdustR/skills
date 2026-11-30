---
name: vp-stretch-goals
description: >-
  Explore a substantially better outcome when the user sets an ambitious target,
  asks what work could disappear, or invites a fundamentally different approach.
  Use directly or during design comparison when the candidates share a changeable
  assumption. Routine tuning, regression diagnosis, and implementing a chosen
  solution belong to their existing workflows.
---

# Stretch Goals

Establish the outcome the user values, the current baseline if known, and the
behaviors that must survive. A numerical target is optional. Distinguish a
negotiable assumption from a fixed contract. For instance, time to actionable
CI feedback and time to complete every required check are different goals.

Look for a shared assumption that limits the current approaches. What work
could be avoided, moved off the critical path, or made unnecessary by changing
who owns a decision? Compare the most promising alternative with the current
approach. Explain what makes the gain plausible, what it costs, and what would
rule it out. A target expresses ambition and needs evidence before it can serve
as a forecast.

Use existing measurements first. If a mandatory serial step already exceeds
the whole-run target, report that bound. When a material uncertainty remains,
identify the cheapest observation that could distinguish the alternatives.
For uncertain external behavior, use a small reproduction. For a lasting
behavioral guarantee, identify the property and its boundary before choosing
a regression test. A successful isolated check supports only the behavior
it exercised.

Return the candidate, the assumption it challenges, and the evidence or next
check that decides whether to pursue it. Keeping the current approach is a
valid conclusion. When another workflow requested an alternative, return it
to that comparison with the same constraints and success criteria. Explore
within the user's scope and carry out implementation only when authorized.

## Related skills

- [`vp-design-reasoning`](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
  when an alternative needs a design comparison, contract, or ownership decision.
- [`vp-minimal-repro`](https://github.com/VdustR/skills/tree/main/skills/vp-minimal-repro)
  when feasibility depends on an uncertain technical behavior that can be isolated.
- [`vp-test-design`](https://github.com/VdustR/skills/tree/main/skills/vp-test-design)
  when a candidate property needs durable regression coverage.
