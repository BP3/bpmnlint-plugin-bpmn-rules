# bpmnlint-plugin-bpmn-rules

BP3's bpmnlint plugin: extra lint rules for Camunda 8 BPMN models, published to GitHub Packages as `@BP3/bpmnlint-plugin-bpmn-rules`. User-facing docs are in `README.md` and the repo wiki.

## Commands

- `npm test`: runs every spec under `test/`, plus `test/check-coverage.spec.js`.
- `npm run lint` / `npm run lint:fix`: ESLint with Prettier enforced as an error. Prettier uses `printWidth: 200`, so don't wrap lines early.

No local Node install? Run the same checks in Docker with the `node:26` image. Keep the tag in step with `node-version` in `build-project.yml` (and the allowed command in `.claude/settings.json`) when CI moves to a new Node version:

```bash
docker run --rm -v "$PWD":/app -w /app node:26 sh -c "npm ci && npm test && npm run lint"
```

This writes `node_modules/` into the working copy. It's gitignored, and there are no native dependencies, so a Linux-built install is fine on macOS.

CI (`.github/workflows/build-project.yml`) runs lint, unit tests, `npm audit --omit=dev`, and a smoke test against a matrix of `bpmnlint` versions.

## Adding or changing a rule

- One rule per file in `rules/<rule-name>.js`. `rules/helper.js` is shared code, not a rule.
- Every rule needs a matching `test/<rule-name>.spec.js`. `check-coverage.spec.js` fails the build if one is missing.
- Specs call `verifyRule(__filename, { valid, invalid })` from `test/helper.js`, which works out the rule from the spec's file name. Build the BPMN with `generateFragment(xml, wrapInProcess)`.
- Register the rule in `index.js` with `addRule(name, { 'recommended-base': ..., 'strict-base': ... })`. Severity changes for a particular Camunda version go in the `camunda-8-x-*` rulesets below that. `recommended` and `strict` point at the newest Camunda version.
- Keep the BP3 licence header that every source file starts with.
- Rules shipped in this package are referenced as `@BP3/bpmnlint-plugin-bpmn-rules/<rule-name>`. The `@BP3` scope is case-sensitive. See the README for the "cannot resolve rule" pitfalls.

## Camunda version rulesets

`index.js` has a `camunda-8-x-recommended` and `camunda-8-x-strict` ruleset for each supported Camunda minor version. Each one builds on the version before it and changes only the severities that differ. `recommended` and `strict` point at the newest released version.

- This package ships only BP3's own rules. It never includes or depends on Camunda's compatibility rules (`bpmnlint-plugin-camunda-compat`), not even as a devDependency. The `camunda-lint` project is what combines the two.
- Add rulesets for a new Camunda minor when it's released. Camunda releases minors every April and October, and nothing in this repo tracks it automatically, so check the release notes and announcements on docs.camunda.io for changes that affect our rules.
- With no severity changes, the new version is a copy of the previous one, e.g. `ruleArrays['camunda-8-10-strict'] = [...ruleArrays['camunda-8-9-strict']]`. Add both `-recommended` and `-strict`, and move `recommended`/`strict` to point at them.
- Update the wiki at the same time. The Camunda-Versioning and Predefined-Rulesets pages name the latest version, and every rule page has a ruleset table that marks the latest version as `(default)`.

## Dependencies and Renovate

Most commits on `main` are Renovate PRs, so `main` moves often. Branch from a freshly pulled `main`, and check whether it has moved again before opening a PR.

`renovate.json` holds the config, and each `packageRules` entry has a `description` explaining why it exists. Some things that aren't obvious:

- `schedule` is a window in which Renovate may open or update PRs, not a start time. Runs happen every few hours, so a window of an hour or less can be missed altogether.
- Renovate cron works to the hour only, so the minutes field must be `*`. Times use the `timezone` setting (`Europe/London`).
- Existing Renovate PRs can still be rebased outside the window (`updateNotScheduled` defaults to true).

## When bpmnlint is upgraded

`bpmnlint` is the core dependency this plugin extends. The supported majors are declared in `peerDependencies` in `package.json` (currently `^11.0.0 || ^12.0.0`).

The `bpmnlint-version` matrix in `.github/workflows/build-project.yml` smoke-tests both ends of each supported major: its first release (`X.0.0`) and its latest release. Intermediate versions aren't tested, because the plugin only uses bpmnlint's plugin API and `bpmnlint-utils`, which stay stable within a major.

- Renovate opens `bpmnlint` updates as their own PRs (never grouped) with the `needs-compatibility-check` label. In that same PR, replace the latest entry for that major in the matrix with the new version. Don't append it.
- A new bpmnlint major needs a decision before it's merged:
  - Add both ends of the new major to the matrix (its `X.0.0` and its latest version), and add it to `peerDependencies`.
  - Decide whether to keep the oldest supported major. Dropping one means removing it from both the matrix and `peerDependencies`, which is a breaking change for users and needs calling out in the release notes.
- bpmnlint 10.x was checked in November 2026 and passes the smoke test, but it was deliberately left unsupported. It last had a release in September 2024, and the plugin already needs Node 22.15+.

## Pull requests

- PRs go to `BP3/bpmnlint-plugin-bpmn-rules` against `main` and are opened with the `gh` CLI. Make sure `gh` is installed and `gh auth login` has been run before asking Claude to open one.
- PRs need an approving review before they can merge.
