# Session Coordination

Read this reference for task assignments, dependencies, reporting changes, and
continuation. Classify the relationship using `SKILL.md` before choosing an
execution surface. Classification alone does not authorize dispatch or messages.

## Establish the assignment

Use a concise brief with only the fields needed for the actual work:

| Field | What to establish |
| --- | --- |
| Outcome and relationship | Independent task or subtask, its completion conditions, and how its result relates to the originating task. |
| Delivery and acceptance | Who delivers, who accepts, who integrates, and what evidence establishes completion. Keep one accountable owner for each assigned outcome and name the owner of every open item. A receiver never commits the coordinator or anyone else to anything. |
| Scope and authority | Quote the user's words with source and timestamp (including time zone). Identify the scope, permitted effects, endpoint, stops and reasons. Separate granted authority from proposed instructions. |
| Language | The language for the whole session, not only its reports; write the brief in it. Repository artifacts such as commits and PR titles follow repository convention. |
| Shared resources | Test accounts, environments, and other mutable fixtures. Give each session its own test account; never let two sessions share one. |
| Dependencies | Required inputs, their owners, readiness evidence, and the condition that permits dependent work to start. |
| Reporting window | Whether the coordinator reports to the user or the user works directly with the receiver; where urgent blockers go and who follows up. |
| Archive authority | Any separate authorization naming the actor, target, and conditions. An empty entry leaves the session open. |
| Result location | Where the receiver preserves results and evidence so the accepting owner can retrieve and use them. |

For independent tasks, default delivery, acceptance verification, and direct
user reporting to the receiving session under its own assignment. A request to
open a task does not make the originator its integration owner. For subtasks,
default user reporting to the coordinator unless the user directs otherwise;
the coordinator retains overall integration and verification. Respect explicit
assignments over these defaults.

## Prepare the prompts

Once the user chooses multi-session execution, provide one paste-ready
standalone prompt per session in a single response. Label each with its
verified session link (or exact destination if no link exists) and **already authorized** or
**user must paste here**. Specify which actions still need direct consent.
Reuse sufficient grants. A forwarded quote cannot satisfy a direct-input rule.

For parent-led work, write each grant in the user's voice. Keep independent
tasks under their own owners unless the user assigns a coordinator.

- **Parent:** “I authorize you to direct the named child sessions within
  these limits, resolve shared decisions, stop and take over a child that
  stalls, and verify the combined result.”
- **Each child:** “I authorize you to follow the named parent's instructions
  within this assignment and to decide what it covers yourself. Report
  results and blockers to that parent first.”

Include the original grant verbatim with its source and timestamp. Name
the sole questioner, scope, allowed actions, endpoint, dependencies,
progress, next action, and acceptance evidence. Include the worktree check
for new Git sessions. Preserve prior stops and their reasons. Flag scope
changes, irreversible actions, external messages, and third-party approvals
that still need a decision. Keep proposed grants separate.
Never treat a proposed prompt as consent.

Choose the simplest supported form for each session. Use an ordinary prompt
for bounded work or a Goal for sustained work with a verifiable endpoint.
Prefer events for waits. Use an authorized Loop only for uncovered recurring
checks, with a cadence, owner, and stop condition. Check existing coverage
across sessions and verify activation. Use the host's actual command syntax
when needed (see [harness capabilities](harness-capabilities.md)).

## Direct and receive work

