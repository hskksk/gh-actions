# Consumer wiring checklist

What a **consumer repository** (`your-org/your-app`) adds or changes when it wires this repo. Pin **`@v1`** (`uses: hskksk/gh-actions/...@v1`). Copy-paste YAML lives in [`examples/`](../examples/). Behavior of each artifact stays in the [README catalog](../README.md#integrating-into-another-repository).

A repo takes only the rows that match it. Docs-only repositories stop after `lint-pr`. npm packages add a release workflow. OpenCode is a separate opt-in (GitHub App + API keys).

## Which pieces to add

| Shape of `your-org/your-app` | Add | Leave out |
| --- | --- | --- |
| Publishes an npm package | Local test workflow on `actions/setup-mise`; [lint-pr wrapper](../examples/lint-pr-consumer.yml); [opencode wrapper](../examples/opencode-consumer.yml) if you opt in; [npm-release-staged wrapper](../examples/npm-release-staged-consumer.yml); `.mise.toml`. Keep `.releaserc.json` in the consumer. | Nothing from another repository. Copy only [`examples/`](../examples/). |
| Cuts GitHub releases, not npm | `setup-mise` in the existing CI and release jobs; committed `.mise.toml` with the same tool versions the old setup steps used; `lint-pr`. Track `.mise.toml` and ignore `.mise.local.toml`. | `npm-release-staged`. Keep a **local** semantic-release job (`workflow_run` after CI). Skip OpenCode unless you opt in. |
| No Node toolchain | `.github/workflows/lint-pr.yml` and root `commitlint.config.mjs`. | No pnpm pin, test job, OpenCode workflow, or npm release. |
| Already has a test workflow | `lint-pr`, `commitlint.config.mjs`, and a Conventional Commits section in `AGENTS.md`. | The existing test workflow (for example `.github/workflows/ci.yml`, or a workflow that runs `node --test`). |
| Docs and an API spec only | The same `lint-pr` pair, and `AGENTS.md` if the repo does not have one yet. | No test script, package manager, npm release, or OpenCode workflow. |

Call `actions/setup-mise` at `hskksk/gh-actions/actions/setup-mise@v1`. The path without `actions/` (`hskksk/gh-actions/setup-mise@v1`) is the old layout.

## Every adoption

- [ ] Enable Actions. Org policy must allow this repository's actions.
- [ ] Pin `@v1`. Use an immutable `v1.x.y` tag only when Dependabot should bump the ref.
- [ ] Put `permissions` on the **caller job** that `uses:` the reusable workflow. A workflow-level `permissions` block caps the job token and does not grant `id-token`.
- [ ] Pass `secrets: inherit` only for workflows that read secrets (`opencode`). `lint-pr` needs none; `GITHUB_TOKEN` is automatic.
- [ ] Record new secrets and variables in the **consumer** README.
- [ ] Document Conventional Commits in the consumer `AGENTS.md` or contributing guide. See [below](#conventional-commits-in-the-consumer-repo).

## `lint-pr`

Copy [`examples/lint-pr-consumer.yml`](../examples/lint-pr-consumer.yml) to `.github/workflows/lint-pr.yml` in `your-org/your-app` and [`examples/commitlint.config.mjs`](../examples/commitlint.config.mjs) to the repo root. The reusable workflow reads the **consumer** config. This repo's own workflow is [`.github/workflows/lint-pr.yml`](../.github/workflows/lint-pr.yml).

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

The copied config ignores GitHub's `Merge pull request #… from …` subjects. When a bot writes long bodies, add `ignores` for subjects such as `chore(deps): bump` and `chore(deps-dev): bump`. [`commitlint.config.mjs`](../commitlint.config.mjs) in this repo also forces a lower-case subject; [`examples/commitlint.config.mjs`](../examples/commitlint.config.mjs) does not. Copy the example, then add repo rules on top.

**Human:** mark both jobs required if merges are gated on them.

## Test job (local wrapper)

This repo does not ship a reusable test workflow. The consumer keeps a local job that checks out, installs tools with `setup-mise`, then runs **that repo's** scripts. Put this in `your-org/your-app` at `.github/workflows/ci.yml` when the package has `build`, `test`, and `typecheck` scripts:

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

Same install steps apply when CI also has a pull-request `semantic-release --dry-run` job or a container build. Grant `actions: write` on that workflow only when a step writes the Actions cache (a Docker build that uses `type=gha` is the usual case). A GitHub-only release stays a local job in `.github/workflows/release.yml` and does not call `npm-release-staged`.

Add a test job only when the repo already has something to run. Keep an existing `node --test` workflow as it is. A repo with no test script gets no test job.

## pnpm and Node version alignment

[`actions/setup-mise`](../actions/setup-mise/action.yml) installs the versions in the consumer **`.mise.toml`**. Reusable [`opencode.yml`](../.github/workflows/opencode.yml) and [`npm-release-staged.yml`](../.github/workflows/npm-release-staged.yml) call it after checkout. The workflow inputs `pnpm-version`, `node-version`, and `bun-version` are deprecated and unused. A `with:` block that still sets them does not change what CI installs.

Keep these on one version in `your-org/your-app`:

| Pin | Where |
| --- | --- |
| pnpm | `.mise.toml` `[tools].pnpm` and `package.json` `"packageManager": "pnpm@X.Y.Z"` |
| Node | `.mise.toml` `[tools].node` and, when present, `package.json` `"engines".node` |
| Lockfile | `pnpm-lock.yaml` generated by that same pnpm |

Aligned: `.mise.toml` repeats the pnpm and Node versions the old `pnpm/action-setup` / `setup-node` steps used, and `packageManager` is that same `pnpm@X.Y.Z`.

Drift to avoid: `.mise.toml` still says `pnpm = "11.25.0"` while `package.json` says `"packageManager": "pnpm@12.22.0"`, and `opencode.yml` or the release workflow still passes `pnpm-version` / `node-version`. Those inputs do nothing. CI installs 11.25.0. When you bump `packageManager`, bump `.mise.toml` and delete the leftover inputs in the same change.

A repo that does not use pnpm does not add a pin.

`npm-release-staged` still runs `npm install -g npm@^11.15.0` before `npm stage publish`. Pin `npm` ≥ 11.15.0 in `.mise.toml` as well. Bun consumers set `toolchain: bun` and pin `bun` and `node` in `.mise.toml`.

## `npm-release-staged`

Copy [`examples/npm-release-staged-consumer.yml`](../examples/npm-release-staged-consumer.yml) to `.github/workflows/release.yml` (the filename may differ). The caller owns `on:` (usually `push` to `main`) and `concurrency`. **`.releaserc.json` stays in the consumer.** For staged npm publish it needs `@semantic-release/npm` with `npmPublish: false` and an `@semantic-release/exec` `publishCmd` of `npm stage publish`. The reusable workflow is [`.github/workflows/npm-release-staged.yml`](../.github/workflows/npm-release-staged.yml).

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
| `run-typecheck` / `run-test` / `run-build` | Defaults are `$PM run typecheck`, `$PM run test`, `$PM run build`. Set `run-build: ""` or `run-typecheck: ""` to skip. Skip build when `package.json` `prepare` already runs the compiler. [`examples/npm-release-staged-consumer.yml`](../examples/npm-release-staged-consumer.yml) shows `run-build: ""`. |

**Human:** [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers) for `your-org/your-app` (OIDC, no `NPM_TOKEN`); approve staged releases (2FA); Conventional Commits on `main`; merge with a merge commit or rebase. A squash hides `feat` / `fix` from semantic-release.

Skip this workflow when the repo does not publish to npm. A GitHub-tags-only release stays in the consumer's own `release.yml`. A repo with no package to publish adds no release workflow.

## `opencode`

Copy [`examples/opencode-consumer.yml`](../examples/opencode-consumer.yml) to `.github/workflows/opencode.yml`. Triggers live on the wrapper. [`.github/workflows/opencode.yml`](../.github/workflows/opencode.yml) in this repo also has `on:` for dogfooding; do not copy those triggers as the way you invoke `workflow_call`.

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

**Human:** install the [OpenCode GitHub App](https://github.com/apps/opencode-agent) on `your-org/your-app`; create the API keys.

Match [`examples/opencode-consumer.yml`](../examples/opencode-consumer.yml): `id-token: write` and `contents: read`, versions only in `.mise.toml`. A caller that sets only `id-token: write`, or that still passes `pnpm-version` / `node-version`, is short of that contract. The wrapper may listen only to issue and review comments, or also to `issues` and `pull_request` as the example does. Both are valid. The reusable job still runs only when the text contains `/oc`, `/opencode`, `/oc-deep`, or `/oc-gpt`.

Leave OpenCode out of a minimal CI change. The GitHub App and API keys are a separate human step.

## Conventional Commits in the consumer repo

`lint-pr` fails the PR until the title and each authored commit match [Conventional Commits](https://www.conventionalcommits.org/). Agents read `AGENTS.md` before the README. When you add `lint-pr`, add a short section there, or create `AGENTS.md` when `your-org/your-app` does not have one (or use the contributing guide the repo already points agents at).

```markdown
## Commits and PR titles

`.github/workflows/lint-pr.yml` (reusable workflow from hskksk/gh-actions) checks the PR title and every commit on the branch against Conventional Commits.

- Form: `type(optional-scope): subject` (for example `fix(ui): correct card overlap`)
- Common types: `feat`, `fix`, `docs`, `refactor`, `chore`, `ci`, `test`
- The PR title uses the same form
```

When the repo also runs semantic-release, say in that same section: merge with a merge commit or rebase; `feat` is a minor bump; a breaking change (`!` or a `BREAKING CHANGE:` footer) is major; with the catch-all release rule in this repo's [`.releaserc.json`](../.releaserc.json), every other conventional type that reaches `main` is at least a patch. Copy that rule into the consumer `.releaserc.json` only when the package should release the same way.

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
