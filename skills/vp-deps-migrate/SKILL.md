---
name: vp-deps-migrate
description: >-
  Replace libraries, frameworks, build tools, or API families and migrate
  deprecated patterns. Use vp-deps-upgrade for same-dependency version
  changes.
---

# Dependency Migration

1. Identify package owners, supported runtimes, workspace and module boundaries,
   generated files, and tests. Map [usage patterns](references/migration-patterns.md)
   across callers, stored data, and public contracts.
2. Compare the exact source and target versions using official migration guides,
   release notes, and API contracts. Check examples against local configuration.
   Resolve gaps with a focused test or state what remains unknown.
3. Define the behavior, lifecycle, data compatibility, and operational guarantees
   to preserve. Plan verification and rollback before editing. Prefer existing
   adapters, codemods, validation libraries, and test helpers.
4. Migrate in reviewable slices. Use the repository's package manager and
   regenerate the lockfile. If the manager is missing, check authorization
   before installing it or switching tools. Never mix managers, hand-edit
   generated lock data, or bypass frozen checks. Respect workspace, peer,
   optional, and tooling dependencies. Remove obsolete imports, config,
   scripts, and generated output once consumers have moved.
5. Verify changed behavior, integrations, consumers, and repository checks.
   Update setup and behavior docs. Report remaining gaps and reversibility
   when they affect the decision. If confidence guides review, use high,
   medium, or low and explain which evidence or gaps matter most.
   Keep unrelated cleanup separate.

## Related skills

- [`vp-deps-upgrade`](https://github.com/VdustR/skills/tree/main/skills/vp-deps-upgrade)
  when the work changes versions within the same dependency.
- [`vp-autodev`](https://github.com/VdustR/skills/tree/main/skills/vp-autodev)
  when the migration must continue through PR delivery and review.
