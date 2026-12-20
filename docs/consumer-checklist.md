# Consumer wiring checklist

What a **consumer repository** adds or changes when it wires [hskksk/gh-actions](https://github.com/hskksk/gh-actions). Pin **`@v1`** (`uses: hskksk/gh-actions/...@v1`). Copy-paste YAML lives in [`examples/`](../examples/). Behavior of each artifact stays in the [README catalog](../README.md#integrating-into-another-repository).

A repo takes only the rows that match it. Docs-only repositories stop after `lint-pr`. npm packages add a release workflow. OpenCode is a separate opt-in (GitHub App + API keys).

## What recent adoptions changed

| Repo | Pull requests | Added or changed | Left alone |
| --- | --- | --- | --- |
| [enginebay](https://github.com/hskksk/enginebay) | [#21](https://github.com/hskksk/enginebay/pull/21), [#22](https://github.com/hskksk/enginebay/pull/22), [#26](https://github.com/hskksk/enginebay/pull/26), [#28](https://github.com/hskksk/enginebay/pull/28) | Local CI test job on `actions/setup-mise`; `opencode.yml` and `publish.yml` call reusable workflows; `lint-pr.yml`; `.mise.toml` (node 22.14.0, pnpm 11.25.0, npm 11.15.0). [#28](https://github.com/hskksk/enginebay/pull/28) bumped `packageManager` to `pnpm@12.22.0`. | `.releaserc.json` stayed in the repo ([#25](https://github.com/hskksk/enginebay/pull/25) aligned it with this repo's catch-all release rule). |
| [comitia](https://github.com/hskksk/comitia) | [#157](https://github.com/hskksk/comitia/pull/157), [#160](https://github.com/hskksk/comitia/pull/160) | Committed `.mise.toml` (node 22, pnpm 10.33.3, railway 3.10.0 — the same pins the old `pnpm/action-setup` steps used) and switched CI, release, and Railway jobs to `setup-mise`. Added `lint-pr.yml`. `.gitignore` tracks `.mise.toml` and ignores `.mise.local.toml`. | Release stayed a **local** semantic-release job (`workflow_run` after CI). It does not call `npm-release-staged`. No OpenCode workflow. |
| [hskksk-infrastructure](https://github.com/hskksk/hskksk-infrastructure) | [#3](https://github.com/hskksk/hskksk-infrastructure/pull/3), [#23](https://github.com/hskksk/hskksk-infrastructure/pull/23) | `lint-pr.yml` + root `commitlint.config.mjs`. [#23](https://github.com/hskksk/hskksk-infrastructure/pull/23) also ignores Dependabot `chore(deps): bump` subjects (bodies exceed commitlint's length rule). The wrapper pins an immutable tag (`@v1.11.0` on `main`; Dependabot bumps it, [#19](https://github.com/hskksk/hskksk-infrastructure/pull/19), [#24](https://github.com/hskksk/hskksk-infrastructure/pull/24)). | No Node, pnpm, test job, OpenCode, or npm release. |
| [social-studies-quest](https://github.com/hskksk/social-studies-quest) | [#52](https://github.com/hskksk/social-studies-quest/pull/52) | `lint-pr.yml` at `@v1`, `commitlint.config.mjs`, and a Conventional Commits section in `AGENTS.md`. | Existing `.github/workflows/regression.yml` (Node test runner). No `package.json`, so no pnpm pin, npm release, or OpenCode workflow. |
| [cloud-opencode](https://github.com/hskksk/cloud-opencode) | [#2](https://github.com/hskksk/cloud-opencode/pull/2) | Same `lint-pr` pair, plus a new `AGENTS.md` with the Conventional Commits section. | Design docs and `docs/openapi.yaml` only. No test script, no package manager, no npm release, no OpenCode workflow. |

Older adoption PRs called `hskksk/gh-actions/setup-mise@v1` before composite actions moved under `actions/`. Current path: `hskksk/gh-actions/actions/setup-mise@v1` (enginebay [#24](https://github.com/hskksk/enginebay/pull/24), comitia [#158](https://github.com/hskksk/comitia/pull/158)).

## Every adoption

- [ ] Enable Actions. Org policy must allow this repository's actions.
- [ ] Pin `@v1` unless this repo should be bumped by Dependabot as an immutable `v1.x.y` tag (hskksk-infrastructure).
- [ ] Put `permissions` on the **caller job** that `uses:` the reusable workflow. A workflow-level `permissions` block caps the job token and does not grant `id-token`.
- [ ] Pass `secrets: inherit` only for workflows that read secrets (`opencode`). `lint-pr` needs none; `GITHUB_TOKEN` is automatic.
- [ ] Record new secrets and variables in the **consumer** README.
- [ ] Document Conventional Commits in the consumer `AGENTS.md` or contributing guide. See [below](#conventional-commits-in-the-consumer-repo).

## `lint-pr`

Copy [`examples/lint-pr-consumer.yml`](../examples/lint-pr-consumer.yml) to `.github/workflows/lint-pr.yml` and [`examples/commitlint.config.mjs`](../examples/commitlint.config.mjs) to the repo root. The reusable workflow reads the **consumer** config.

```yaml
jobs:
  lint-pr:
    permissions:
      contents: read
      pull-requests: read
    uses: hskksk/gh-actions/.github/workflows/lint-pr.yml@v1
```

| Item | Value |
| --- | --- |
| Permissions | `contents: read`, `pull-requests: read` |
| Secrets | none |
| Checks | `semantic-pull-request` (PR title), `commitlint` (every commit) |

The copied config ignores GitHub's `Merge pull request #… from …` subjects. Add further `ignores` in the consumer file when a bot is noisy — hskksk-infrastructure ignores `chore(deps): bump` and `chore(deps-dev): bump`. This repo's own config also forces a lower-case subject; the example file does not. Copy the example, then add repo rules on top.

**Human:** mark both jobs required if merges are gated on them.

Seen in enginebay [#26](https://github.com/hskksk/enginebay/pull/26), comitia [#160](https://github.com/hskksk/comitia/pull/160), hskksk-infrastructure [#3](https://github.com/hskksk/hskksk-infrastructure/pull/3), social-studies-quest [#52](https://github.com/hskksk/social-studies-quest/pull/52), cloud-opencode [#2](https://github.com/hskksk/cloud-opencode/pull/2).

## Test job (local wrapper)

This repo does not ship a reusable test workflow. The consumer keeps a local job that checks out, installs tools with `setup-mise`, then runs **that repo's** scripts.

enginebay [`.github/workflows/ci.yml`](https://github.com/hskksk/enginebay/blob/main/.github/workflows/ci.yml) after [#21](https://github.com/hskksk/enginebay/pull/21) and [#22](https://github.com/hskksk/enginebay/pull/22):

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hskksk/gh-actions/actions/setup-mise@v1
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: pnpm test
      - run: pnpm typecheck
```

comitia [`.github/workflows/ci.yml`](https://github.com/hskksk/comitia/blob/main/.github/workflows/ci.yml) uses the same install steps, and adds a pull-request `semantic-release --dry-run` job plus a Docker build. That file also sets `actions: write` so Docker's GitHub Actions cache can write. Its release workflow is a separate local job, not `npm-release-staged`.

Add a test job only when the repo already has something to run. social-studies-quest [#52](https://github.com/hskksk/social-studies-quest/pull/52) kept `.github/workflows/regression.yml` (`node --test`). cloud-opencode [#2](https://github.com/hskksk/cloud-opencode/pull/2) has no test script and added no test job.

## pnpm and Node version alignment

`actions/setup-mise` installs the versions in the consumer **`.mise.toml`**. Reusable `opencode` and `npm-release-staged` call it after checkout. The workflow inputs `pnpm-version`, `node-version`, and `bun-version` are deprecated and unused. A `with:` block that still sets them does not change what CI installs.

Keep these on one version:

| Pin | Where |
| --- | --- |
| pnpm | `.mise.toml` `[tools].pnpm` and `package.json` `"packageManager": "pnpm@X.Y.Z"` |
| Node | `.mise.toml` `[tools].node` and, when present, `package.json` `"engines".node` |
| Lockfile | `pnpm-lock.yaml` generated by that same pnpm |

comitia is aligned: [#157](https://github.com/hskksk/comitia/pull/157) wrote `pnpm = "10.33.3"` and `node = "22"` into `.mise.toml`, matching the previous workflow pins and the current `"packageManager": "pnpm@10.33.3"`.

enginebay drifted, and it is the case to avoid. [#22](https://github.com/hskksk/enginebay/pull/22) pinned pnpm **11.25.0** in `.mise.toml`. `opencode.yml` and `publish.yml` still pass `pnpm-version: "11.25.0"` and `node-version: "22.14.0"`, which `setup-mise` ignores. [#28](https://github.com/hskksk/enginebay/pull/28) then set `"packageManager": "pnpm@12.22.0"` and regenerated the lockfile without updating `.mise.toml`. CI still installs pnpm 11.25.0. When you bump `packageManager`, bump `.mise.toml` (and drop the leftover `pnpm-version` / `node-version` inputs) in the same change.

Repos that do not use pnpm (social-studies-quest, cloud-opencode, hskksk-infrastructure) do not add a pin.

`npm-release-staged` still runs `npm install -g npm@^11.15.0` before `npm stage publish`. Pin `npm` ≥ 11.15.0 in `.mise.toml` as well (enginebay does). Bun consumers set `toolchain: bun` and pin `bun` and `node` in `.mise.toml`.

## `npm-release-staged`

Copy [`examples/npm-release-staged-consumer.yml`](../examples/npm-release-staged-consumer.yml). The caller owns `on:` (usually `push` to `main`) and `concurrency`. **`.releaserc.json` stays in the consumer.** For staged npm publish it needs `@semantic-release/npm` with `npmPublish: false` and an `@semantic-release/exec` `publishCmd` of `npm stage publish`.

```yaml
jobs:
  release:
    uses: hskksk/gh-actions/.github/workflows/npm-release-staged.yml@v1
    permissions:
      contents: write
      issues: write
      pull-requests: write
      id-token: write
    with:
      run-build: ""
```

| Input | When to set it |
| --- | --- |
| `toolchain` | `pnpm` (default) or `bun` |
| `run-typecheck` / `run-test` / `run-build` | Defaults are `$PM run typecheck`, `$PM run test`, `$PM run build`. Set `run-build: ""` or `run-typecheck: ""` to skip. enginebay `publish.yml` skips build because `prepare` already runs `tsc`. |

**Human:** [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers) for this repository (OIDC, no `NPM_TOKEN`); approve staged releases (2FA); Conventional Commits on `main`; merge with a merge commit or rebase. A squash hides `feat` / `fix` from semantic-release.

Skip this workflow when the repo does not publish to npm. comitia releases GitHub tags from its own `release.yml`. social-studies-quest, cloud-opencode, and hskksk-infrastructure have nothing to publish.

## `opencode`

Copy [`examples/opencode-consumer.yml`](../examples/opencode-consumer.yml) to `.github/workflows/opencode.yml`. Triggers live on the wrapper. The reusable file's own `on:` is dogfooding for this repo; do not copy it as the way you invoke `workflow_call`.

```yaml
jobs:
  opencode:
    permissions:
      id-token: write
      contents: read
    uses: hskksk/gh-actions/.github/workflows/opencode.yml@v1
    secrets: inherit
    with:
      toolchain: pnpm
      trigger-allowlist: ${{ vars.OPENCODE_TRIGGER_ALLOWLIST }}
```

| Item | Value |
| --- | --- |
| Permissions | `id-token: write` (OIDC → OpenCode GitHub App) and `contents: read` (release lookup for the CLI). Both on the caller job. |
| Secrets | `OPENCODE_API_KEY` (`opencode/*`), `OPENCODE_GO_API_KEY` (`opencode-go/*`), passed with `secrets: inherit` |
| Variable | `OPENCODE_TRIGGER_ALLOWLIST` (optional extra logins) |
| Toolchain file | `.mise.toml` with node + pnpm, or bun when `toolchain: bun` |

**Human:** install the [OpenCode GitHub App](https://github.com/apps/opencode-agent); create the API keys.

enginebay [#21](https://github.com/hskksk/enginebay/pull/21) replaced an inline `anomalyco/opencode/github` job with this wrapper. Its current caller job sets only `id-token: write` and still passes the deprecated version inputs. New wrappers follow `examples/opencode-consumer.yml` (`id-token: write` **and** `contents: read`, versions only in `.mise.toml`). enginebay's wrapper also listens only to issue and review comments; the example adds `issues` and `pull_request`. Both are valid. The reusable job still runs only when the text contains `/oc`, `/opencode`, `/oc-deep`, or `/oc-gpt`.

social-studies-quest [#52](https://github.com/hskksk/social-studies-quest/pull/52) and cloud-opencode [#2](https://github.com/hskksk/cloud-opencode/pull/2) left OpenCode out: the App and API keys are a separate human step, and a minimal CI adoption does not include them.

## Conventional Commits in the consumer repo

`lint-pr` fails the PR until the title and each authored commit match [Conventional Commits](https://www.conventionalcommits.org/). Agents read `AGENTS.md` before the README. When you add `lint-pr`, add a short section there (or in the contributing guide the repo already points agents at).

social-studies-quest [#52](https://github.com/hskksk/social-studies-quest/pull/52) appended this to an existing `AGENTS.md`. cloud-opencode [#2](https://github.com/hskksk/cloud-opencode/pull/2) created `AGENTS.md` for it. English equivalent:

```markdown
## Commits and PR titles

`.github/workflows/lint-pr.yml` (reusable workflow from hskksk/gh-actions) checks the PR title and every commit on the branch against Conventional Commits.

- Form: `type(optional-scope): subject` (for example `fix(ui): correct card overlap`)
- Common types: `feat`, `fix`, `docs`, `refactor`, `chore`, `ci`, `test`
- The PR title uses the same form
```

When the repo also runs semantic-release (enginebay, comitia, this repo), say in that same section: merge with a merge commit or rebase; `feat` is a minor bump; a breaking change (`!` or a `BREAKING CHANGE:` footer) is major; with the catch-all release rule, every other conventional type that reaches `main` is at least a patch.

## Permissions and secrets

| Piece | Caller permissions | Secrets and variables |
| --- | --- | --- |
| `lint-pr` | `contents: read`, `pull-requests: read` | none |
| Local test job | `contents: read` (add `actions: write` only if a step writes the Actions cache) | none, unless a dry-run needs `GITHUB_TOKEN` |
| `npm-release-staged` | `contents: write`, `issues: write`, `pull-requests: write`, `id-token: write` | npm Trusted Publishing (OIDC). `GITHUB_TOKEN` is automatic. |
| `opencode` | `id-token: write`, `contents: read` | Secrets `OPENCODE_API_KEY`, `OPENCODE_GO_API_KEY`. Variable `OPENCODE_TRIGGER_ALLOWLIST`. |
| `setup-supabase-cli` | job `env` mapped from secrets — they are not env vars on their own | `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, `SUPABASE_DB_PASSWORD` |
| `publish-github-pages-artifact` | Pages deploy job uses the `github-pages` environment | Site URL variables such as `NEXT_PUBLIC_SITE_URL`. **Human:** turn on Pages. |

## Human vs agent

| Topic | Agent | Human |
| --- | --- | --- |
| Wrapper YAML, `commitlint.config.mjs`, `AGENTS.md` Conventional Commits section | ✓ | |
| `.mise.toml` pins aligned with `packageManager` | ✓ | |
| Required status checks | | ✓ |
| OpenCode GitHub App, API keys, allowlist variable | | ✓ |
| npm Trusted Publishing and stage approve (2FA) | | ✓ |
| Supabase secrets, GitHub Pages, org Actions policy | | ✓ |
