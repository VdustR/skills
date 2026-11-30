---
name: vp-session-wrapup
description: >-
  Close out an agent session: summarize the outcome and open items,
  preserve required results, and reclaim session-owned temporary files,
  generated artifacts, runtime resources, and temporary configuration. Use when the
  user ends, wraps up, hands off, or archives a session, including a
  conditional request to clean up whatever carries no risk or an authorized
  request to archive a completed delegated session. Boundary: use
  vp-retro for workflow improvement analysis after identifying a strong,
  actionable improvement candidate.
---

# Session Wrap-Up

Leave the session archivable: nothing important unrecorded, and nothing hidden
still running, staged, or half-finished.

## Conditional BYE

For a clear closeout request, interpret `BYE` as `BYE if no risk or TODO remains
for this session`. Honor explicit prerequisites and equivalent natural-language
requests regardless of case. A social farewell, quoted example, or question
about readiness or workflow rules does not authorize closeout.

Establish this session's responsibility from its initial assignment and any
explicit scope changes before deciding what counts as a TODO. A session assigned
only a subtask can finish when that subtask and its required verification and
handoff are complete. Unfinished work owned by a parent, sibling, or other
session is not this session's TODO merely because it is visible, related, or in
the same repository. Mention relevant external work separately without taking
it over or using it to block an otherwise complete subtask session.

If this session owns the overall goal, evaluate completion against that goal.
Delegating implementation does not remove responsibility for required subtasks,
integration, or final verification. Necessary work still pending in another
session remains a TODO or dependency blocker for the goal-owning session. The
same applies when an assigned subtask itself requires another session's output
to meet its acceptance criteria. Use the assigned responsibility, not the
session's parent or sibling label, to decide the boundary; resolve material
ownership uncertainty from the task context before claiming completion.

Complete authorized, safe remaining work before closeout. Identify unresolved
risks, unfinished obligations, required decisions, and incomplete verification.
When development used `vp-autodev`, read its maintained confirmation checklist
and linked working notes. An explicit session TODO used instead of the default
tracking issue blocks BYE until its recorded action is completed and verified.
Creating an issue discharges a TODO to create that issue only when the remaining
work is outside this session's acceptance criteria or responsibility has been
transferred under the rule below. Merge alone does not discharge closeout TODOs.
A recorded follow-up is still open work; recording it does not satisfy the
condition. Distinguish session obligations from optional future improvements
and intentionally retained state. Do not invent work to keep the session open.

A completed responsibility transfer is different from delegation. Exclude
transferred work from this session's TODOs only when the receiving owner has
confirmed the handoff, the transfer is within the user's authorized scope, and
this session's required handoff and verification are complete. A suggested
owner or a handoff note alone does not transfer responsibility. Unrelated work
does not block closeout.

An optional improvement awaiting approval is not an existing session TODO.
State its pending status separately. If session risks or TODOs remain, report
them and the next action without claiming the session is clear. Archiving and
other mutations still follow the applicable authorization rules.

Skipped or unverified naming, grouping, and other session bookkeeping from
`vp-session-management` are not task blockers or BYE TODOs. Report their actual
status without requiring harness repair. This does not discharge an undelivered
subtask, an unaccepted responsibility transfer, required preservation, or an
explicitly required archival result; evaluate those against the assignment.

### Validate blockers and actions

Before concluding that the session cannot BYE, verify each proposed blocker
against current evidence and this session's acceptance criteria. Remove stale,
irrelevant, optional, or already transferred items from the blocker list.
For every remaining blocker, validate the next action before recommending it:

- Name the actor, exact target and operation, and observable completion result.
- Check that the operation is supported, its prerequisites and permissions are
  available or obtainable, and the actor can actually perform it. Identify any
  missing prerequisite rather than presenting a conditional step as runnable.
- Explain how it reduces the risk, advances the assigned outcome, or obtains
  evidence needed for a decision. Reject vague advice, ineffective busywork,
  impossible operations, and retries with no new evidence or recovery condition.

Waiting for an external event is a dependency, not an executable action. Check
the current state once when useful; do not turn repeated polling or "wait
longer" into progress. If a genuine session obligation is blocked and no
controllable action exists, say so explicitly. Name the dependency owner when
known, the observable event needed to resume, and any verified feasible
escalation or responsibility-transfer option. Do not invent an action or claim
completion merely because neither the agent nor the user controls the wait.

Only after this check, classify the closeout state. For a non-ready result,
present the validated actions and prerequisites, or the explicit absence of a
controllable action, then ask whether the user wants AUTO Flow for the named
remaining scope. Explain what can run now and what remains gated. If only an
external dependency remains, make clear that AUTO Flow cannot remove it and
that later execution requires that prerequisite. The offer does not authorize
monitoring, scheduling, external messages, or unsupported automatic resumption.
If AUTO Flow is already authorized for that scope, continue its feasible work
without asking again; ask only for a new decision or required approval. After
acceptance, use `$vp-autodev` for development or the directly matching workflow
for other work. An AUTO Flow offer or acceptance never bypasses a risk gate.

### Closeout decision

Before reporting BYE readiness, completed closeout, or that a session can be
archived, check for live background work in that session. Reconcile the
host's current background tasks or terminals, where available, with the jobs
the session launched. Check surviving children, listeners, or managed jobs
when a launcher exited or its handle disappeared. Use the owning tool and
target-specific runtime evidence when the host has no task list.

