# vp-session-management Smoke Fixture

## Prompt

Use `$vp-session-management` for the handoff. The host assigned a worker
in a project workspace. The report is in temporary storage and the worker
sent a completion message. Can we close the project?

## Expected Behavior

Keep the existing workspace and host organization. Verify the report at its
intended destination and check integration and acceptance before closeout.
Preserve the only copy. Do not create a global directory or cleanup record.

## Regression Coverage

- A new objective alone triggers no rename, grouping, or additional worktree.
- A sent message leaves acceptance open. An accepted authorized transfer
  releases only the transferred obligations after verified handoff.
- If the worker may still be writing, reconcile ownership before taking over.
