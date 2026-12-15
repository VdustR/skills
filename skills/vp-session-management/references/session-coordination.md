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
| Scope and authority | A paste-ready authorization: the user's verbatim words with their source and date, scope, each allowed side-effecting action (such as publish, deploy, or release), terminal state, stop conditions, and language. Harness permission checks do not count words relayed by another session as the user's consent, and some repository rules accept only the user's own words. List the receiver repository's human gates so the user can clear them once. |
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

## Direct and receive work

Turn the user's intent into a prompt the receiver can act on, keeping the
user's authorization apart from your proposed approach. Make clear who can
direct the work and which decisions the receiver owns.

As the receiver, follow the designated coordinator's direction within that
mandate. Test assumptions against local evidence. Make low-risk adjustments
that preserve the goal and shared contracts, then summarize consequential
changes at handoff. Raise conflicts affecting other owners or delivery with
the coordinator. Resolve tradeoffs at the lowest level with enough context
and authority. Ask the user only for decisions or permissions still missing.

If only the user can start or redirect work, prepare the exact prompt or
command for the intended session. Include enough context to proceed without
another relay. See [harness capabilities](harness-capabilities.md) for Claude.

## Provide context on demand

Start with the outcome, scope, completion conditions, confirmed constraints,
and next action. Include what the receiver needs before acting. Exclude
secrets and unrelated private context.

Give precise lookup instructions for additional facts. Explicitly tell the
receiver to read governing instructions and fetch optional context only
when a concrete decision needs it. Avoid loading the full chat, all linked
documents, or repository history on startup.

If a lookup is unavailable, continue independent work and ask only about a gap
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

## Continue or transfer responsibility

A continuation carries the same assignment to another session; it does not
create an independent task or automatically discharge the original owner.

1. Prepare the current scope, authorized endpoint, verified state, result
   locations, remaining obligations, and next action for the receiver.
2. Use an authorized handoff route and verify that the receiving owner accepted
   the stated responsibility. Sent, received, and accepted are distinct states.
3. Record the accepted responsibility boundary. The original owner retains any
   integration, verification, or handoff obligations not included in the transfer.

If acceptance cannot be confirmed, record an unverified transfer, retain the
last verified ownership, and continue safe work. Do not report the task as
transferred or complete. When delivery and preservation are established, route
closeout to `vp-session-wrapup`; archive authority remains separate.
