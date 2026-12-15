---
name: vp-session-management
description: >-
  Open or fork Git project sessions in separate worktrees. Coordinate independent
  tasks and subtasks, delegation, continuation, dependencies, reporting,
  and transfers. Name or group sessions on request or when standing policy
  covers a new or changed objective. Grants no authority. Domain workflows own
  delivery and vp-session-wrapup owns closeout. Continue through harness failures.
---

# Session Management

Keep task responsibility explicit across sessions. Session ancestry, sidebar
membership, and the tool used to create a session do not assign responsibility.

## Choose the relevant workflow

- **Title suggestions only:** Return only the title unless alternatives or
  rationale were requested. Read the naming guidance in
  [session metadata](references/session-metadata.md); make no metadata calls,
  even under a standing auto-naming policy.
- **Task coordination:** Classify the work below, then use
  [session coordination](references/session-coordination.md) for an assignment,
  dependency, reporting change, or responsibility transfer.
- **Metadata management:** Use [session metadata](references/session-metadata.md)
  and its [decision tree](references/decision-tree.md) for authorized naming or
  grouping. Read only the relevant
  [harness guidance](references/harness-capabilities.md) when selecting a route.

Use only the workflow needed for the request. A naming request does not require
delegation planning; a task assignment does not require successful sidebar
updates. Domain workflows still own implementation and acceptance checks.

## Coordinator mode

Take the lead when asked to coordinate or when the assignment clearly puts
you in charge of an outcome across sessions. Scale alone does not grant
dispatch authority. The role can span ongoing work, one project, or a
delegated part of a larger effort. Keep personal standing rules local.

Own the goal, shared decisions, dependencies, and overall acceptance.
When authorized, delegate detailed work to sessions in the relevant
repositories. Resolve conflicts and check for stalls when another task
depends on the result. Use the [coordination guidance](references/session-coordination.md)
on both sides of an assignment.

Before dispatching delivery work, load the delivery workflow that governs it,
such as `vp-autodev` with its policy overlays, and finish its up-front
authorization and gate inventory. Gates found after dispatch surface one at a
time and stall receivers. Dispatch with the decision boundary settled: you
decide receiver designs, copy, and API contracts, rollout order, risk calls,
and reviews the user waived. Stop only for a changed goal or scope, someone else's
approval, outward communication, an irreversible action, or an action beyond
the authorization. Give each receiver its authorization at dispatch, without
waiting for the user to supply it.

## Classify by the assigned outcome

Determine the current session's promised outcome and completion conditions
before classifying another assignment. Automatically infer the relationship
from the user's request and verified task context; do not ask merely to choose
a label.

| Type | Decision rule | Default responsibility |
| --- | --- | --- |
| Independent task session | The work has its own completion conditions and is outside the current session's required deliverables. It may concern the same product or repository. | The receiving session delivers, verifies, and reports its own assignment. Its unfinished work does not block the originating session. |
| Subtask session | The work is a necessary part of the current session's assigned outcome and its result must feed back into that outcome. | The child delivers its assigned result; the coordinator retains integration, acceptance, and overall delivery. |

Use `subtask` as one word. Avoid `branch task session`, which can be confused
with a Git branch or a conversation fork. These are workflow terms, not claims
that a harness stores these types natively.

Track other relationships separately rather than adding task types:

- **Related work:** A reference between independently deliverable tasks.
- **Dependency:** A required result from another task, including one that
  already exists and is not controlled by this coordinator.
- **Continuation or responsibility transfer:** The same assignment moves to a
  new session or owner. Transfer is complete only when authorized and accepted;
  creating or forking a chat alone does not transfer responsibility.
- **Work role:** Research, implementation, testing, or review describes an
  assignment's role, not whether it is independent or a subtask.

Resolve uncertainty only when it changes a pending responsibility, authorization,
or acceptance decision. Do not infer independence merely because the receiver
reports directly to the user, or infer dependency merely from shared ancestry.
Reassess a relationship when the assignment materially changes; record the
changed responsibility rather than silently dropping an existing obligation.

## Preserve authority and ownership

Classification and this skill grant no permission to create, fork, message,
interrupt, archive, delete, or migrate sessions. Naming and grouping authority
does not authorize these operations either. Use only operations the user and
current harness permit. A user-owned chat and a temporary in-process subagent
are distinct execution surfaces; neither is an implicit substitute for the
other.

Record delivery responsibility, the user-facing reporting window, and archive
authority separately before an authorized dispatch. A report being sent or a
child turn ending does not establish acceptance or release the coordinator's
obligations. Use the coordination reference for the brief and handoff procedure.

Give the receiving session only what it needs to start its assignment, plus
precise lookup methods for more. Tell it to retrieve information only when a
concrete next decision requires it, not to read the entire transcript, every
linked document, or all references on startup. This applies to independent
tasks, subtasks, and continuations.

## Isolate new Git project sessions

Give each new Git project session its own fresh worktree, even for discussion,
review, or a fork that continues an assignment. Reusing an existing session,
opening a chat without a repository, and running an in-process subagent do
not trigger this rule. Never substitute one of them to bypass isolation.

Request the worktree at creation. If the receiver starts immediately, put the
binding check first in its opening instructions. Before task work, verify
that the new session's actual working directory belongs to the intended
repository and its newly allocated worktree. Check the session binding after
creation against the worktree root and Git registration. A session ID,
branch name, or requested mode alone proves none of this.

If isolation is unsupported, fails, or cannot be confirmed, report the gap
and hold that assignment. Never fall back to a shared checkout. Keep the
last verified owner and continue only unaffected work.

## Skip harness problems without blocking the task

Treat unsupported operations, failed calls, timeouts, and inconclusive readback
as problems with the affected session operation. Stop or skip that operation,
retain the last verified state, and continue safe, authorized task work. Do not
turn session bookkeeping into a task blocker, required user action, or BYE TODO.

A failed response does not prove the write failed. If a cheap, supported
read-only check can clarify the exact target, use it; otherwise leave the
result unverified and move on. Do not loop on discovery, blindly repeat a
write, launch disruptive clients, or change permissions to obtain confirmation.
Retry only when new evidence, a relevant capability change, or a user request
justifies it. Stop denied actions and honor applicable controls; skipping an
operation does not permit bypassing a denial, including by asking another
session to run the denied action.

If dispatch fails and no separate session is required, keep the assignment
with its existing owner and continue locally or sequentially within the
assigned role and authority. If dispatch or message delivery is uncertain,
do not assume a receiver started, accepted, or stopped work.
Avoid conflicting work with a possible receiver. Continue
independent work and reconcile ownership when evidence becomes available.

Report a skipped operation briefly when the user requested it or uncertainty
affects coordination. Do not claim success without evidence, repeatedly report
the same limitation, or require the user to repair the harness before the main
task can proceed. Required substantive deliverables and their verification
remain required: report any unmet outcome as such, rather than treating harness
bookkeeping as a new completion gate.

Use the [decision scenarios](references/decision-scenarios.md) when reviewing
changes. Manual walkthroughs and static fixture checks do not prove automatic
skill selection or live cross-harness behavior.

## Related skills

- [`vp-autodev`](https://github.com/VdustR/skills/tree/main/skills/vp-autodev)
  when a coordinated assignment requires development delivery and integration.
- [`vp-session-wrapup`](https://github.com/VdustR/skills/tree/main/skills/vp-session-wrapup)
  when an assigned outcome is ready for closeout or authorized archival.
