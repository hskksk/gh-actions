# Agent skill marketplaces

Catalog of upstream Agent Skill marketplaces and skill collections, plus the set recommended by **hskksk/gh-actions**. Each marketplace contains many skills; install only the plugins or skills a repository needs instead of installing everything.

## Recommended marketplaces

hskksk/gh-actions recommends the following five marketplaces/sources as the default set for hskksk repositories.

| Marketplace / source | Upstream | Use when the repository... | Main skills / plugins |
| --- | --- | --- | --- |
| **HashiCorp Agent Skills** (`hashicorp`) | [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | manages Terraform or Packer infrastructure | `terraform-style-guide`, `terraform-search-import`, `terraform-test`, `terraform-policy`, `terraform-stacks`, `refactor-module` |
| **Anthropic Skills** (`anthropic-agent-skills`) | [anthropics/skills](https://github.com/anthropics/skills) | creates Office/PDF documents, authors skills, builds MCP servers, or needs design guidance | `document-skills` (`docx`, `pdf`, `pptx`, `xlsx`), `example-skills` (`skill-creator`, `doc-coauthoring`, `frontend-design`, `mcp-builder`, `webapp-testing`, ...) |
| **Supabase Agent Skills** (`supabase-agent-skills`) | [supabase/agent-skills](https://github.com/supabase/agent-skills) | uses Supabase, Postgres, or Row Level Security | `supabase`, `supabase-postgres-best-practices` |
| **Vercel Agent Skills** | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | builds React/Next.js/React Native UI, writes docs, or operates Vercel projects | `react-best-practices`, `web-design-guidelines`, `writing-guidelines`, `react-native-skills`, `react-view-transitions`, `composition-patterns`, `vercel-optimize`, `deploy-to-vercel`, `vercel-cli-with-tokens` |
| **Superpowers Marketplace** (`superpowers-marketplace`) | [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | wants structured engineering workflows for planning, TDD, debugging, and review | `superpowers` (`brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `receiving-code-review`, ...) |

Recommended default per repository:

- Terraform repositories: **HashiCorp**, start with `terraform-style-guide`.
- Repositories containing documents, skills, or UI: **Anthropic**, start with `document-skills` and `skill-creator`.
- Supabase/Postgres repositories: **Supabase**.
- React/Next.js/React Native or Vercel-hosted repositories: **Vercel**.
- All repositories: **Superpowers** core plugin for planning, TDD, debugging, and verification workflows, if the agent supports Claude Code plugins.

## HashiCorp Agent Skills

- Marketplace: `hashicorp`
- Upstream: [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)
- Plugins: `terraform`, `packer`

```text
/plugin marketplace add hashicorp/agent-skills
/plugin install terraform@hashicorp
```

Main Terraform skills:

| Skill | Purpose |
| --- | --- |
| `terraform-style-guide` | Baseline for Terraform HCL style, configuration structure, security, and version control |
| `terraform-search-import` | Discover and bulk-import existing cloud resources |
| `terraform-test` | Write and run `.tftest.hcl` tests |
| `terraform-policy` | Write and test Terraform Policy / Sentinel conversions |
| `terraform-stacks` | Terraform Stacks configurations |
| `refactor-module` | Split a monolithic configuration into modules |

The Terraform bundle also includes provider-development and Azure-specific skills (`new-terraform-provider`, `provider-*`, `run-acceptance-tests`, `azure-verified-modules`). Those are for provider authors or Azure modules, not for ordinary consumer infrastructure configurations.

## Anthropic Skills

- Marketplace: `anthropic-agent-skills`
- Upstream: [anthropics/skills](https://github.com/anthropics/skills)
- Plugins: `document-skills`, `example-skills`, `claude-api`, `academy-guide`, `discernment-nudge`

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

Main plugins and skills:

| Plugin / skill | Purpose |
| --- | --- |
| `document-skills`: `docx`, `pdf`, `pptx`, `xlsx` | Create, read, edit, and analyze Word, PDF, PowerPoint, and Excel files |
| `example-skills`: `skill-creator` | Create, improve, and evaluate agent skills |
| `example-skills`: `doc-coauthoring` | Structured workflow for co-authoring documentation, proposals, and specs |
| `example-skills`: `frontend-design` | Visual design direction and typography guidance for new UI |
| `example-skills`: `mcp-builder` | Build MCP servers |
| `example-skills`: `webapp-testing` | Test local web applications with Playwright |
| `example-skills`: `canvas-design`, `algorithmic-art`, `web-artifacts-builder`, `theme-factory`, `brand-guidelines`, `internal-comms`, `slack-gif-creator` | Visual, artifact, and communication skills |
| `claude-api` | Claude API / Anthropic SDK reference and model migration guidance |

## Supabase Agent Skills

- Marketplace: `supabase-agent-skills`
- Upstream: [supabase/agent-skills](https://github.com/supabase/agent-skills)
- Plugins: `supabase`, `postgres-best-practices`

```text
/plugin marketplace add supabase/agent-skills
/plugin install supabase@supabase-agent-skills
/plugin install postgres-best-practices@supabase-agent-skills
```

Main skills:

| Skill | Purpose |
| --- | --- |
| `supabase` | Supabase products, client libraries/SSR, Auth, RLS, CLI, MCP, migrations, logs, and troubleshooting |
| `supabase-postgres-best-practices` | Postgres schema, queries, indexes, concurrency, RLS, connection pooling, and performance rules for Postgres anywhere |

Both can also be installed per repository with `npx skills add supabase/agent-skills --skill supabase` and `--skill supabase-postgres-best-practices`.

## Vercel Agent Skills

- Upstream: [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- Vercel publishes this collection for `npx skills add`; the repository does not currently ship a Claude Code plugin marketplace manifest.

```bash
npx skills add vercel-labs/agent-skills
```

Main skills:

| Skill | Purpose |
| --- | --- |
| `react-best-practices` | React and Next.js performance rules across data fetching, bundles, server rendering, and re-renders |
| `web-design-guidelines` | Audit UI code for accessibility, focus, forms, typography, images, theming, and UX rules |
| `writing-guidelines` | Review docs and prose against the Vercel writing handbook |
| `react-native-skills` | React Native and Expo performance, layout, animation, and architecture guidance |
| `react-view-transitions` | React View Transition API and Next.js page transition patterns |
| `composition-patterns` | React component composition patterns and avoiding boolean prop proliferation |
| `vercel-optimize` | Audit a deployed Vercel project for cost, performance, caching, and function usage |
| `deploy-to-vercel` | Deploy an application to Vercel and return a preview/production URL |
| `vercel-cli-with-tokens` | Operate the Vercel CLI with token-based, non-interactive authentication |

## Superpowers Marketplace

- Marketplace: `superpowers-marketplace`
- Upstream: [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace)
- Main plugin: `superpowers` (core workflow skills)
- Other plugins: `superpowers-chrome`, `elements-of-style`, `episodic-memory`, `superpowers-lab`, `superpowers-developing-for-claude-code`, `claude-session-driver`, `private-journal-mcp`, `double-shot-latte`

```text
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

Main core skills:

| Skill | Purpose |
| --- | --- |
| `brainstorming` | Explore requirements and approach before creative or implementation work |
| `writing-plans` | Write an implementation plan for multi-step work before touching code |
| `executing-plans` | Execute a plan task by task in the current session |
| `subagent-driven-development` | Execute a plan with fresh implementer subagents and task reviews |
| `test-driven-development` | Test-driven development workflow before implementation |
| `systematic-debugging` | Root-cause debugging process for bugs and failing tests |
| `requesting-code-review` / `receiving-code-review` | Request and process code review rigorously |
| `dispatching-parallel-agents` | Split independent tasks across parallel agents |
| `using-git-worktrees` | Create isolated git worktrees for feature work |
| `verification-before-completion` | Require verification evidence before claiming work is complete |
| `writing-skills` | Create, edit, and test agent skills |

Other plugins in the marketplace:

- `elements-of-style`: `writing-clearly-and-concisely`
- `superpowers-chrome`: Chrome DevTools Protocol `browsing` skill
- `superpowers-developing-for-claude-code`: Claude Code plugin/skill/MCP development references
- `superpowers-lab`: experimental workflow skills
- `private-journal-mcp`, `episodic-memory`, `claude-session-driver`, `double-shot-latte`: optional memory, session, and workflow tools

## How to install in a repository

Claude Code plugin marketplaces are for registering and installing plugins in a user's Claude Code environment. When a repository needs to pin and share a skill in Git for multiple agents, install it into the repository instead:

```bash
npx skills add <owner>/<repo> --agent claude-code --agent opencode -y
```

For example, the HashiCorp baseline skill:

```bash
npx skills add hashicorp/agent-skills/plugins/terraform/skills/terraform-style-guide \
  --agent claude-code --agent opencode -y
```

Repository placement rules:

- **`.agents/skills/<name>/` is the single source of truth.** Commit the installed files.
- **`.claude/skills/<name>` is a symlink into `.agents/skills/<name>/`.** Do not keep a second copy; a copied directory drifts silently between agents.
- Commit `skills-lock.json` so the upstream commit and content hash are pinned. Do not add `.agents/skills/` or `.claude/skills/` to `.gitignore`.
- Do not edit installed upstream skill files locally. Put repository-specific rules in the repository's own `AGENTS.md`, `CLAUDE.md`, or docs.
- Review the skill contents and license before installing. Installed skills run with the agent's permissions.
- Update pinned skills deliberately (`npx skills check`, `npx skills update <skill> -y`), then review the diff and commit with a Conventional Commit such as `chore(skills): bump <skill>`.
