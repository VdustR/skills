---
name: vp-divergent-prototyping
description: >-
  Explore genuinely different approaches to an open design, architecture, workflow,
  or creative decision with cheap, comparable prototypes. Use when the user wants
  alternatives or the obvious options are all variations of the same idea. Skip
  routine fixes and requests with a settled approach.
---

# Divergent Prototyping

Find a useful idea you would not have reached by polishing the first answer.
Treat prototypes as probes, not deliverables; keep the useful part, not
necessarily the whole prototype.

## Frame the decision

Name the decision, the outcome to judge, and one representative input or
scenario. Separate **fixed contracts** (including the user's decisions,
compatibility, accessibility, and safety) from **defaults that can change**.
If the request is underspecified, pick a reversible assumption and label it;
ask only when the answer would change what can safely be tried.

## Make the options differ where it matters

Identify the defaults likely to make all the options converge. Keep a
conventional baseline when it makes comparison clearer. Build the smallest set
that exposes different tradeoffs, normally three to five including any
baseline. Change a mechanism, composition, information order, ownership, or
another decision-relevant axis. Each option should have a one-line hypothesis:
what should improve, what it gives up, and what would disprove it. Drop near
duplicates before polishing.

Use a rough artifact when it is cheaper than arguing in prose: a thumbnail,
paper flow, mock, trace, or small runnable spike. Use the same scenario and
similar fidelity for every option. Show them side by side, or use a switcher
only if switching is cheaper or reveals a behavioral difference. Don't add
infrastructure or production changes just to explore.

## Keep evidence, then narrow

Rule out options that break a fixed contract. Compare the rest by what actually
changed for the chosen scenario, not by polish or novelty. Report:

- Which option or component to keep, and the observed reason.
- Which tempting option to drop, and why.
- The cheapest next test that could reverse the recommendation.

Keep the baseline if nothing beats it. Label unbuilt concepts and untested
claims; don't present them as experiments. Stop once another variant is
unlikely to change the choice. Move from exploration to implementation only
when it serves the request.

## Examples

- **Art direction:** Keep the character, setting, and gameplay readability.
  Try compositions with a distant silhouette, a large foreground obstruction,
  and a skyline split into stacked planes. Three palettes on the same shot
  do not count as three approaches.
- **Systems design:** Keep the public API and failure guarantees. Compare an
  inline operation, a queued job, and a durable workflow with the same
  duplicate-delivery and worker-crash trace. A different library with the same
  failure behavior is not a distinct option.

Inspired by [Lauren Tan's speedpainting analogy](https://x.com/poteto/status/2132991639727849748).

## Related skills

- [`vp-design-reasoning`](https://github.com/VdustR/skills/tree/main/skills/vp-design-reasoning)
  when the problem or fixed contracts are not yet understood.