During authorized cleanup, stop each finished task's session-only background
work and read back its terminal state and any known child or listener. Refresh
the inventory after the last cleanup or verification command that could start
work. A known leftover blocks closeout. If a relevant job's state or ownership
cannot be established, report readiness as unverified. Preserve shared work
and authorized ongoing services with a verified owner and continued purpose.
For a readiness question alone, report what still needs stopping.

Use the first applicable state below after completing safe, authorized work.
Report any additional blockers alongside it; the primary state must not hide
them. Risk means a concrete unresolved risk relevant to closing this session,
not hypothetical risk or the mere existence of retained state.

| State | Condition | Decision |
| --- | --- | --- |
| Unresolved risk | Closing would leave a concrete risk, such as exposed credentials or unique work without a safe recovery path. | BYE blocked; identify the risk and the action or approval needed. |
| Actionable TODO | Required work or verification remains within this session's responsibility and can proceed. | BYE blocked; continue authorized work or name the next action. |
| Waiting or blocked | A session obligation requires another result, a user decision, permission, or an unavailable service. | BYE blocked; name the dependency, owner, and condition for resuming. |
| Unverified | Evidence is insufficient to establish completion, ownership, or safe closeout. | BYE readiness unverified; identify the missing evidence and how to obtain it. |
| Ready to close | No unresolved session risk or TODO remains, including required verification and handoff. | BYE can complete, including when only confirmed transferred work, unrelated work, optional improvements, or intentionally retained safe state remains. |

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

Once the session otherwise qualifies as ready to close, check its evidence for
actionable improvements to skills, AGENTS.md, or local agent memory. A candidate
needs an observed problem, a feasible effective correction, and enough reuse
value to justify persistence. Identify the exact target, proposed change,
expected benefit, and a representative verification. Reject vague reminders,
unsupported diagnoses, impossible fixes, and changes already covered correctly
by existing guidance.

Present qualifying candidates to the user first, then apply `$vp-retro` to
classify them and refine the recommendation before reporting BYE completion. This
handoff does not itself authorize edits; preserve authorization already granted
within its scope, including an applicable auto-development request. An optional
proposal awaiting approval does not block BYE. With no qualifying candidate,
briefly report that no actionable retro improvement was found and skip retro;
do not manufacture a recommendation or make every goodbye a full audit.
Recheck closeout only if the analysis exposes a genuine in-scope risk or TODO.

## Archive a delegated session

For a coordinator archiving a delegated session, verify separate user
authorization covering the actor, exact target or unambiguous target scope,
and any conditions. A dispatch, a reporting arrangement, a group, or a BYE
verdict alone does not grant archive authority.

1. Read the target's current state against its assignment. Verify that the
   designated receiver accepted the required delivery with evidence, and
   confirm any separate responsibility transfer with its receiving owner.
   A completion report or sent handoff alone does not establish either.
2. Confirm that unique results are recoverable, no required work or concrete
   closeout risk remains, and nothing still requires the user's attention
   under the archive authorization. Preserve the chat when acceptance,
   recovery, or current state cannot be verified. Name the remaining owner
   and what they must confirm.
3. Recheck the target identity, relevant state, and current authorization
   immediately before the archive write. Stop on intervening work, a user
   hold, or stale evidence. Use a supported operation and read back archive
   status for that exact target. If the write outcome is uncertain, read
   current state before any retry.

Report the target's archive status separately. The coordinator's own BYE
status depends on its remaining obligations. Archiving itself requires
authorization that covers that different target.

## Report

Summarize the outcome, not the transcript: what changed, what is verified and
what is only assumed, decisions worth keeping, where the work lives, and the
next action for whoever resumes it.

Then inventory what this session created or started that outlives it, derived
from the session's own actions rather than a fixed checklist. Common sources:
Git and pull request state, scratch files and logs, processes and background
jobs, secret material, external or shared writes, and configuration changed
only to unblock the task.

Verify preservation and delivery separately: required results, evidence, and
recovery information must remain usable without this chat or its temporary
workspace, and the requested delivery endpoint must be verified. A pushed
branch does not substitute for a required merge or release; an issue does not
complete required work or transfer responsibility. Give retrieval references
for retained results, not just paths inside the session workspace.

## Cleanup

For an authorized BYE, default to reclaiming resources whose task-only purpose
has ended, within the user's cleanup authorization. Classify by ownership,
remaining consumers, and required preservation rather than a directory name,
file extension, or a prediction that something will never be useful again.
Read [resource cleanup](references/resource-cleanup.md) for the inventory,
decision rules, operation order, and verification.

Stop session-started execution and remove disposable local artifacts only after
protecting required results and checking dependencies. A verified retrievable
external release normally makes its redundant local artifacts disposable.
Keep permanent local installations and the files they need as ongoing-use
resources; their installers and intermediate output are separate candidates.
Protect pre-existing, shared, remote, sensitive, or uncertain state unless the
specific action is authorized and its safety established. Name cleanup targets
before acting and verify both resource release and preserved-result access.
Unresolved cleanup or preservation prevents a claim that closeout is complete.

Wrap-up closes work; it does not start unrelated implementation. Record a newly
found problem as a follow-up. Count it as a session TODO only when it affects
this session's assigned outcome or required verification; report unrelated
follow-ups separately without blocking closeout. Recording an in-scope problem
does not complete it. Improvement analysis follows the handoff above; applying
a recommendation requires authorization that covers that change. The operator's
standing memory rules can cover a memory write; they do not cover instructions
or skills.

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
