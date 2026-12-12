# GitHub Stacked Pull Requests

Check [gh-stack](https://github.com/github/gh-stack) and installed
`gh stack <command> --help` before using preview features.

## Prerequisites

Verify before starting:

- `gh` CLI is installed and the `github/gh-stack` extension is added
  (`gh extension install github/gh-stack`).
- All stack branches live in the same repository; cross-fork stacks are not
  supported.
- Each layer keeps a linear history with the layer below, which merging requires.

## Build And Submit

1. Confirm the base and layer order. Use `gh stack init` to start a stack and
   `gh stack add` for subsequent layers. Inspect staged changes before committing.
   `-A` includes untracked files.
2. Before `gh stack submit`, verify authorization to push every branch and
   update existing PR bases. The interactive editor defaults new PRs to ready.
   Select draft explicitly. With `--auto` or noninteractive submission, new PRs
   default to draft and titles are generated. Use `--open` only when authorized
   to mark **both existing and new** PRs ready.
3. Read back every PR's base, head, draft state, and stack membership.

## Merge and restack

Use the stack merge API through `gh stack merge` for registered members.
Verify the intended repository, stack, PRs, and head commits immediately
before merging. A bare number resolves to a stack number first, then a PR
number. Stop if it could select a different target. Without an argument,
noninteractive execution or `--yes` merges the entire current stack.

Confirm authorization for every layer through the selected PR. Specify the
merge method explicitly. GitHub merges those layers atomically or queues
them when required. Verify completion and check the remaining PRs' bases
and heads after server-side rebasing, including squash merges. For conflicts,
inspect `gh stack rebase --help` before resolving, continuing, or aborting.
