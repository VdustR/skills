# VdustR Skills

Reusable Agent Skills by [VdustR](https://github.com/VdustR).

## Installation

If Bun is unavailable, replace `bun x --bun` with `npx -y` and keep the package version and arguments.

Preview available skills:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --list
```

Install all skills globally for all supported agents:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent '*' -y
```

Install all skills globally for Codex:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent codex
```

Install all skills globally for Claude Code:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent claude-code
```

Install all skills globally for Antigravity:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent antigravity
```

Install selected skills:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill vp-cspell --skill vp-git -g --agent codex
bun x --bun skills@1.5.3 add VdustR/skills --skill vp-cspell --skill vp-git -g --agent claude-code
```

Install to the current project instead of globally by omitting `-g`.

When upgrading from a release that provided the superseded Git skills, remove
them explicitly before installing `vp-git`:

```bash
bun x --bun skills@1.5.3 remove vp-git-cleanup vp-gitignore-builder vp-stacked-pr-rebase -g -y
```

When upgrading from `vp-chrome-profiles`, remove it explicitly before installing
`vp-agent-browser-session`:

```bash
bun x --bun skills@1.5.3 remove vp-chrome-profiles -g -y
```

Stacked-change guidance moved out of `vp-git` into `vp-stacked-pr`. Install both
if you work with stacks.

Summary selection formerly provided by `vp-tldr` is now an on-demand reference
in `vp-clear-writing`. Replace `$vp-tldr` calls and instruction-file references
with `$vp-clear-writing`, then remove the superseded installation explicitly:

```bash
bun x --bun skills@1.5.3 add VdustR/skills --skill vp-clear-writing -g --agent '*' -y
bun x --bun skills@1.5.3 remove vp-tldr -g -y
```

Installing `vp-clear-writing` does not make it an always-on writing policy;
reference it from your agent instructions when that is the desired behavior.

## Skills

### vp-agent-browser-session

Manage persistent agent-browser sessions with dedicated Chrome profiles.

### vp-autodev

Take an owned-repository issue or development task through validation,
implementation, authorized Git and PR delivery, and low-risk verified merge and
release follow-up when repository policy permits.

### vp-checklist-runner

Parse and verify GitHub PR/issue checklists, auto-checking items that pass verification.

### vp-clear-writing

Write clear, concrete prose across languages and formats while preserving meaning,
necessary context, evidence, and customary domain terminology. Select and rewrite
concise summaries with on-demand summary guidance.

### vp-cspell

Handle cspell unknown word warnings with a prioritized decision tree and config bootstrapping.

### vp-css-best-practices

Write and review CSS with explicit nesting, correct interactive states,
measured accessibility, and verified defensive layout.

### vp-deps-migrate

Replace one library with another or migrate deprecated API patterns.

### vp-deps-upgrade

Upgrade dependencies with breaking change detection and migration planning.

### vp-design-reasoning

Clarify concepts, workflows, architecture, and user interactions through bounded
models, scenario walkthroughs, trade-off analysis, and appropriate verification.
Pair with Impeccable for frontend visual direction and craft.

### vp-foreign-agent-skill-loader

Index repository-local skills written for other agent systems without converting them.

### vp-git

Handle commits, repository setup, gitignore files, cleanup, and PR lifecycle decisions.

### vp-github

GitHub platform behavior: issue artifacts and destination decisions, media and file attachments, Markdown rendering, and credential boundaries.

### vp-guided-focus

Use structured questions to align on requirements before planning or complex tasks.

### vp-issue-investigator

Validate a suspected software problem, find related work, and prepare or file an
evidence-backed issue.

### vp-long-running-processes

Find reusable dev servers and watchers by project path, and stop or restart processes safely.

### vp-macos-clean-uninstall

Cleanly uninstall macOS applications with research-backed residual file cleanup.

### vp-minimal-repro

Reduce an observed failure to a reproduction that fails on demand, and rebuild it standalone when it has to be shared.

### vp-pixel-art

Create, reconstruct, adapt, edit, and review native-grid pixel artwork with
explicit palette, alpha, readability, and platform evidence.

### vp-pr-briefing

Research a pull request and present a structured, progressive-disclosure briefing.

### vp-pr-comment-resolver

Handle GitHub PR review comments with verification, focused fixes, and thread replies.

### vp-pr-review-followup

Follow up on GitHub PR review conversations from the reviewer side.

### vp-product-demo-film

Create a story-driven product film, from a rough story cut through coordinated actions, reactions, and verified local delivery.

### vp-recording

Capture a still screenshot or a demo video: a screenshot of a running interface, a scripted browser walkthrough, a frame-accurate render of generated motion, or a macOS window capture.

### vp-retro

Review recent agent work to discover workflow, instruction, and skill improvements.

### vp-review-refiner

Turn firsthand notes into natural, copy-ready consumer reviews while preserving the writer's voice and practical details.

### vp-session-management

Classify independent tasks and subtasks, coordinate delivery and responsibility transfers, and manage authorized session names and groups. Harness failures do not block the underlying task.

Replaces `vp-session-organization`. When adopting the rename, update personal
instruction links and any hook or integration paths, then refresh the installed
skill through the normal installation workflow. Repository edits alone do not
update installed copies.

### vp-session-wrapup

Summarize a session before archiving it and clear leftover files, processes, and state.

### vp-skills

Manage agent skills using the pinned `skills` CLI with Bun or Node.js.

### vp-slack

Post, draft, format, and verify Slack messages as the user, including mentions, threads, link previews, and attached images.

### vp-stack-selection

Select compatible stacks for new projects, full-system refactors, rewrites, and ports. Default new JS-ecosystem code to TypeScript and lightweight Node scripts to native execution, with tsx for extra capabilities, required strictest/ts-reset checks, and TypeScript/Rust preferences across comparable ecosystems.

### vp-stacked-pr

Build, submit, merge, and repair stacks of dependent pull requests, merge requests, or branches. Native automation on GitHub, manual Git rebase on any other host.

### vp-stretch-goals

Challenge a limiting assumption and identify the evidence needed to pursue a substantially better outcome.

### vp-svg-art

Create, reconstruct, adapt, edit, and review genuine editable SVG logos,
illustrations, website art, and slide graphics from a brief or reference.

### vp-test-design

Decide whether a change needs a test, write it first, and judge it by the behavior it protects.

### vp-tunnel

Decide whether a local service needs a public tunnel, gate the exposure, and choose between cloudflared, ngrok, and Tunnelmole.

### vp-typescript-best-practices

Implement and review TypeScript, verify runtime and API contracts, diagnose costly types, or configure isolated projects, builds, strictest, caches, and complete coverage.

## Development

Skills live under `skills/vp-<skill-name>/` and each skill must include `SKILL.md` with valid `name` and `description` frontmatter.

Use the pinned `skills@1.5.3` CLI for installation and management. Agent-specific plugin adapters, if needed, should live outside this repository or be generated from these canonical skill sources.

Install locked development tooling:

```bash
npm ci
```

Validate the repository before publishing changes:

```bash
npm run validate
```

Validation layers:

- `npm run validate:offline` checks repository-owned rules without external package execution.
- `npm run validate:smoke-fixtures` checks high-risk workflow smoke fixtures.
- `npm run validate:parser` checks compatibility with the locked `skills@1.5.3` parser.
- `npm run validate:latest` checks compatibility with the latest `skills` CLI for monitoring only.

Smoke fixtures live under `fixtures/smoke/` and describe scenarios for behavior
that is hard to prove with static validation, such as auto-development terminal
states, PR comment resolution policy, branch and stash deletion evidence, stacked branch
history-rewrite safety, screen-capture scoping on a shared machine, GitHub
attachment visibility, and session cleanup authorization limits.
The smoke command checks fixture content and executes the managed-profile
helper tests; it does not run an agent through the Markdown scenarios. Exercise
changed instruction behavior separately and report the method and limitations.

## License

[MIT](LICENSE)
