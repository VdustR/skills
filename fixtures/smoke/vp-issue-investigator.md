# Short issue openings

## Prompt

Use `$vp-issue-investigator` to draft two short issues from confirmed findings.
On staging, a valid CSV lost row 2 in both imports. The backend team needs
to confirm the parser contract. Production was not checked. Separately,
local help shows "Improt" instead of "Import". No owner is assigned.

## Expected Behavior

Put the loss, staging scope, evidence limits, and backend contract check
in the first opening. Keep the typo report concise without assigning an
owner or inventing a decision. Draft both without posting.

## Regression Coverage

A known next action belongs up front even in a short issue. Avoid a
duplicate summary when the opening already covers the finding.
