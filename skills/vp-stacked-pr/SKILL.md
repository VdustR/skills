---
name: vp-stacked-pr
description: >-
  Build, submit, merge, or repair dependent PRs, merge requests, and branches,
  including repair after parent merges. Check GitHub or GitLab stack support.
  Use vp-git for ordinary single-branch work.
---

# Stacked Pull Requests

Use a stack for existing dependencies or when separately delivered changes
must land in order. Keep one independently verifiable behavior in one PR
unless a delivery constraint requires separation. Avoid creating layers
just to shorten diffs. Verify each layer on its base and the combined
behavior end to end. Preserve all required reviews and approvals.

Identify the host from `git remote -v`. Check each layer's head and base
repositories, branches, tips, dependencies, and remote registration. A fork
flag alone cannot establish whether two branches belong to different repos.
Resolve access or lookup errors before choosing a workflow.

- **GitHub** — For new same-repository stacks or registered stacks, use
  [GitHub stacks](references/github-native.md). Check the installed extension,
  local `gh stack view --json`, and remote PR metadata. Local membership alone
  cannot prove registration. Ask before installing the extension.
- **GitLab** — Check [glab stack](https://docs.gitlab.com/cli/stack/), installed
  help, and project support for the requested operation. Verify which branches
  and MRs a sync would change. Check merge and repair capabilities separately.
- **Manual Git** — Use [manual rebase](references/manual-rebase.md) for
  unsupported operations, cross-fork GitHub stacks, or ad hoc dependent
  branches. Check other hosts for native support first. Never rewrite a
  registered stack by hand while its host manages the same changes.

## Safety rules for the manual path

These hold regardless of host:

- Classify every commit as parent-owned, child-owned, or uncertain before
  rewriting, and show the classification.
- Leave uncertain ownership to the user; do not guess from branch names or commit
  messages.
- Create a backup ref outside `refs/heads` before any rewrite, and never delete
  it automatically. A branch is unsafe with `git rebase --update-refs` because
  Git can move it with the stack branches. Create a new ref without overwriting
  an existing recovery point.
- Require explicit confirmation before `--force-with-lease`, and never use an
  unguarded force push.
- Verify the resulting history, diff, and PR/MR metadata after the rewrite.

## Related skills

- [`vp-git`](https://github.com/VdustR/skills/tree/main/skills/vp-git) for
  single-branch commits, cleanup, and ordinary pull-request lifecycle work.
- [`vp-pr-comment-resolver`](https://github.com/VdustR/skills/tree/main/skills/vp-pr-comment-resolver)
  when a PR in the stack has actionable author-side feedback.
