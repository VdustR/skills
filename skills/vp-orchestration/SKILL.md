---
name: vp-orchestration
description: >-
  Coordinate authorized work across agents, sessions or model providers.
  Use as the coordinator when assigning ownership, reconciling evidence,
  taking over a blocked step or deciding whether to repeat costly work.
---

# Coordinate delivery

Use this policy at decisions that affect more than one owner or consume a
shared resource. Leave execution to the host's tools and procedures. This
skill grants no authority to start, contact, stop or move a session, change
providers, spend extra quota, publish or release.

## Before assigning work

State the outcome, the evidence that will prove it and any explicit stops.
Separate improvements that can ship independently from dependencies that
actually block delivery. Check for an existing owner and current progress.
Reuse that owner when possible. Delegate only when authorized and useful
or required by the applicable workflow.

Give each writer a distinct scope. Identify shared contracts, ordering,
rollback and who verifies integration. Quote the relevant authorization,
limits and endpoint. Share only the context the recipient may access.
Ask for the revision, environment, checks, evidence location and remaining
uncertainty. Keep these in the existing task record, not a second ledger.

## While waiting for feedback

Keep one owner through the agreed endpoint. A push, a pending check or a
question is a progress update. Use a resumable wait for the event that
can change the decision. Before closing an assignment early, confirm who
accepted the remaining work, what will wake them and what they should
read first. Respect explicit stops and host limits without keeping a
model busy.

On wake, match the event to the active assignment, revision and finding.
Coalesce duplicate notifications. Continue the current assignment when
possible. If it ended, resume the saved conversation with the changes
since handoff. Start fresh only when authorized and necessary. Record
which occurred before attributing cost to a restart.

## When a worker stalls

Identify the exact action, what stopped it and who can decide. Under AUTO,
take over a low-risk step within the original authorization and endpoint
once you verify the evidence yourself. Outside AUTO, check the existing
authorization for that action. Keep explicit stops, required independent
approval and enforced controls. A different session cannot waive them.

Confirm the worker has yielded the step and no retry is pending. Reconcile
any uncertain write at the destination. Recheck the target, revision,
applicable gates and consequences immediately before acting. If the step
is still needed and permitted, execute it once and verify the result at
the destination. Record the reason, evidence, outcome and next owner in
the handoff so the worker will not repeat it. If ownership or the result
is uncertain, hold that write and continue independent work.

## Before repeating expensive work

Compare new evidence with the last verified milestone across all owners.
Name the decision the next run can change. Count repeated failures by
underlying assumption even when paths, reviewers or sessions differ.
For example, stale data on create and retry calls for checking the shared
write condition before another full review.

- Reuse checks whose inputs and scope still match. Invalidate affected
  evidence when the revision, environment or assumptions change. Preserve
  required independent checks and final gates.
- Use available provider readings with their measurement windows. Keep
  shared account usage separate from attributable task cost. Without usage
  data, report observable repetition such as canceled builds or reviews
  without a new result. Do not convert those counts into quota estimates.
- If progress stalls, consolidate fixes and try the cheapest check that
  distinguishes competing explanations. With no new evidence or required
  check, pause the repeated action and report the blocker. Continue
  independent work within scope. Honor explicit budgets and obtain approval
  before substantial extra cost. Never switch providers to evade a limit.

## At handoff

Check the actual result against the endpoint. A finished session can leave
a draft, failed check or unverified release. Verify shared boundaries
independently. Before retrying an uncertain write, reconcile it at the
destination and confirm a single owner. Report what shipped, what remains,
who owns it and the event or decision needed to resume.

## Related skills

- [`vp-autodev`](https://github.com/VdustR/skills/tree/main/skills/vp-autodev)
  for an individual development lifecycle and its delivery gates.
- [`vp-session-wrapup`](https://github.com/VdustR/skills/tree/main/skills/vp-session-wrapup)
  for authorized closeout after delivery or handoff.
