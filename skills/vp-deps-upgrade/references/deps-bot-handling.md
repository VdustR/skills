# Dependency Bot Pull Requests

Record the evaluation time and head commit, then independently inspect the full
diff, manifests, lockfile, generated files, release guidance, and checks.

Bot summaries, compatibility scores, and prior green runs may be incomplete or
stale. Confirm the update scope, related packages, source migrations, security
claims, and current required checks.

Keep bot-authored PRs in draft or blocked when material compatibility risk,
unhandled feedback, or missing verification remains. Follow the normal PR
lifecycle and authorization rules for replies, readiness, and merge.

## Vite+ toolchain updates

1. In an existing Vite+ project, identify the exact `vite-plus` release the PR
   should deliver. Look up its bundled versions with
   `npm view vite-plus@<target> dependencies.vite dependencies.vitest`.
   Compare the published Vite alias and Vitest version with the workspace
   manifests, catalogs, overrides or resolutions, and lockfile. Check the
   resolved peers of plugins and packages that import Vitest directly. If the
   PR already resolves the intended toolchain, proceed to verification. If a
   Vitest-only PR proposes a release newer than the intended CLI bundles,
   defer that bump until a compatible Vite+ release is in scope.
2. If versions disagree, check the target release's migration guidance. Try its
   migrator in a disposable copy of the PR head using the project's package
   manager. For pnpm, replace `<target>` in
   `pnpm dlx --package=vite-plus@<target> vp migrate --no-interactive`.
   Pinning the CLI selects the release. Omit `--full` for a version update.
3. Inspect the whole diff before applying it. Even in upgrade mode, migration
   can rewrite test imports, CI actions, catalogs, or peer rules. If those
   edits exceed the PR's scope, start from the original PR head, update the
   existing version declarations to match the published bundle, and regenerate
   the lockfile with the project package manager. Preserve repository policy
   and investigate any changes the target release actually requires.
4. Verify a frozen install, the project-local toolchain and resolved peers,
   then run the repository's type checks, tests, and build as applicable.

See the [Vite+ project upgrade guide](https://viteplus.dev/guide/upgrade-project#dependency-bots)
for dependency-bot handling and package-manager-specific pin locations.