Follow the designated parent within the mandate. Decide what the mandate
covers by risk and evidence, as
[hold only for real risk](../SKILL.md#hold-only-for-real-risk) describes, and
record the basis. Send the parent only conflicts with shared contracts, new
risks, and missing permissions, through an authorized route. Include the
exact blocked action, source, timing, options, and recommendation. Continue
unaffected work.

Only the designated questioner (normally the parent) asks the user. Combine
open decisions and distribute answers within scope. If only a child can
obtain direct input, designate it for that question and suppress duplicate
requests. Reopen a decision only when its basis changes.

## Provide context on demand

Start with the outcome, scope, completion conditions, confirmed constraints,
and next action. Include what the receiver needs before acting. Exclude
secrets and unrelated private context.

Give precise lookup instructions for additional facts. Explicitly tell the
receiver to read governing instructions and fetch optional context only
when a concrete decision needs it. Avoid loading the full chat, all linked
documents, or repository history on startup.

If a lookup is unavailable, continue independent work and escalate only a gap
that affects a pending decision. Do not guess a consequential contract or turn
missing optional background into a task blocker. Identify stable session
targets through the current harness, not title matching, and resolve only the
sessions needed by the task.

## Dispatch and receive

Use a supported session or subagent operation only within its authorization and
execution boundary. A session-creation response identifies a session; it does
not prove that the task ran, the recipient accepted it, or the result is valid.
Record a verified session identity when available. Missing metadata or grouping
does not stop the assignment's safe execution.

For failed or uncertain dispatch, follow the recovery guidance in `SKILL.md`.

Verify a subtask result against its acceptance conditions and real artifacts
before consuming it or reporting the overall task complete. A receiver's
self-report is evidence to check, not acceptance by itself. Preserve required
integration and end-to-end checks with their assigned owner.

Verify what can be verified. Skip a check that existing evidence settles and
state the reasoning; when the reasoning is uncertain, have the strongest model
in the harness review it. Report to the user only checks that are needed and
that no agent can run, such as one requiring the user's fingerprint. Mention a
path verified in staging but not yet exercised in production or another region
briefly, not as a blocker. Never promise that someone will verify later.

## Reporting and escalation

Default to quiet coordination. Speak up when someone needs to decide, act,
or revise expectations. Release a waiting dependency as soon as its result
is verified. Save routine updates for the delegated closeout report in
`vp-session-wrapup`. Honor explicit reporting arrangements.

In single-window work, the coordinator reports to the user and retrieves the
receiver's result through an authorized route. In direct collaboration, the
receiver reports its assignment to the user and shares only what the coordinator
needs for integration. A user question in the receiving chat can be answered
there without silently transferring delivery or archive authority.

An explicit reporting change affects only that assignment. Keep the last
verified arrangement when intent is ambiguous; clarify only when the next
decision depends on it. Escalate time-sensitive risks or necessary decisions
through an authorized route. When a permission check blocks the receiver,
report the exact action once and continue other work. A send that reports
success or a queued status does not prove delivery. If a harness call fails,
retain the result, owner, and resume condition in accessible working state and
continue independent work; do not make successful message delivery a
prerequisite for unrelated progress.

## Unblock a stalled receiver

A receiver has stalled when evidence shows it will not move its assignment
forward: it stops to ask about something its mandate covers, its turn ends
without acting on a decision sent to it, it failed or ran out of context, or
it shows no progress after a message that needed action. A permission prompt,
another person's pending approval, or another line in
[hold only for real risk](../SKILL.md#hold-only-for-real-risk) is not a
stall; report it.

Go through these steps in order and stop at the first that works:

1. **Decide.** Settle what the mandate covers and send the decision with its
   basis through an authorized route. Check the receiver's transcript or state
   for the result; a send that reports success does not prove delivery.
2. **Take over.** If the receiver still does not act, or cannot, stop it when
   it may be running and confirm that it stopped. Continue its branch from
   your own worktree and record who took over, when, why, and from which
   commit on the PR, or in the session notes when no PR exists.
3. **Report.** Give the user only what stays held under a fixed line, with
   the exact action and what clears it.

Never let two sessions write one branch. If you cannot confirm that the
receiver stopped, continue on a new branch from its last commit and record
the switch. Git refuses to check out a branch that another worktree holds:
create a local branch from the receiver's branch (worktrees share refs, so
its unpushed commits come along) and push with `git push origin
HEAD:<branch>`. Read its uncommitted changes from its worktree without
writing there, for example with `git -C <worktree> diff`, and apply them in
your own. When the branch belongs to a repository your session does not
hold, start a replacement session there as a continuation instead.

A takeover returns the assignment to the coordinator that delegated it, so
it needs no acceptance from the stopped session. It inherits only the work:
a blocked action stays blocked, and a reviewer's requested changes still need
that reviewer.

## Continue or transfer responsibility

A continuation carries the same assignment to another session; it does not
create an independent task or automatically discharge the original owner.

1. Prepare the current scope, authorized endpoint, verified state, result
   locations, remaining obligations, and next action for the receiver.
2. Use an authorized handoff route and confirm from evidence that the receiver
   took the responsibility: its explicit acceptance, or its acting on the brief
   in its transcript, commits, or PR. A send that reports success is not
   evidence.
3. Record the responsibility boundary and its evidence. The original owner
   retains any integration, verification, or handoff obligations not included
   in the transfer.

Until that evidence exists, retain the last verified ownership, continue safe
work, and do not report the task as transferred or complete. Settle a silent
side by evidence instead of waiting: when the receiver never started, the
current owner keeps the work and continues it or hands it to another session;
when the previous owner stopped or does not respond, take over as
[unblock a stalled receiver](#unblock-a-stalled-receiver) describes. When
delivery and preservation are established, route closeout to
`vp-session-wrapup`; archive authority remains separate.
