---
name: vp-typescript-best-practices
description: >-
  Write, review, refactor, or fix TypeScript (.ts, .tsx, .mts, .cts), type
  APIs, data contracts, runtime validation, guards, and type tests. Diagnose
  slow checks, coverage, Oxlint setup, tsconfig, build targets, ambient globals, library
  integrations, browser/Node isolation, project references, strictest,
  erasableSyntaxOnly, ts-reset, incremental caches, and native compiler
  compatibility across packages or monorepos. Excludes general workspace
  setup.
---

# TypeScript Best Practices

Check repository conventions, runtime targets, and installed versions.

Enforce mechanical rules through lint. When setup is in scope, use the
strictest type-aware Oxlint settings compatible with the project. Skip only
checks the type checker already covers in full. If the repository has no
array style convention, prefer `Array<T>` and `ReadonlyArray<T>` for visible
array types and enforce that preference through lint when authorized.
For code-only tasks, report coverage gaps without changing tooling.

## Code workflow

1. Identify the receiving API, runtime trust boundary, and intended valid states.
   Derive contracts from their owner; establish inference sources and any
   mutation/sharing guarantees before choosing type machinery.
2. Prefer inference locally; annotate meaningful contracts. Choose annotation,
   contextual typing, or `satisfies` before assertions. Anchor fresh literals
   where they are created, including fixtures and conditional spread branches.
3. Validate untrusted runtime values; assertions and `satisfies` do not validate
   data. Check guard semantics on both branches and derive schema input/output
   types from the chosen parsing contract.
4. Model valid states with discriminated unions and exhaustive handling. Use
   generics only for real relationships; preserve useful literal precision.
5. Run repository lint and type checks separately. Default to `bun check` for
   type checking. Verify coverage and test valid and invalid inputs at both
   compile time and runtime.

Localize exceptions, explain why safer alternatives fail, and verify the invariant.

## Read only what the task needs

- [Project setup](references/setup.md): start here for tsconfig, builds, globals,
  and coverage in single packages or monorepos. Check strictest and app-only ts-reset.
- [Project configuration](references/project-configuration.md): environment and
  integration boundaries, build variants, monorepo package projects, and caches.
- [Project verification](references/project-verification.md): full file/environment
  coverage, conflicting globals, build outputs, and cache correctness.
- [Consumer contracts](references/consumer-contracts.md): `satisfies`, fresh
  literals, conditional spreads, mapped fixtures, callbacks, props, and assertions.
- [Runtime validation](references/runtime-schemas.md): guards, assertion functions,
  parsing behavior, and schema input/output types.
- [Public API contracts](references/public-api.md): inference sources, literal
  results, mutation, and shared data.
- [Type performance](references/type-performance.md): diagnose compiler cost and
  compare designs without weakening consumer contracts.
- [Type patterns](references/type-patterns.md): relationships and valid states.
- [Exhaustive unions](references/union-exhaustive.md): closed variants and guards.
- [Type testing](references/type-testing.md): assignability and negative tests.
- [Branded types](references/branded-types.md): validated semantic distinctions.
- [Template literals](references/template-literals.md): finite string contracts.
