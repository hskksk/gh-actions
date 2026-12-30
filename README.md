# gh-actions

Shared [GitHub Actions](https://github.com/features/actions) for [hskksk](https://github.com/hskksk) repositories. Pin **`@v1`** in consumer repos.

**Consumer checklist:** [docs/consumer-checklist.md](docs/consumer-checklist.md) — files, permissions, secrets, pnpm/Node pins, and the Conventional Commits note a consumer repo adds when wiring these workflows. Start there for a new adoption. The sections below are the catalog and the per-workflow reference.

## Tagging and releases

This repo is **not** published to npm. Versioning exists so [semantic-release](https://semantic-release.gitbook.io/) can cut GitHub Releases from Conventional Commits on `main`.

| Ref | Kind | Purpose |
| --- | --- | --- |
| `v1.0.3`, `v1.1.0`, … | Immutable **release tag** | Exact snapshot; created by semantic-release on each release. |
| `v1`, `v2`, … | **Floating major tag** | Points at the latest release on that major line. Updated automatically after each release (`scripts/update-major-action-ref.sh`). Use this in consumer workflows: `uses: hskksk/gh-actions/actions/setup-mise@v1`. |

**Do not use a `v1` branch** for consumers—branches are easy to delete and break `@v1` resolution in GitHub Actions.

**Release flow:** merge to `main` → **CI** succeeds → **Release** workflow runs semantic-release → GitHub Release + `vX.Y.Z` tag → floating `vX` tag is force-updated to the same commit.

**Merging to `main`:** use **merge commit** or **rebase and merge**, not squash. semantic-release reads each commit on `main`; squash titles hide `feat`/`fix` commits that lived only in the PR body. The [`lint-pr`](.github/workflows/lint-pr.yml) workflow enforces [Conventional Commits](https://www.conventionalcommits.org/) on the **PR title** ([`action-semantic-pull-request`](https://github.com/amannn/action-semantic-pull-request)) and on authored commits in the PR ([`commitlint`](https://commitlint.js.org/) via [`commitlint-github-action`](https://github.com/wagoid/commitlint-github-action)). GitHub-generated merge commits are exempt through each consumer repo's commitlint config. Use types such as `feat`, `fix`, `perf` when you want a release; with the catch-all rule in [`.releaserc.json`](.releaserc.json), every Conventional Commit that reaches `main`—including `refactor`, `chore`, and `docs`—triggers at least a **patch** release, `feat` bumps **minor**, and a breaking change (`!` such as `feat!: …`, or a `BREAKING CHANGE:` footer) bumps **major**.

**Tag ancestry:** semantic-release only treats `vX.Y.Z` tags that are **reachable from `main`** as prior releases. If tags were created on an old history line, either move them onto `main` or cut a new `vX.Y.Z` on `main` before the Release workflow runs.

**One-time recovery:** if `v1` is missing but `v1.0.x` tags exist, point it at the latest 1.x tag:

```bash
git fetch --tags
latest="$(git tag -l 'v1.*' | sort -V | tail -1)"
git tag -fa v1 -m "Track latest 1.x (${latest})" "${latest}^{}"
git push origin refs/tags/v1 --force
```

**Coding agents:** If the user wants to adopt something from this repo into another project (e.g. *“add the opencode workflow from gh-actions”*), read **[docs/consumer-checklist.md](docs/consumer-checklist.md)** and **this file**—especially [Integrating into another repository](#integrating-into-another-repository)—then inspect the **target** repo and list work plus **human-only** tasks (secrets, npm approve, etc.).

## Repository layout

| Path | Purpose |
| --- | --- |
| [`docs/consumer-checklist.md`](docs/consumer-checklist.md) | What a **consumer repo** adds or changes (workflows, pins, permissions, secrets, Conventional Commits). |
| [`docs/agent-skills.md`](docs/agent-skills.md) | Recommended agent skill marketplaces (HashiCorp, Anthropic, Supabase, Vercel, Superpowers), main skills, installation, and repository placement. |
| [`actions/`](actions/) | Shared **composite / Node actions** consumed as `uses: hskksk/gh-actions/actions/<name>@v1`. |
| [`.github/workflows/`](.github/workflows/) | **`ci.yml` / `release.yml`** (this repo) and **reusable** `workflow_call` workflows (`lint-pr.yml`, `opencode.yml`, `npm-release-staged.yml`). |

The recommended agent skill marketplaces and their main skills are listed in [docs/agent-skills.md](docs/agent-skills.md).

---

## Integrating into another repository

The file-by-file checklist is **[docs/consumer-checklist.md](docs/consumer-checklist.md)** (what to add, what to leave out, permissions, secrets, version pins, Conventional Commits in the consumer `AGENTS.md`). Use this section for the catalog, templates, and human handoffs for one artifact. Copy only the steps that match the target repo. Describe that repo as `your-org/your-app`; do not name or link another repository in these docs.

### How to read the request

1. **Identify the artifact** — reusable workflow (under `.github/workflows/` here) vs action (under [`actions/`](actions/)).
2. **Pin a ref** — `@v1` for production; `@main` or a SHA only for experiments.
3. **Inspect the target repo** — `package.json`, `.github/workflows/`, `.releaserc.json`, `supabase/`, Pages settings.
4. **Plan the diff** — add, replace, or delete workflows; pin Node/pnpm/Bun (and related CLIs) in **`.mise.toml`**.
5. **Separate human tasks** — API keys, npm trusted publishing, stage approve (2FA), Supabase dashboard, GitHub Pages environment, org Actions policy.

Artifacts are consumed via GitHub paths only (e.g. `uses: hskksk/gh-actions/actions/opencode-resolver@v1`), not npm install.

### Catalog

| User intent | Use | Type |
|-------------|-----|------|
| OpenCode on `/oc` | `.github/workflows/opencode.yml` + [`examples/opencode-consumer.yml`](examples/opencode-consumer.yml) | Reusable workflow |
| Conventional Commits lint (PR title + commits) | `.github/workflows/lint-pr.yml` + [`examples/lint-pr-consumer.yml`](examples/lint-pr-consumer.yml) | Reusable workflow |
| npm semantic-release + `npm stage publish` (pnpm or Bun) | `.github/workflows/npm-release-staged.yml` + [`examples/npm-release-staged-consumer.yml`](examples/npm-release-staged-consumer.yml) | Reusable workflow |
| Parse `/oc` only (custom workflow) | `actions/opencode-resolver` | Node action |
| OpenCode CI permissions (`/tmp`, non-interactive) | `actions/opencode-ci-config` | Composite |
| Install OpenCode + `opencode github run` in CI | `actions/opencode-github-run` | Composite |
| pnpm + Node | `actions/setup-pnpm` | Composite |
| mise (pinned action + release) | `actions/setup-mise` | Composite |
| Supabase CLI in CI | `actions/setup-supabase-cli` | Composite |
| Upload Pages artifact after build | `actions/publish-github-pages-artifact` | Composite |

The reusable workflow **file name here** for OpenCode is `opencode.yml`. The consumer may name their wrapper workflow anything.

### Common steps (every adoption)

- [ ] Add or thin `.github/workflows/*.yml` with `uses: hskksk/gh-actions/...` and correct `permissions` / `secrets: inherit`.
- [ ] Confirm **Actions** are enabled (org policy may block third-party actions).
- [ ] Document new secrets/variables in the **target** repo README.
- [ ] Open a PR and verify CI in the **consumer** repo.

### `opencode` reusable workflow

**`uses: hskksk/gh-actions/.github/workflows/opencode.yml@v1`**

In **this** repo, `opencode.yml` includes issue/PR `on:` triggers for dogfooding. **Consumer repos** add their own `on:` in a thin wrapper (below) and call this file via `workflow_call`. Job flow: checkout → `opencode-resolver` (optional model ack via App OIDC) → `opencode-ci-config` (`OPENCODE_CONFIG` → bundled `opencode.json`, not files under the consumer `.opencode/`) → pnpm or Bun (build mode) → `actions/opencode-github-run` (OIDC + [OpenCode GitHub App](https://github.com/apps/opencode-agent); replaces the frozen `anomalyco/opencode/github` action). Direct runs use `vars.OPENCODE_TRIGGER_ALLOWLIST` when `trigger-allowlist` input is empty.

**Inspect target:** existing `opencode.yml` (replace inline `github-script`), lockfile, pnpm vs Bun.

#### Consumer template (copy into your repo)

Canonical file: **[`examples/opencode-consumer.yml`](examples/opencode-consumer.yml)** — copy to `.github/workflows/opencode.yml` in **your** repo and open a PR. Do not copy `gh-actions`’s built-in triggers into consumers; only add this thin wrapper that calls `workflow_call`.

```yaml
# Same as examples/opencode-consumer.yml — keep in sync when adopting
name: opencode

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, edited]
  pull_request:
    types: [opened, edited]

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

Use `toolchain: bun` when the consumer repo uses Bun. Pin Node/pnpm/Bun in the consumer **`.mise.toml`** (not deprecated `pnpm-version` / `node-version` inputs on `with:`).

#### Common mistakes (caller wrapper)

| Mistake | Why it breaks |
|--------|----------------|
| No `permissions` on the `opencode` job | Reusable workflow cannot get `id-token: write`; workflow file validation fails |
| Omitting `id-token: write` on the caller job | No OIDC → no App token for ack comments or `opencode github run` |
| Omitting `contents: read` on the caller job | Lower API quota if you override `opencode-version` to resolve from GitHub Releases |
| Workflow-level `permissions: contents: read` only | Caps the job token; caller job still needs `id-token: write` on the **job** |
| `GITHUB_TOKEN` + `use_github_token` without switching the reusable workflow | This template uses OIDC + App; do not mix modes |
| Missing `.mise.toml` in the consumer repo | `setup-mise` has nothing to install for build mode |

The **caller job** must grant **`id-token: write`** and **`contents: read`** (same as the reusable workflow). Model ack and OpenCode exchange OIDC for the OpenCode GitHub App installation token inside `opencode github run`—not the workflow `GITHUB_TOKEN`. Reusable workflows cannot elevate beyond what the caller allows.

| Secret | Purpose |
|--------|---------|
| `OPENCODE_API_KEY` | Zen / `opencode/*` |
| `OPENCODE_GO_API_KEY` | `opencode-go/*` |

| Variable | Purpose |
|----------|---------|
| `OPENCODE_TRIGGER_ALLOWLIST` | Extra allowed trigger logins |

**Human:** install [OpenCode GitHub App](https://github.com/apps/opencode-agent) on the repo; create OpenCode API keys → repo secrets; optional allowlist variable.

**Agent:** remove old inline resolver; add **`.mise.toml`** with the caller’s toolchain; use `toolchain: bun` + `stub-opencode-auth: true` when needed (e.g. prism-style).

### `opencode-ci-config` composite action

Use when OpenCode runs in CI and you need permissions (e.g. **`external_directory` for `/tmp`**) without committing `.opencode/` or `opencode.json` in the consumer repo.

The action only sets `OPENCODE_CONFIG` to **`${{ github.action_path }}/opencode.json`** on the runner (config ships inside this repository’s action folder). The reusable `opencode.yml` wires this automatically before `opencode-github-run`:

```yaml
- uses: hskksk/gh-actions/actions/opencode-ci-config@v1

- uses: hskksk/gh-actions/actions/opencode-github-run@v1
  env:
    OPENCODE_CONFIG: ${{ env.OPENCODE_CONFIG }}
    OPENCODE_API_KEY: ${{ secrets.OPENCODE_API_KEY }}
    # …
  with:
    model: opencode/big-pickle
    prompt: …
```

[OpenCode config precedence](https://opencode.ai/docs/config/): `OPENCODE_CONFIG` loads after global `~/.config/opencode` and before project `opencode.json`, so the checkout stays clean and you avoid a repo-root `.opencode` tree. To override further at runtime, use `OPENCODE_CONFIG_CONTENT` on the OpenCode step (highest among env-based overrides).

Edit permissions in [`actions/opencode-ci-config/opencode.json`](actions/opencode-ci-config/opencode.json) here in **gh-actions**, then release a new tag.

### `npm-release-staged` reusable workflow

**`uses: hskksk/gh-actions/.github/workflows/npm-release-staged.yml@v1`**

typecheck → test → build → `semantic-release`, on **pnpm or Bun**. **`.releaserc.json` stays in the consumer repo.**

Canonical file: **[`examples/npm-release-staged-consumer.yml`](examples/npm-release-staged-consumer.yml)** — copy to `.github/workflows/<name>.yml` in **your** repo; the caller defines `on:` (typically `push` to `main`) and `concurrency`.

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
      run-typecheck: ""
      run-build: ""
```

| Input | Default | Notes |
| --- | --- | --- |
| `toolchain` | `pnpm` | `pnpm` or `bun`. Selects the install step (`pnpm install` / `bun install`), the `$PM` expansion, and the release command (`pnpm exec semantic-release` / `bunx semantic-release`). |
| `run-typecheck` / `run-test` / `run-build` | `$PM run typecheck` / `$PM run test` / `$PM run build` | `$PM` expands to the selected toolchain. Leave `run-typecheck` or `run-build` empty to skip. |

**Bun consumers:** set `toolchain: bun` and pin **`bun` and `node`** in `.mise.toml` — the npm CLI (≥ 11.15.0) is still required for `npm stage publish`. Override `run-test` only when the repo has no `test` script.

**Human:** npm [Trusted Publishing](https://docs.npmjs.com/trusted-publishers); approve staged releases (2FA); Conventional Commits on `main`; merge with a merge commit or rebase (a squash hides `feat`/`fix` from semantic-release).

**Agent:** keep `.releaserc.json` unless asked; add **`.mise.toml`** (include `npm` ≥ 11.15.0 for stage publish when using this workflow); override `run-typecheck` / `run-test` / `run-build` if scripts differ.

### `lint-pr` reusable workflow

**`uses: hskksk/gh-actions/.github/workflows/lint-pr.yml@v1`**

Runs [`action-semantic-pull-request`](https://github.com/amannn/action-semantic-pull-request) on the **PR title** and [`commitlint-github-action`](https://github.com/wagoid/commitlint-github-action) on PR commits. In **this** repo, `lint-pr.yml` includes its own `pull_request` trigger for dogfooding; **consumer repos** add a thin wrapper and call it via `workflow_call`. GitHub-generated merge commits are ignored by the consumer's commitlint config; authored commits remain subject to the configured rules.

```yaml
name: lint-pr

on:
  pull_request:

jobs:
  lint-pr:
    permissions:
      contents: read
      pull-requests: read
    uses: hskksk/gh-actions/.github/workflows/lint-pr.yml@v1
```

Canonical files: **[`examples/lint-pr-consumer.yml`](examples/lint-pr-consumer.yml)** and **[`examples/commitlint.config.mjs`](examples/commitlint.config.mjs)**.

The caller job must grant at least **`contents: read`** + **`pull-requests: read`**; no secrets are needed (`GITHUB_TOKEN` is automatic). Before using this workflow, copy **`examples/commitlint.config.mjs`** to `commitlint.config.mjs` at the root of the **consumer** repo. The reusable workflow reads the consumer's config, not this repository's. The config extends `@commitlint/config-conventional` and explicitly ignores GitHub-generated `Merge pull request #... from ...` messages (commitlint's built-in ignore pattern does not match that full GitHub subject) and Dependabot `chore(deps): bump` / `chore(deps-dev): bump` subjects whose bodies list long URLs. Add any repo-specific rules to the copied file (this repo's [`.mjs`](commitlint.config.mjs) also forces lower-case subjects; the example does not).

**Human:** make both jobs required status checks if you gate merges on them. **Agent:** add the wrapper workflow; keep commit/PR-message conventions in the consumer README.

### `opencode-github-run` composite action

**`uses: hskksk/gh-actions/actions/opencode-github-run@v1`** — installs OpenCode 1.x (default **1.19.5**, overridable via `opencode-version`) and runs `opencode github run`. Uses `GITHUB_TOKEN` when resolving the CLI version from GitHub Releases. Inputs mirror the frozen upstream `anomalyco/opencode/github` action (`model`, `agent`, `share`, `prompt`, `use_github_token`, etc.).

### `opencode-resolver` (action only)

**`uses: hskksk/gh-actions/actions/opencode-resolver@v1`** — outputs `mode`, `model`, `prompt`. Pair with `opencode-github-run` (or the reusable `opencode.yml` workflow).

### `setup-pnpm`

Legacy composite (pnpm/action-setup + setup-node). Prefer **`setup-mise`** and a committed **`.mise.toml`** in consumer repos. Still supported for older workflows.

### `setup-mise`

Default for CI in hskksk repos. Installs tools from the checked-out **`.mise.toml`**. Pins `jdx/mise-action` to a commit on `main` and the mise binary to a GitHub Release (immutable).

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: hskksk/gh-actions/actions/setup-mise@v1
  - run: pnpm install --frozen-lockfile
```

Reusable workflows **`opencode.yml`** and **`npm-release-staged.yml`** call `actions/setup-mise` on the caller repository (after checkout).

Inputs: `version` (mise release, default `2026.10.2`), `install`, `cache`.

### `setup-supabase-cli`

Verifies `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, and `SUPABASE_DB_PASSWORD` are set as **environment variables** (map from `secrets` on the job or workflow). Optionally installs the CLI.

**Secrets are not automatically env vars** — you must assign them explicitly, for example:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
      SUPABASE_PROJECT_REF: ${{ secrets.SUPABASE_PROJECT_REF }}
      SUPABASE_DB_PASSWORD: ${{ secrets.SUPABASE_DB_PASSWORD }}
    steps:
      - uses: actions/checkout@v4
      - uses: hskksk/gh-actions/actions/setup-mise@v1
      - uses: hskksk/gh-actions/actions/setup-supabase-cli@v1
        with:
          install: "false"
```

With **`install: "false"`**, only the secret guard runs; pin `supabase` in **`.mise.toml`** and install via `setup-mise`. Default **`install: "true"`** keeps `supabase/setup-cli@v2`.

**Human:** Supabase token, project ref, DB password secrets. **Agent:** keep `pnpm run deploy` and project `.env` steps in the consumer workflow.

### `publish-github-pages-artifact`

Caller builds, then uploads; separate job runs `actions/deploy-pages@v4`. Use `skip: "true"` when site URL unset.

**Human:** enable Pages (artifact), `github-pages` environment, variables such as `NEXT_PUBLIC_SITE_URL`.

### Human vs agent (summary)

| Topic | Agent | Human |
|-------|-------|-------|
| Consumer workflow YAML | ✓ | |
| API keys / npm tokens | | ✓ |
| npm trusted publisher + stage approve | | ✓ |
| Supabase / Pages / org Actions policy | | ✓ |
| Version pins in caller **`.mise.toml`** | ✓ | |

---

## Actions (reference)

### `opencode-resolver`

```yaml
- uses: hskksk/gh-actions/actions/opencode-resolver@v1
  id: slash
  with:
    trigger-allowlist: ${{ vars.OPENCODE_TRIGGER_ALLOWLIST }}
```

### `setup-pnpm`

Inputs: `pnpm-version`, `node-version`, `cache`, `install`, `frozen-lockfile`, `cache-dependency-path`.

### `setup-mise`

Inputs: `version`, `install`, `cache`. Wraps `jdx/mise-action` with commit and release pins defined in this repo.

### `setup-supabase-cli`

Inputs: `install` (default `"true"`; set `"false"` when CLI comes from mise), `cli-version` (reserved).

Requires the three `SUPABASE_*` **env vars** (map from secrets on the job/workflow). When `install` is `"true"`, runs `supabase/setup-cli@v2`.

### `publish-github-pages-artifact`

Inputs: `path`, `skip` (default `false`).

## Reusable workflows (reference)

| File | Role |
|------|------|
| [`lint-pr.yml`](.github/workflows/lint-pr.yml) | Conventional Commits on PR title + every commit |
| [`opencode.yml`](.github/workflows/opencode.yml) | Full OpenCode job |
| [`npm-release-staged.yml`](.github/workflows/npm-release-staged.yml) | semantic-release + npm stage |

## Development (this repo)

Root **`.mise.toml`** pins Node, pnpm, npm, Bun, and actionlint. CI uses `actions/setup-mise`.

```bash
mise install
cd actions/opencode-resolver && pnpm install && pnpm test && pnpm run build
```

CI: **actionlint**, opencode-resolver test/build, composite smoke jobs, **semantic-release dry-run** on pull requests. PR title/commit lint lives in the separate [`lint-pr`](.github/workflows/lint-pr.yml) workflow.

**Releases:** see [Tagging and releases](#tagging-and-releases). After `main` CI passes, `.github/workflows/release.yml` runs semantic-release and refreshes the floating major tag.
