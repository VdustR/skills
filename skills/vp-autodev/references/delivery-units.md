# Delivery Units

Default to one PR for the smallest complete behavior that can be verified
independently. Keep the changes needed to demonstrate that behavior together,
including tests. Leave unrelated work outside the unit.

## Choose the boundary

Use one end-to-end acceptance case to find the boundary. For example, keep
an export control, request handler, and file writer together when the result
to verify is a downloaded file with the requested contents. Different owners
can review their parts of the same PR. Apply every required review and approval.

Split only when a user instruction, repository rule (including a binding
size or review cap), or concrete delivery need calls for it. For example,
a migration may need to ship and prove compatibility with existing clients
before a new client rolls out. Use the fewest coherent units that meet the
constraint. Verify each on its intended base and the combined outcome in
delivery order.

A smaller diff, separate technical layers, different review routes, or the
ability to deploy separately alone does not justify repeated reviews. Account
for repeated context, checks, and release costs. If no safe boundary meets
a mandatory rule, report the conflict before proceeding. Never invent flags,
stubs, or compatibility code just to pass a gate.

## Invariants

These hold whatever the decision:

- Every unit stands alone on the base branch: it builds, passes the checks the
  repository runs, and leaves behavior coherent when it is the only unit
  merged so far.
- Files are never renamed, moved, split, or restructured to escape a review
  control, path rule, or size rule. A control that seems wrong is reported as
  a separate problem, not worked around.
- A sequence whose later units depend on earlier ones is delivered through
  `vp-stacked-pr`, with the dependency order recorded.
- The decision and its reason are recorded before the first edit. A later
  change to the decision is recorded with what changed and why.

## Record

One row per unit, kept in the delivery brief:

| Unit | Scope (paths or components) | Review route | Depends on | Reason for the boundary |
|------|-----------------------------|--------------|------------|-------------------------|

Link each unit to its acceptance evidence in the brief. Record the trigger,
observable result, and any gaps as verification proceeds.

A single-unit decision is one row and the reason that no split applies.
