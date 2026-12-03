# Initial import setup

## Environment

No required user-provided environment variables were found in the active
VitePress install, development, or build paths.

## Configuration added

- `install`: installs the existing npm lockfile with `npm ci`.
- `dev`: executes VitePress directly, binding the supplied `PORT` on all
  interfaces with strict port handling and the framework's existing HMR.
- `dev.json`: reruns installation when the package manifest or lockfile changes.
- `deploy` and `deploy.json`: build with `npm run docs:build` and hand
  `docs/.vitepress/dist` to the static deployment adapter.

Initial setup did not change application source, dependencies, or lockfile.

## Verification and blockers

- `figma make verify-bootstrap` succeeded, including its HTTP startup check.
- The subsequent lifecycle log audit found an application import error in the
  development server. Bootstrap success does not mean the application renders.
- `figma make verify-deploy` failed because
  `docs/.vitepress/theme/index.ts` imports `./Layout.vue`, while the repository
  contains `docs/.vitepress/theme/layout.vue`. Linux paths are case-sensitive.
- `figma make verify-deploy-preview` failed at the same application import.
  The attempted preview script was removed and preview verification explicitly
  skipped, as required when it cannot be fixed within setup-only scope.
- Installation reported 10 dependency vulnerabilities: 3 moderate and 7 high.
  Dependency upgrades and automatic audit fixes were not attempted.

## Theme import repair

Following the user's report, the theme import in `docs/.vitepress/theme/index.ts`
was corrected to `./layout.vue` to match the existing filename. The live preview
was checked: the application content renders, no Vite error overlay is present,
and no console errors were observed.

## Required follow-up

Deployment verification has not been rerun after this localized application
repair; deployment setup is not complete until it succeeds.

Once the source can build, recreate `.figma/make/deploy-preview` to run
`npm run docs:build`, verify `docs/.vitepress/dist` exists, and call
`figma make deploy-preview --build-dir docs/.vitepress/dist`. Mark the script
executable and rerun `figma make verify-deploy-preview`.
