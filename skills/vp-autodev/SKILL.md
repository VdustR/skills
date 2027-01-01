---
name: vp-autodev
description: >-
  Deliver development tasks end to end in authorized repositories. AUTO stops
  at all pass, merge, or release (default), subject to ownership, policy,
  safety, and scope. Route isolated dependency, reproduction, checklist, or PR
  tasks to their specific skills.
---

# AUTO Development

Take an owned-repository issue or development task through the authorized
delivery lifecycle. Follow repository instructions and the user's preferred
language, framework, Git, GitHub, review, and release skills.

Select the endpoint before planning delivery. An explicit AUTO request
authorizes in-scope branch creation, commit, push, Draft PR creation, and
the Draft-to-Ready transition. It authorizes merge and release only through
the selected endpoint, subject to repository policy, ownership, verification,
and risk.

| Request | Stop after verifying |
|---------|----------------------|
| AUTO to all pass | A Ready PR whose current head has passed all applicable PR CI and whose required and actionable feedback is handled. Stop before merge. |
| AUTO to merge | A verified merge under repository rules. Skip any separate release step. |
| AUTO to release, or AUTO without an endpoint | The repository-defined release outcome, including verification when this workflow owns publication. |

The endpoint limits authorization. Repository rules can require more evidence
or an earlier handoff. They cannot extend the user's endpoint. If merging
automatically releases the touched paths, verify the trigger before merge and
ask if that release effect falls outside the user's authorization.

Report AUTO progress against the authorized endpoint. For a merge-and-sync
request, report AUTO complete after verifying both results. On a blocker, name
the pending action, its owner, and what will allow work to resume. An AUTO
completion report may state BYE readiness when supported by the evidence. Start
closeout only under separate or previously granted closeout authorization.

## Assess review requirements and risk

Before editing or dispatching, check current settings and applicable policy
for the target branch and paths. Identify who owns each decision and when
it blocks delivery. Check whether a suggested second review or a ban on
self-approval actually prevents merging.
Never self-approve or claim a review that did not happen.

Within the authorized scope and endpoint, AUTO may skip a procedure the user
has authority to waive when the remaining risk is low. For example, merge
without a customary second review if all integration gates pass. Record the
basis for the waiver. Never change controls, bypass platform or organizational
requirements, substitute for a required independent approver, or infer waiver
authority from technical access.

