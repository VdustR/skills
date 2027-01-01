---
name: vp-orchestration
description: >-
  Coordinate authorized work across agents, sessions or model providers.
  Use as the coordinator when assigning ownership, reconciling evidence,
  or deciding whether repeated work warrants more resources.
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
