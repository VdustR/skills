---
name: vp-session-wrapup
description: >-
  Close, hand off, or archive agent sessions, including conditional BYE, safe
  cleanup, delegated reports, and authorized archives. Verify open work,
  preserve deliverables, and reclaim session-owned resources. Route actionable
  workflow improvements to vp-retro.
---

# Session Wrap-Up

## Conditional BYE

A closeout request such as `BYE` means close only when this session has no
remaining risk or TODO. Honor explicit prerequisites and equivalent requests
in any language or case. A farewell, quotation, readiness question, or
request to edit the workflow grants no closeout authority.

Determine responsibility from the assignment and explicit scope changes.
Resolve unclear ownership before claiming completion.

- **Subtask owner** — Verify the assigned result, dependencies, and handoff.
  Report other owners' open work separately.
- **Overall owner** — Verify required subtasks, integration, and final delivery,
  including delegated work. Pending dependencies still block the overall goal.
- **Transfer** — Release responsibility only after evidence shows an
  authorized recipient took it, by accepting or by acting on it, and this
  session verifies its handoff obligations. Naming a new owner or filing an
  issue alone cannot transfer work.

Finish safe, authorized work first. Check remaining risks, decisions, and
verification. For `vp-autodev`, read the confirmation checklist and linked
notes. A session TODO blocks BYE until its action is verified. If the action
was to file an issue, confirm the remaining work is outside scope or has
transferred. A merge cannot clear outstanding closeout work.

## Check readiness

Verify each blocker against current evidence. Prioritize concrete unresolved
risk, then actionable TODOs, then dependencies. If evidence is missing,
report readiness as unverified. Report all remaining obligations. Optional
improvements, unrelated work, and safely retained resources can stay open.

Check the session's jobs and terminals against what it started, including
surviving children and listeners. Use runtime evidence if the host lacks
a task list. A leftover task-only process blocks closeout. Unknown status
or ownership leaves readiness unverified. Preserve authorized ongoing
services with a known purpose and owner.

For a blocker, name the owner, supported action, prerequisites, and expected
result. If only an external event can unblock work, say so and identify the
resume condition. Offer AUTO Flow for remaining scope unless already active.
Continue authorized work without asking again. The offer grants no monitoring,
resumption, or additional authority.

Lead with the applicable verdict using the canonical English sentences below.
Translate the sentence naturally into the reply language and keep the phrase
`BYE flow` verbatim.

- Verified readiness before activation: `You can run the BYE flow.` Use this only
  when the assigned work and handoff are verified.
- Completed closeout: `The BYE flow is complete.` Use this only after authorized
  activation and passing closeout checks. End the closeout without inviting the
  user to run the BYE flow again.
- Known blocker: `The BYE flow is blocked.`
- Insufficient evidence: `BYE flow readiness is unverified.`

Recheck the closeout conditions on activation. Follow the verdict with the
reason, any required action, and the next owner and resume condition where
applicable. Report archive status separately using verified readback or the
remaining owner and condition. Requests to edit this workflow remain editing
tasks.

### Ready-to-close retro

When otherwise ready, present any observed recurring problem with a feasible
correction, target, benefit, and verification. Then use `$vp-retro` before
reporting completion. If none qualifies, say so and skip retro. Persistent
edits need their own authority.

## Preserve and report

Use the workspace or system temporary storage for scratch files. Verify
required deliverables, evidence, and recovery information at their intended
destinations outside temporary workspaces. Check the actual endpoint,
including any required merge, release, or sync. Local delivery can suffice
when requested. A chat answer needs no separate copy unless requested.

Return results, key decisions, retrieval links, and remaining obligations
through the agreed route unless an accepted transfer ended reporting.
Preserve failed reports for retry. Sending a report proves neither acceptance
nor transfer.

## Authorized cleanup

Read [resource cleanup](references/resource-cleanup.md) for scoped cleanup.
Inventory what the session started or changed. Name targets before acting.
Stop spent task-only processes and verify exit, including children and
listeners. Protect unique copies, holds, consumers, and recovery paths.
Reclaim only authorized, disposable session resources. Leave host-managed
worktrees to the host. Recheck live work and preserved results after the
last operation. Unresolved cleanup blocks completion.

## Archive separately

Require authorization covering the actor and exact target. Check current
state, closeout, receiver acceptance, recovery, and any remaining user action.
Preserve the chat on uncertainty. Recheck identity, holds, and intervening
work immediately before using the host's archive operation. Read back the
target status before claiming success or retrying. Report each target
separately, including the remaining owner and trigger for deferred archival.
Authority over a worker never extends to the coordinator by implication.

## Related skills

- [`vp-autodev`](https://github.com/VdustR/skills/tree/main/skills/vp-autodev)
  for the confirmation checklist and explicit TODOs handed to closeout after delivery.
- [`vp-git`](https://github.com/VdustR/skills/tree/main/skills/vp-git) for Git
  and pull-request state found during closeout.
- [`vp-long-running-processes`](https://github.com/VdustR/skills/tree/main/skills/vp-long-running-processes)
  for services that must be stopped or left running intentionally.
- [`fnox`](https://github.com/jdx/fnox/tree/main/skills/fnox) for secrets kept
  in an OS keychain or another fnox provider, and for checking what a session
  stored there.
- [`vp-retro`](https://github.com/VdustR/skills/tree/main/skills/vp-retro) when
  a strong, doable improvement has been presented, or the user requests analysis.