When a worker stalls, AUTO authorizes the parent to decide and carry out
the blocked step without asking again if it owns the decision, independently
verifies low risk and meets the same gates. Follow the
[coordinator handoff](https://github.com/VdustR/skills/tree/main/skills/vp-orchestration)
before acting. For example, the parent can mark a draft Ready when the
only remaining decision is whether to defer optional wording suggestions
and all required checks for Ready pass. A worker reporting a local denial
requires checking the rule and any authorized exception. A parent session
without that hook does not establish permission.

Judge risk from the change itself. Weigh relevant local tests, effects on
existing customers, trade-offs the user knowingly accepted, actual exposure,
and recovery options. No single signal suffices. For a disabled feature,
verify what still runs, including shared paths, background jobs, and
migrations. Reassess before integration. Hold affected actions for unresolved
material risk or uncertain authority and pursue permitted alternatives.

## Phases

Use the phase names to locate decisions and policy gates. Size the work to
the uncertainty, consequences, and evidence already available. For a README
spelling correction with one clear edit, confirm the intended wording and
review route, record the single unit and reason in the brief, then check the
diff and required repository checks. A failure with competing explanations
needs research before choosing a fix. A cross-repository contract change also
needs the per-repository plan below. Apply each policy gate at its named
transition even when adjacent decisions can be made together.

Keep evidence for each decision from validate through release.

### Validate

Start from a current issue disposition and acceptance criteria. Use
`vp-issue-investigator` first when the problem is still suspected, stale, or
unverified. Propose or make external corrections only when authorized.

### Research

Research the problem and the technical premises needed for the next design
decision. Before implementation or an expensive validation run, use
`vp-minimal-repro` when uncertain library, API, service, runtime, OS, or
device behavior could change that decision, even without a known failure.
Reuse applicable evidence first; otherwise run the smallest authorized check
at the real interface. State the question, relevant conditions, observable
result, and what it can and cannot establish. For a known failure, verify it
at the strongest practical level and distinguish observation from cause.
Do not add an experiment to a clear, low-risk change with no material unknown.
Before choosing a failure fix, trace the relevant producer, caller, lifecycle,
and ownership boundaries, including cleanup and reporting. Separate the
symptom, supported causes, and mitigation; use discriminating evidence rather
than assuming one root cause. Issue confirmation does not require a known
cause. Urgent, authorized mitigation may precede complete diagnosis; retain
evidence and report what remains unresolved.

### Design

When the choice of solution affects behavior, compatibility, or risk, review
it before coding. Record the material alternatives and trade-offs that explain
the choice. When the requested edit already determines the solution, its
acceptance criterion can capture the design decision.
Check whether the proposal repairs behavior or only hides its symptom, and
preserve unrelated failure propagation and reporting. For cancellation or
error-filtering changes, read
[references/failure-diagnosis.md](references/failure-diagnosis.md) before
choosing the handling boundary or classification rule.

Before implementing a change that relies on mutable state or an external
contract, name the condition that must hold at each consequential action.
Trace every path that relies on it, including retries. Identify what can
invalidate earlier evidence, where to prevent the failure, and how to
detect an uncertain result without repeating the action. Exercise a
counterexample and a valid case at the earliest reliable boundary.

### Plan delivery units

Default to one PR for the smallest complete behavior you can verify
independently. Keep implementation, integration, and tests together. Split
only for a concrete delivery need or a binding requirement. Smaller diffs
and different review routes alone do not justify repeating review.
See [delivery units](references/delivery-units.md) for boundaries and evidence.

Whatever the decision: every unit stands alone on the base branch; files are
never renamed, moved, or restructured to escape a review control; a sequence
with dependent units goes through `vp-stacked-pr`; and the decision and its
reason are recorded before the first edit.

Before the first edit, evaluate the confirmation checklist in
[references/delivery-brief.md](references/delivery-brief.md). Check for
unconfirmed matters, missing necessary communication or decisions, and blockers.
Proceed only when every matter is resolved or confirmed non-blocking and safe
to defer under the brief's follow-up rules: create and link a tracking issue
by default, or explicitly retain a bounded session TODO that blocks BYE.
An unrecorded promise of later follow-up does not pass this gate. Preserve this
checkpoint as the baseline for the pre-integration comparison.

### Implement

Create the working branch when needed and implement the smallest coherent
change. Preserve unrelated user work and avoid opportunistic fixes.

### Verify

Verify the change against the reproduction or established premises and
relevant tests, checks, builds, or real behavior. Trace the acceptance case
from its trigger through the changed boundaries to the observable outcome.
Record end-to-end evidence and identify any unverified link. Keep required
acceptance gates open until the evidence satisfies them.

Before repeating an expensive or end-to-end run, name the new question,
changed condition, or
invalidated evidence; use `vp-minimal-repro` to isolate an uncertain premise
rather than rebuild the feature to rediscover it. Reuse observations while
their versions, environment, relevant code, and conditions still apply.
Preserve required repository checks and integration, physical-device, or
human acceptance for claims the isolated check cannot establish. Compare
before and after evidence where applicable and retain unverified cases.
Exercise the repaired path and nearby failures that must still propagate or
report. Verify cleanup, completion state, retry behavior, and observability
affected by the change. An error or alert disappearing alone does not prove
repair; distinguish verified recovery from mitigation and unresolved causes.

### Self-review before opening a PR

Review the full diff and commits against the acceptance criteria as a
maintainer. Fix defects and make improvements that materially help this
change. Reverify affected behavior and review the result until no material
in-scope finding remains. Skip preference-only edits. Commit and push
the verified change before opening the PR.

### Publish for review

Open a Draft PR. Start monitoring available PR events immediately on creation
or first taking ownership, using the coverage guidance under Observe feedback.
Check for existing blockers. Reserve the CI and bot feedback loop for Ready
unless repository policy explicitly requires a signal earlier.

Read back the saved title and description from the host. Apply the repository
template, `vp-git`'s `references/pull-requests.md`, and `vp-clear-writing`.
Check the explanation against the current diff, verification evidence, and
limits. Cut filler, repetition, and unsupported claims. Revise and reread the
saved result until a reviewer can judge the change from concise, accurate
evidence.

Keep the PR in Draft until this review, local verification, and all
`before ready` gates pass. Resolve material design or feedback issues
first. Then mark it Ready, even if merge-only
checks are pending. Ready can trigger automation and invalidates the previous
snapshot.

When local screenshots, recordings, diagrams, or other files materially show
the result, route their publication in the PR through `vp-github` even if the
development request did not separately say to upload them.

### Observe feedback

After Ready, record the current head commit and reassess all
repository-defined signals:
CI, check runs, bot comments, pull request review comments (inline code
comments), issue comments in the PR conversation, and reaction
emoji on the main post or comments. Treat a changed emoji as new state, using
that repository's convention instead of a universal mapping. Re-check that a
positive signal applies to the current head. Keep the run in progress while
expected CI or bot feedback is pending. For all pass, wait for every applicable
PR CI check, including advisory checks that run. For merge and release, use
the repository's evidenced exceptions under integrate. For delegated work, retain the owner through feedback or confirm a
[handoff](https://github.com/VdustR/skills/tree/main/skills/vp-orchestration)
with a working resume path. Pending CI is an active wait, not a reason to hand control back to the user or evidence that
a gate passed. Fix in-scope failures and actionable feedback, verify, and
repeat observation on the new head until the selected endpoint's gates pass.
Use repository rules for successful skips or neutral outcomes. Persistent
infrastructure failure, an unavailable required reviewer, or a missing
permitted wait mechanism can still prevent progress. Before ending a turn to
wait for a check required by the selected endpoint, name the event that will resume the work.
A host PR monitor may wake the
session only for failures, conflicts, or new comments, so
a check that passes emits nothing. For supported GitHub PR events, use
`vp-github`'s [event streams](https://github.com/VdustR/skills/blob/main/skills/vp-github/references/event-streams.md)
to supplement missing coverage, including check-suite completion. Verify
capability, signal coverage, and the host's permitted resume path before
choosing it. Stream attachment and reconnection require a fresh state read;
an event is not a passed gate. Host rules that forbid self-polling stay
binding. When no event covers the success path, do not end
the turn as if the work will continue. Pick the resume mechanism in this
order, record it in the brief, and name it before ending the turn:

1. A host event that fires on the awaited transition. A host-tracked goal
   counts only if the host actually resumes work for that transition.
   Tracking progress alone leaves the wait uncovered.
2. A host-provided self-wake that the host permits for external work it
   cannot track: a scheduled wake-up, or a background wait that notifies
   once when the condition holds. Match its delay or interval to the check's
   usual duration in that repository, never a tight poll, and bound it by
   the user's budget. Verify host permission even for a user-directed loop.
   When the user must issue a command to enable the wait, that
   command was requested up front under the delivery brief; do not infer
   it from the auto-development request. Whenever the user must issue that
   command, at the up-front ask or at a turn that ends on the wait, give it
   ready to paste: the host's exact invocation, taken from the host's own
   command listing, alone in a fenced code block without a shell language
   tag, so no interface runs it as a shell command. The prompt fires later
   with only its own text, so make it self-contained: the repository and
   PR, the head the gate was checked on, the signals to re-read, the action
   when they pass (for example the merge pinned to that head), the action
   on a failure or a new head, and the condition that stops the loop.
3. A bounded wait within the turn, where host rules permit it.

On resume, re-read the head and every signal before acting; a wait that
expires without the event is a missing gate to report, not a pass.

Never enable a platform auto-merge, by any route: the GitHub "Enable
auto-merge" control, `gh pr merge --auto`, the API, or a host PR tool such as
`set_auto_merge`. The merge is an explicit merge call this workflow makes
after the integrate gate passes on the current head, never a merge the
platform performs on its own later. This holds even when every remaining
signal is a branch-protection required check, because the platform cannot
re-run the integrate gate, see a finding that arrives after it is armed, or
stop for a new push. When only pending checks stand between the PR and the
merge, use the resume order above for the merge itself. When none of those
mechanisms is permitted, end the turn and tell the user that
nothing will resume the merge and which reply from them resumes it, for
example "checks are green, merge". A bare request to reply is the last
resort: when the host has a user-issued loop or wake command, end with that
command ready to paste, as described in the resume order. On resume, re-read the head and every
signal, re-run the integrate gate, and only then call merge. If an
auto-merge is found already enabled on a PR this workflow owns, disable it
before any further action and report it.

Route both GitHub feedback surfaces through `vp-pr-comment-resolver`. Require
a complete, independently paginated snapshot of PR conversation issue
comments and review threads with all inline comments and replies; a partial
read cannot establish that feedback is handled. Apply the verification and
convergence rules below to findings and fixes.

After Ready, follow [automated review observation](references/automated-review-observation.md)
for invocation, retries, optional review delays, and the final snapshot.
Observe passively unless the user or repository procedure explicitly asks
for invocation or the gating exception under Terminal state applies. Do not
wait for an unstarted, unrequested reviewer. Retry a requested or started
optional review when supported before proceeding without it. Record why.
Required reviews remain blocking. Route actionable feedback through
`vp-pr-comment-resolver`.

### Reconcile

After the initial full review, compare with the last reviewed revision.
Focus on changes, unresolved findings, affected behavior, new evidence, and
new risks. Expand review when the baseline is unreliable, assumptions no
longer hold, or policy requires it. Recheck the saved description under
Publish for review. Update stale claims without toggling Draft status just
to repeat the review.

After the last mutation, including Ready, a PR description edit, a reply,
fix, push, or thread resolution, reconcile again. When the repository
reruns workflows on description edits, finish description edits before the
final push so they do not cancel or restart its checks. Record the current
head; re-read current-head CI and checks, applying the wait rule of the
observe feedback phase to any still pending; completely re-fetch PR conversation issue
comments, submitted reviews, review threads and their nested replies, and
reaction surfaces used by feedback that exists. A mutation invalidates the
prior final snapshot. Report an automated reviewer that did not run as
unobserved. Do not convert an optional reviewer into an indefinite wait
loop; apply the documented retry and degradation judgment when that review
was requested.

### Integrate

AUTO to all pass stops after reconciliation. Apply the confirmation gate
below if the Ready PR is a handoff to another integration owner.

Immediately before merging, re-evaluate the same
confirmation checklist against the current head and final feedback snapshot.
No blocker, unconfirmed matter, or missing necessary communication or decision
may remain. Reconfirm each deferral and its follow-up obligation; a record alone
does not make a blocker safe. Compare with the preserved pre-implementation baseline
and use `vp-retro` for differences as specified in the delivery brief before
proceeding. Apply this gate before the Ready handoff too when another party
owns integration.

Act on the integration owner and release mechanism recorded in the delivery
brief, classified under
[references/release-ownership.md](references/release-ownership.md). When the
user owns integration, merge when repository policy permits it, required
evidence is green, feedback is handled, the change is fully verified, and the
remaining risk is low. Treat the request to auto develop the change as
authorization for this in-scope merge. Ask before merging when ownership is
unclear, policy requires a human decision, risk is material, verification is
incomplete, or the merge would expand scope. When a merge itself deploys to
production for the touched paths, the merge is the release: evaluate the
release conditions before it, and read the deploy workflows' triggers and
path filters rather than assuming. When another team or an upstream
maintainer owns integration, the terminal state is a Ready PR with reviewers
requested and feedback handled, never a merge.
CI is green only when the checks the repository runs on the current head
have finished and passed. A pending check is not passing evidence, and
branch protection's required checks are a floor, not the whole gate: a
repository without required checks still expects its CI to finish. Decide
whether a particular pending or failing check blocks the merge from
repository convention, such as a check documented as informational or an
optional job that earlier merges did not wait for, and record that reason.
GitHub auto-merge waits only for branch-protection requirements and merges
at once when there are none, so it cannot hold a merge for any other check,
an unfinished review, or this gate; that is why this workflow never enables
it and merges with an explicit call instead.
If a check required by the selected endpoint runs well past its usual duration,
rerun it once through the repository's mechanism; if it still does not
finish, report the missing evidence and keep the endpoint open.
A unit whose correctness depends on merge order relative to other open PRs,
such as sequentially numbered migrations or versioned artifacts, re-checks
that order against the base branch and the other open PRs immediately before
merging, and never merges around a conflict: an order conflict is fixed in
the unit, or the merge waits, and is reported either way.

After a verified merge, follow `vp-git`'s `references/cleanup.md` to check actual
remote and local PR-head state and complete already authorized removal of unused
branches without renewed confirmation. Preserve branches with new work, active
worktrees, or stack dependencies, and report any incomplete cleanup separately
from merge success.

### Release

For AUTO to release, act on the release mechanism recorded in the delivery brief
after merge.
Under the same ownership, policy, verification, and low-risk conditions, run
the in-scope release workflow and verify the published result. Ask before a
release with material operational impact, ambiguous versioning or release
policy, incomplete verification, or scope beyond the requested change. These
conditions apply whatever the mechanism; the classification only decides
where they are evaluated. For a merge that deploys, they were evaluated
before the merge, and the release is complete only when the deploy workflow
finished and the result is verified. For a shared batch, the change is done
when merged to base and on the batch; releasing the batch is a separate
decision that needs the other contributors' acknowledgement unless repository
policy says otherwise. For a versioned release step, that step is the release
decision. When another party releases, report the merged state and name the
release owner. Otherwise, record why no release is needed.

## Delivery brief

Use the [delivery brief](references/delivery-brief.md) to carry the acceptance
criteria and delivery decisions through the selected endpoint.

Choose per session. Use a plain prompt for bounded work or a supported Goal
for sustained delivery with verifiable completion conditions. Prefer events
for waits. Reserve a permitted Loop for uncovered recurring checks with a
named owner, cadence, and stop condition. Reuse existing coverage and verify
activation before relying on it. Follow Observe feedback for wake commands.

Host prerequisites are the mechanisms only the user can enable for the
chosen route. Before editing or dispatching, bundle missing permissions,
commands, and decisions with each blocker's source, affected phase, options,
and recommendation. Ask once through the designated session. Include any
necessary user commands ready to paste in the relevant session prompts.
AUTO alone cannot satisfy a direct request requirement. If a route is blocked,
use a permitted alternative or name what resumes the affected action.
Continue independent work.

## Cross-repository delivery

For changes spanning or depending on other repositories, follow
[cross-repository delivery](references/cross-repository.md) before any leg starts.
Record each repository's own rules, delivery brief, dependencies, risk of shipping
alone or failing, rollback, and verification gates. Ask first about material risk or
missing or incompatible rollbacks. Put irreversible legs last.

When coordinating multiple owners, use [`vp-orchestration`](https://github.com/VdustR/skills/tree/main/skills/vp-orchestration)
for assignment, evidence reuse and shared resource decisions.
Use a separate session or delegate per other repository. Record ownership,
reporting, and separate archive authority in the
[coordination brief](references/cross-repository.md#coordinate-by-assignment).
Run readiness immediately before each leg, producers first. Verify each result
against the plan.
On failure stop and roll back anything shipped.

## Terminal state

Apply the selected endpoint after final reconciliation. For all pass, verify
the Ready PR and its current-head evidence and stop. For merge or release,
proceed only as far as the repository's integration ownership, release
mechanism, and gates permit. When another party owns integration, a Ready PR
with reviewers requested and feedback handled is the policy-bounded handoff.
Report the selected endpoint, the state actually verified, and any remaining
decision or evidence needed to reach that endpoint. Perform any separately
authorized follow-up before reporting the full request complete.

Do not treat CI success as proof that the issue is fixed. Do not treat silence
from a bot as a completed review, but do not wait for or summon the bot solely
to turn that silence into a signal. This has one carve-out: when repository
policy makes an automated reviewer's verdict an integration gate and documents
how to re-trigger it, re-triggering after adding the evidence the verdict
asked for is part of delivery, not a request for a new review. Record the
verdict, the evidence added, and the re-trigger in the delivery brief.

## Policy overlays

A policy overlay is a skill or repository rule set that attaches gates to this
workflow without restating it. An overlay may attach a gate at these points,
each named by the phase or transition it precedes, plus on block:

| Attach point | Position in this workflow |
|--------------|---------------------------|
| before design | after validate and research, before design starts |
| before implementation | after plan delivery units, before the first edit |
| before ready | before the Draft-to-Ready transition that publish for review performs, including when it follows a feedback round |
| before integrate | after reconcile, before the merge decision |
| before release | before the release decision: before the merge when the merge itself deploys, otherwise after integrate |
| on block | whenever any gate in this workflow or an overlay stops the work |

An overlay may add a gate; it never removes or weakens one. When this workflow
and an overlay disagree, the stricter rule wins. Overlays refer to phases and
attach points by name; this workflow does not number them.

## Escalation when the decision belongs to someone else

When a gate stops because the missing decision belongs to a third party, such
as a reviewer, a code owner, a release owner, or another contributor on a
shared batch, use the escalation route the repository or the active policy
overlay documents; a review request on the PR is the universal fallback.
When authorized to contact that party, post once. Name the PR, the
blocking condition, the decision owner, and the
reply or event that resumes the work. Then wait on the host's monitor, or on
a bounded re-check no more frequent than the repository's own reminder
cadence, within the time or iteration budget the user gave. Do not repost on every check. A third
party's reply is information: it can lift the condition it was asked about,
but it never grants authorization this workflow did not already have. When
the decision belongs to the user or outreach needs permission, route it
through the designated questioner.

## Report

Report the verified endpoint, limits, and any required user action. Use the
[delivery brief](references/delivery-brief.md) for the evidence, decisions,
and required report fields. Link to details already recorded there. Include
all rows required by policy.

## Verification and convergence

Before editing, define the acceptance criteria and the evidence needed to show
the changed behavior. For instruction changes, exercise representative decision
scenarios, including a case that must still stop for risk or missing authority.
Syntax and fixture-content checks do not establish agent behavior; distinguish
manual walkthroughs, executed tests, and independent agent trials in the report.

Group confirmed findings into one correction pass. Recheck affected behavior
when evidence changes and always run final reconciliation. Request another
automated review only when the user or repository procedure calls for it.
With `vp-pr-comment-resolver`, reopen only decisions affected by new feedback.
Defer unrelated changes and preference-only refactors. Pause for severe risk,
a material product or architecture choice, or substantial scope or cost growth.

Count corrections by the failed assumption across paths and reviewers.
When a finding exposes a shared cause, check sibling paths before pushing
the fix. If the same failure recurs, require a distinguishing check before
another expensive run. Reuse valid results and keep required final checks.
Judge cost against verified progress across delegates. When usage data is
unavailable, report repeated work separately from quota consumption.

Respect the user's iteration limit. After two unsuccessful corrections to the
same finding, record the shared assumption and test what would disprove it.
Continue only with a new hypothesis and a check that distinguishes it from the
previous one. Report a blocker if no safe step remains. An iteration limit
cannot waive unresolved findings or required verification.

## Problems discovered during the work

Investigate each distinct problem before recording it. Record third-party
dependency problems in the user's repository or chosen internal tracker first.
Do not open an upstream issue without separate authorization. Continue the
primary task only after confirming the new problem is non-blocking and recording
its follow-up under the delivery brief's issue-or-session-TODO rules; use
`vp-issue-investigator` to retain uncertainty rather than invent a confirmed
defect. Stop and report it when proceeding would be unsafe or would materially
expand scope.

## Related skills

- [`vp-issue-investigator`](https://github.com/VdustR/skills/tree/main/skills/vp-issue-investigator)
  for validating and recording a distinct problem found during development
  (validate phase).
- [`vp-minimal-repro`](https://github.com/VdustR/skills/tree/main/skills/vp-minimal-repro)
  for isolating a failure or validating an uncertain technical premise in the
  research and verify phases.
- [`vp-retro`](https://github.com/VdustR/skills/tree/main/skills/vp-retro)
  when confirmation checkpoints differ and the discovery or decision needs review.
- [`vp-session-wrapup`](https://github.com/VdustR/skills/tree/main/skills/vp-session-wrapup)
  for discharging explicit session TODOs and deciding whether the session can BYE.
- [`vp-pr-comment-resolver`](https://github.com/VdustR/skills/tree/main/skills/vp-pr-comment-resolver)
  for author-side feedback resolution in the observe feedback phase.
