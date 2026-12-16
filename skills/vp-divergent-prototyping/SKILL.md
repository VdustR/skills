---
name: vp-divergent-prototyping
description: >-
  Compare rough prototypes when a design, architecture, workflow, or creative
  direction is open and the tradeoffs are hard to see in prose. Use
  vp-design-reasoning to clarify unclear requirements or invariants first.
  Skip routine fixes and requests with a settled approach.
---

# Divergent Prototyping

Choose what to keep by trying different ideas on the same problem.

## Fix the terms of comparison

Name the decision, one representative scenario, and what success looks like.
Hold the user's decisions and required guarantees constant. Identify a default
you can challenge. Label reversible assumptions and resolve any uncertainty
that changes which options are safe to try.

## Make the difference observable

Build the smallest set of rough prototypes that exposes a meaningful tradeoff.
Include the current approach when it gives you a useful baseline. For each
idea, predict what improves, what it costs, and what would prove you wrong.
If two variants lead to the same choice for the same reason, drop one.

Try each approach on the same input at comparable fidelity. A thumbnail, a
paper walkthrough, or an event trace may reveal enough. Use a switcher only
when it makes comparison easier. Keep experiments out of production.

- **Composition.** Keep the character and setting fixed. To test whether the
  character stands out at thumbnail size, compare an open skyline with a
  foreground frame. Recoloring one shot leaves the framing question open.
- **Architecture.** An import must survive a lost acknowledgment without
  creating a second record. Trace the same retry through a client-side
  button lock and a server-side request key. Replay the request from a fresh
  client to see which mechanism still recognizes the import.

## Decide what survives

Reject anything that breaks a fixed contract. Show what you observed, what
you only predicted, and which tradeoff mattered. Recommend the whole approach
or just the part worth keeping. Explain what to drop. Keep the baseline if
nothing beats it.

Stop when another variant is unlikely to change the decision. Name the
cheapest next check and the result that would reverse your recommendation.
For the import, try two simultaneous requests with the same key. A second
record would rule out the proposed implementation.

Inspired by [Poteto's post on X](https://x.com/poteto/status/2132991639727849748).

## Related skills

- [`vp-design-reasoning`](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
  when a comparison exposes an unresolved rule or assumption about the system.
