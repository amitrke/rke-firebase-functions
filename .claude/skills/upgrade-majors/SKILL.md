---
name: upgrade-majors
description: rke-firebase-functions rules for major-version upgrades (Node runtime as the main major, coupled packages, packages pinned on purpose, lint/build/Jest validation, deploy constraints, smoke checks). Used by the shared major-version-upgrade skill; use directly when asked which majors are available or to upgrade one in rke-firebase-functions.
---

# Major upgrades: rke-firebase-functions rules

Follow the shared `major-version-upgrade` user skill for the procedure; this
file only adds what is specific to this repo. Where they differ, this file wins.

## Repo facts

- All code and the lockfile are in `functions/` (**Yarn 1**, `yarn.lock`). Run
  every command there. Inventory with `yarn outdated` (red rows = majors).
- Runtime: Node **24** (since PR #163). Firebase picks the Cloud Functions
  runtime from `functions/package.json` `engines.node`; CI uses
  `node-version: '24'`.
- Branches: integration `develop`, production `main`. Upgrade PRs go to
  `develop` only. Merging into `develop` doesn't deploy (it runs
  `validate.yml`); a push to `main` **deploys every function to production**
  (`deploy.yml`), so the user releases upgrades on their own schedule.
- Commit/PR style: the `commit-push-pr` project skill (gitmoji, e.g.
  `⬆️ Upgrade Node runtime to 24`).
- Functions (all `us-east1`): scheduled `updateWeather`, `updateNews`,
  `updateHolidays`, `fileMaintenance`; Storage triggers `onFileCreateV2`,
  `onFileDeleteV2`.

## The Node runtime is a major (coupled group)

Node is the major this repo most often needs: newer Firebase packages raise
their `engines.node` (seen 2026-11-18: `@firebase/database` 1.1.6 and
`@firebase/database-compat` 2.1.8 need Node >=24.12, so the weekend run held
them back). Upgrade the runtime as one PR, all of these together:

- `functions/package.json` `engines.node` (e.g. `"24"`)
- `node-version` in **every** job of `.github/workflows/validate.yml` and
  `deploy.yml` (three today: one in validate.yml, two in deploy.yml)
- `@types/node` to the same major as the runtime (`^24` today). Never bump it
  ahead of the runtime: newer types allow APIs the runtime lacks
- `tsconfig.json` `target`/`lib` only if the new Node supports a newer one and
  the build needs it

Before starting, confirm the new Node major is a supported Cloud Functions
runtime (Firebase "Manage functions" / supported runtimes docs) and that
`firebase-functions` and `firebase-admin` `engines.node` accept it
(`npm view <pkg>@latest engines`). Then release the held-back packages from the
weekend run in the same PR only if the shared skill's validation passes.

## Other coupled groups

| Group | Packages |
|---|---|
| firebase | `firebase-functions`, `firebase-admin` (check `firebase-functions` `peerDependencies["firebase-admin"]`), `firebase-functions-test`, `firebase-tools` |
| jest | `jest`, `@types/jest`, `@swc/jest`, `@swc/core` |
| typescript | `typescript` (also check `@swc/core` and `oxlint` handle the new syntax) |
| fetch | `node-fetch`, `@types/node-fetch` (node-fetch 3 is ESM-only; Node 22+ has global `fetch`, so a node-fetch major is a chance to drop it, but that is a refactor: ask first) |

## Do not upgrade (pinned on purpose)

| Package | Pin | Why |
|---|---|---|
| `minimatch` | `resolutions` `^5.1.8` | Security fix ("Vulnerabilities fixes.", commit 23cd805) forced across `firebase-tools`, `glob` and Jest. `yarn outdated` shows 11 as latest; ignore it. Change only if those dependents' declared ranges move past 5. |
| `path-to-regexp`, `picomatch`, `lodash` | `resolutions` `>=` | Security floors from the same commit, not upgrade targets. |
| `node-fetch` | exact `3.3.2` | Exact pin; move it only as the fetch group above. |
| `@types/node` | `^24` | Follows the Node runtime major. `yarn outdated` shows a newer major; move it only with the runtime. |

## Validation (in the worktree, in `functions/`, in this order)

1. `yarn install --frozen-lockfile` with **CI's Node** (24 today; the new major
   when upgrading the runtime). If local Node differs, scan installed packages'
   `engines.node` against CI's exact version, as the weekend skill's step 2b
   describes.
2. `yarn lint` (oxlint + prettier --check)
3. `yarn build` (tsc)
4. `yarn test` (Jest, `tests/*.test.ts`). All must pass; don't skip or
   `.skip` tests to get green.
5. `yarn audit --level moderate` before vs after.
6. The `firebase deploy --dry-run` runs in the PR's `validate.yml` (it needs
   GCP secrets, so don't run it locally). Check that step passed on the PR
   before reporting the upgrade as done.

## Smoke checks (put in the PR body; done by the user after release to `main`)

- [ ] `deploy.yml` succeeded and the Firebase console shows the new runtime on
      all six functions
- [ ] Next run of `updateWeather`, `updateNews`, `updateHolidays` and
      `fileMaintenance` logs success (`firebase functions:log`), and Firestore
      has fresh weather/news/holiday documents
- [ ] Uploading and deleting a file in Storage triggers `onFileCreateV2` /
      `onFileDeleteV2` without errors
- [ ] roorkee.org (rke-nextjs) still shows weather and news

## Known state (update when it changes)

- 2026-12-07: Node 24 runtime merged into `develop` (PR #163), which also
  released `@firebase/database` 1.1.6 / `@firebase/database-compat` 2.1.8.
  Every direct dependency is on its latest major. `yarn outdated` majors are
  only `@types/node` (24 → 26, follows the runtime), the pinned `minimatch`
  (5 → 11) and the `path-to-regexp` floor (8 → 9). No major is ready; the next
  one is likely Node 26 once Cloud Functions supports it.
