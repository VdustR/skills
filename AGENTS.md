# VdustR Skills - Maintainer Instructions

## Scope

This repository is the canonical source for reusable Agent Skills.

Do not add plugin marketplace files, plugin manifests, or agent-specific adapters here unless the user explicitly decides to keep them in this repository.

## Structure

```
skills/
└── vp-<skill-name>/
    ├── SKILL.md
    ├── agents/
    ├── references/
    └── scripts/
```

`agents/`, `references/`, and `scripts/` are optional in the skill format, but this repository keeps `agents/openai.yaml` for each public skill. Keep each skill self-contained and avoid symlinks to external repositories.

## Skill Rules

- **Light instruction, heavy LLM.** For new and revised skills, state the
  intended outcome, boundaries, and what matters to the decision. Leave the
  method to the model where judgment works. Keep exact steps for constraints
  such as tool contracts, safety, or ordering that affects correctness.
  Use representative scenarios to test decisions instead of prescribing every case.

- Use kebab-case skill directory names with the `vp-` prefix.
- `SKILL.md` frontmatter must include `name` and `description`.
- The `name` field must match the skill directory name.
- Keep `SKILL.md` concise; move detailed material into directly linked `references/` files.
- Keep `agents/openai.yaml` in sync with `SKILL.md`; `default_prompt` must mention the skill as `$vp-<skill-name>`.
- Put deterministic helper code in the skill's own `scripts/` directory.
- Do not hardcode machine-specific absolute paths.
- Do not include secrets or credential material.
- Keep public skill docs in American English.
- Keep skills free of organization-specific values such as company, bot, or
  channel names, channel ids, and policy thresholds. Organization policy belongs
  in an overlay skill or repository rule that attaches by name, as
  `vp-autodev`'s Policy overlays section defines.
- Refer to another workflow's phases, gates, and attach points by name, never
  by step number; numbers break when steps are added or reordered.
- In domain skills, call desktop control "computer use" and treat it as the
  last-resort fallback. Keep only what the target app needs, such as which
  control to use and what to confirm. Do not name computer-use tools, their
  commands, or per-tool status; tool selection belongs to interaction routing,
  and per-tool test evidence belongs in session notes.

## Related Skills Convention

Add `## Related skills` as the final section of `SKILL.md` when another skill
directly hands work to this skill, receives its output, or owns a distinct part
of the same workflow. Omit the section when no relationship changes routing.

- List one to five skills. Do not build an exhaustive catalog of adjacent
  capabilities.
- Link the skill name to its canonical GitHub directory. Use
  `https://github.com/VdustR/skills/tree/main/skills/<skill-name>` for skills in
  this repository and the canonical repository URL for external skills.
- Follow each link with one short phrase that states the handoff condition or
  owned outcome. Do not copy the other skill's procedure.
- Keep boundaries and required routing in the frontmatter description or main
  workflow. The related-skills list helps composition; it does not create a
  dependency or grant permission.
- Add reciprocal links only when both directions help the agent choose the next
  skill. An inbound link does not require a reciprocal entry.
- Prioritize the most useful outbound handoffs. Routing boundaries remain
  discoverable from frontmatter.

Use this shape:

```markdown
## Related skills

- [`vp-example`](https://github.com/VdustR/skills/tree/main/skills/vp-example)
  when the example workflow owns the next step.
```

## Installation Guidance

Use the pinned `skills@1.5.3` CLI. If Bun is unavailable, replace `bun x --bun` with `npx -y` and keep the package version and arguments.

```bash
bun x --bun skills@1.5.3 add VdustR/skills --list
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent '*' -y
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent codex
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent claude-code
bun x --bun skills@1.5.3 add VdustR/skills --skill '*' -g --agent antigravity
```

Do not recommend plugin marketplace installation from this repository by default.

## Verification

Before treating a change as done:

- Validate every `SKILL.md` has parseable frontmatter with `name` and `description`.
- Validate each skill has synced `agents/openai.yaml`.
- Run `npm run validate` from the repository root after `npm ci`.
- Use `npm run validate:offline` for offline repository-owned checks.
- Use `npm run validate:smoke-fixtures` to verify high-risk workflow fixtures exist and cover regression points.
- For changed instructions, exercise representative decision scenarios and report whether verification was a manual walkthrough, an executable test, or an independent agent trial. Static fixture checks do not prove agent behavior.
- Use `npm run validate:parser` for locked `skills@1.5.3` parser compatibility.
- Use `npm run validate:latest` only as a non-blocking latest-CLI compatibility check.
- Search for stale plugin or platform-specific wording when extracting skills from another source.
