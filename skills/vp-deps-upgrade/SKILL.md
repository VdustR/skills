---
name: vp-deps-upgrade
description: >-
  Assess compatibility and breaking changes for version bumps, outdated
  packages, security updates, and dependency-bot PRs. Use vp-deps-migrate for
  library or API replacements.
---

# Dependency Upgrade

1. Identify the owner, workspace, runtime, installed and target versions,
   and how the package enters the graph (direct, peer, transitive, optional,
   or generated). For [dependency-bot PRs](references/deps-bot-handling.md),
   inspect the current head and diff, including Vite+ toolchain alignment.
2. Check official release notes, migration guides, advisories, and compatibility
   tables across the full version range. Verify peer ranges, transitive changes,
   runtime support, generated output, and related packages against the repo.
   If sources conflict or omit a relevant case, name the uncertainty and
   test the disputed behavior on the target configuration. If blocked,
   report what remains unverified before recommending a rollout.
3. Separate the version bump from required source changes. Use the repository's
   manager, compatibility helpers, and lockfile policy. Regenerate lock data.
   Keep frozen checks enabled and use overrides only by convention or approval.
4. Inspect the lockfile diff for unrelated changes. Test affected behavior,
   build, type checks, and wider integration as risk warrants. Update docs
   for changes in setup, behavior, or support. Report unrelated warnings separately.
5. State the strongest evidence and remaining risk, including deployment and
   rollback impact. A bot score, patch label, or earlier green run cannot
   establish compatibility. When confidence changes the decision, use high,
   medium, or low and explain why.

## Related skills

- [`vp-deps-migrate`](https://github.com/VdustR/skills/tree/main/skills/vp-deps-migrate)
  when the work replaces the dependency or API family.
- [`vp-pr-comment-resolver`](https://github.com/VdustR/skills/tree/main/skills/vp-pr-comment-resolver)
  when a dependency-bot PR has actionable review feedback.
