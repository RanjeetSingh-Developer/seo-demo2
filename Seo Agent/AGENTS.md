# AGENTS.md

Provider-neutral entry point for this repository. Any AI agent runtime (Claude Code via
`CLAUDE.md`, Cursor, ChatGPT, or a custom API loader) starts here.

## What this repository is

An AI-powered SEO operations framework. Specialized agents analyze, prioritize, optimize,
validate, implement, and report on SEO for one or more websites. The same folder can be
copied into another website repository. Site-specific facts live only in `sites/<site-id>/`.
When a live URL is unavailable, analyze and change the website source code.
Copying this folder into another repository is documented in `SETUP_GUIDE.md`.

Agents decide WHEN to act. Skills define HOW. Standards define the rules every output
follows. Workflows chain agents. Each website's configuration and outputs live in its own
folder under `sites/`.

## Paths

Every path in this framework (for example `core/registry.md` or `sites/<site-id>/`) is
relative to the folder that contains this `AGENTS.md`, not to the root of the project it
was copied into. Never write SEO analysis outputs outside this folder. Approved implementation agents may
edit website source files in the surrounding repository.

## Start of every task

1. Read `core/framework-rules.md`. It is the constitution and it always applies.
2. Follow `core/loading-protocol.md` to resolve the active site, route the task, and load
   only the agents, skills, standards, and workflow the task needs.

Do not load every file in the repository. The registry (`core/registry.md`) tells you
what exists and when to use it.

## Where things live

| Path | Contains | Company-specific? |
|---|---|---|
| `core/` | Rules, loading protocol, registry, collaboration, output contracts | No |
| `agents/` | One file per agent: frontmatter manifest plus execution instructions | No |
| `skills/` | Reusable methods (`<skill>/SKILL.md`) | No |
| `standards/` | Data integrity, writing, security and approvals | No |
| `workflows/` | Multi-agent procedures (setup, full analysis, content production, recurring reports) | No |
| `integrations/` | Capability-to-tool mapping, scheduling pattern | No |
| `providers/` | Notes and adapters for each AI provider | No |
| `templates/site/` | Blank site configuration used by setup | No |
| `sites/<site-id>/` | One website's configuration and its `work/` outputs | Yes |

## Provider notes

Provider-specific behavior is documented in `providers/`. Nothing in `core/`, `agents/`,
`skills/`, `standards/`, or `workflows/` depends on a specific AI provider.
