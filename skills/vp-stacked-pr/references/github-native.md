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

### Merge without the extension

The synchronous merge endpoint does not support stacked PRs, so `gh pr merge`
can refuse a stack member. Use the
[asynchronous merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request-asynchronously),
which GitHub documents as required for stacked PRs:

1. Read the PR's stack position from its remote metadata, and merge from the
   lowest layer you intend to land; the request also merges every open PR
   below the selected one.
2. Send `PUT repos/<owner>/<repo>/pulls/<number>/merge-async` with `sha` set
   to the verified head, an explicit `merge_method`, and `merge_action` set to
   `direct_merge` or, when the base uses a merge queue, `merge_queue`.
   `commit_title` and `commit_message` apply only to direct merges.
3. Read the returned id and wait on
   `GET repos/<owner>/<repo>/pulls/<number>/merge-async/<uuid>` until the state
   is `merged`, `enqueued`, or `failed`. GitHub keeps the result for 24 hours.

### After a stacked merge

GitHub can rewrite the remaining stack branches onto the new base and retarget
the next PR. Before any local merge or push on those branches, fetch every
layer, compare each old and new tree, and adopt the remote branch instead of
merging the new base into the old one; pushing the old history is rejected or
undoes the rewrite. A PR whose base is a stack branch but which is not itself a
stack member is not rewritten. Update it against its rewritten base, and
confirm the result tree matches the intended change before pushing.
