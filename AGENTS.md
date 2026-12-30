# Agents

Adoption checklists, catalog, and **human handoffs** for using this repo in **other** projects are in **[README.md](./README.md)** — start at [Integrating into another repository](./README.md#integrating-into-another-repository). The file-by-file consumer checklist is **[docs/consumer-checklist.md](./docs/consumer-checklist.md)**. The recommended agent skill marketplaces and their main skills are in **[docs/agent-skills.md](./docs/agent-skills.md)**.

## When workflows or examples change

When you add or change a reusable workflow (a file under `.github/workflows/` that exposes `workflow_call`) or a consumer-facing example (anything under `examples/`, including `commitlint.config.mjs`), check whether [docs/consumer-checklist.md](./docs/consumer-checklist.md) and [README.md](./README.md) need the same update.

Update both in that PR when the change affects what a consumer must add or edit: wrapper YAML, job `permissions`, secrets, variables, `.mise.toml` pins, `packageManager` alignment, or the Conventional Commits section the consumer keeps in `AGENTS.md` (or its contributing guide). Update the README catalog and the checklist's permissions table together so they do not drift.

Write those docs with a placeholder such as `your-org/your-app`. Link only files in this repository (`examples/`, `.github/workflows/`, `actions/`, `docs/`). Do not name another repository, and do not link `owner/repo` or a pull request in some other repo.
