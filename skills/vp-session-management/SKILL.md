---
name: vp-session-management
description: >-
  Open or fork Git project sessions in separate worktrees. Coordinate independent
  tasks and subtasks, session outputs, delegation, continuation, dependencies, reporting,
  transfers, and taking over stalled sessions. Hold only for real risk. Name or
  group sessions on request or when standing policy covers a new or changed
  objective. Grants no authority. Domain workflows own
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

## Place session files

Respect requested destinations and repository-managed state. For other files
the session creates, use a unique run ID under `~/.local/share/vp-agents/`.
Keep working files out of Documents by default.

- `tmp/<run-id>/` holds disposable work such as intermediate renders.
- `artifacts/<run-id>/` holds deliverables and evidence needed for acceptance.
- `recovery/<run-id>/` holds material needed to restore prior state. Exclude
  recovery storage from its own inputs. Never back up a backup during cleanup.

The producer records the owner, purpose, location, and retention condition
with retained files or in an existing durable record. Include the original
location for each recovery copy. At handoff,
tell the recipient what still needs acceptance and who owns cleanup. Keep
needed files accessible until acceptance. For later reclamation, publish a
[closed run record](references/run-record.md) only after all writers stop
and the whole directory qualifies. Apply vp-session-wrapup at BYE.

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

Before dispatch, check each assignment's actual rules and host permissions
with its delivery workflow. Resolve routine choices within the mandate.
Bundle missing decisions once through one designated questioner. Hold only
affected actions and continue independent work. When a receiver stalls,
[unblock it](references/session-coordination.md#unblock-a-stalled-receiver)
instead of waiting. For confirmed multi-session work, give the user the [parent and child prompts](references/session-coordination.md#prepare-the-prompts)
together, even when no further consent is needed.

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
  new session or owner. Transfer is complete when authorized and evidence shows
  the receiver took it; creating or forking a chat alone does not transfer
  responsibility. When the other side has stopped or does not respond, settle
  ownership by evidence instead of waiting for an acceptance.
- **Work role:** Research, implementation, testing, or review describes an
  assignment's role, not whether it is independent or a subtask.

Resolve uncertainty only when it changes a pending responsibility, authorization,
or acceptance decision. Do not infer independence merely because the receiver
reports directly to the user, or infer dependency merely from shared ancestry.
Reassess a relationship when the assignment materially changes; record the
changed responsibility rather than silently dropping an existing obligation.

## Hold only for real risk

Judge every wait, confirmation, and stop by its risk and the evidence at hand.
Hold an action, or ask, only when it:

- meets an enforced control: a permission prompt, hook, classifier, sandbox,
  or managed policy;
- needs another person's decision, such as a reviewer's approval or requested
  changes, or a decision the user reserved;
- is irreversible or reaches outside the workspace (a send, publish, deploy,
  deletion, or production write) beyond what the grant covers;
- widens access to or exposure of secrets, permissions, or private data; or
- rests on missing evidence that could change the result.

Otherwise decide and act within the mandate, and record the basis where the
next reader looks: the PR, the session notes, or the report. A reply,
acknowledgement, confirmation, or acceptance that would not change the action
is no reason to wait. A tool that cannot do a step is a limitation, not a
denial: use another supported route under the same authority, with computer
use as the last resort.

These five lines stay fixed because they protect decisions that belong to the
user, another person, or the platform. No session runs, retries, or routes
around an action that a control denied in another session, and taking over a
session's work never takes over its pending approvals.

## Preserve authority and ownership

Classification and this skill grant no permission to create, fork, message,
interrupt, archive, delete, or migrate sessions. Naming and grouping authority
does not authorize these operations either. Use only operations the user and
current harness permit. A coordinator grant that names its child sessions
covers messaging them and stopping and taking over a stalled child; stopping
a session never archives or deletes it. A user-owned chat and a temporary
in-process subagent are distinct execution surfaces; neither is an implicit
substitute for the other.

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

If isolation is unsupported, fails, or cannot be confirmed, never fall back to
a shared checkout. When no separate session is required, do the assignment
yourself as the dispatch-failure rule below allows. Otherwise report the gap
once and hold only that assignment; keep the last verified owner and continue
unaffected work.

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
do not assume a receiver started, accepted, or stopped work. Settle it with
the cheapest evidence available, such as the receiver's state or transcript.
Never run conflicting work beside a receiver that may be writing; when you
need its work, stop it before taking over rather than waiting. Continue
independent work meanwhile.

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
