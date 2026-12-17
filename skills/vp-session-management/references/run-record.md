# Hand off a closed run

The producer publishes `.vp-run.json` as the last write in each eligible
`<kind>/<run-id>/` directory. Stop all writers and confirm the entire directory
can be reclaimed together once any minimum retention period passes. Write the
complete record to a temporary sibling file and atomically rename it into
place. Use a fresh run for later work.

For example, a closed `recovery/restore-42/` with an independent copy could use
this record.

```json
{
  "version": 1,
  "run_id": "restore-42",
  "kind": "recovery",
  "owner": "export-tool",
  "closed_at": "2026-01-01T00:00:00Z",
  "delivered": true,
  "active": false,
  "preserve": false,
  "dependencies": [],
  "disposition": "replicated",
  "evidence": "/archive/exports/restore-42"
}
```

Require all fields with unique keys. Match `run_id` and `kind` to the directory.
Identify the source session or tool in `owner` and record actual closure in UTC
using ISO 8601 with a trailing `Z`. Use the flags shown only after verifying
delivery, inactivity, absence of holds, and no remaining dependencies.

For `tmp` and `artifacts`, use `rebuildable` with a usable reconstruction
method and retained inputs or `replicated` with an independent copy location.
For `recovery`, only `replicated` qualifies. Never create a backup just to
qualify. Leave mixed or uncertain runs unmarked for inventory only.

The record is a claim for independent verification. It grants no cleanup
authority. The cleanup owner applies vp-session-wrapup before reclamation.
