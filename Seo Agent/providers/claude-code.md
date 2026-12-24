# Provider: Claude Code

Status: primary provider. The entry point and `/setup` command are wired for Claude Code.
The refactored structure has not yet been run end to end in a Claude Code session; do one
full `/setup` and one single-agent run after pulling these changes.

## Files that are Claude-specific

| File | Claude Code feature used |
|---|---|
| `CLAUDE.md` | Auto-loaded project memory; `@AGENTS.md` import syntax |
| `.claude/commands/setup.md` | Project slash command (`/setup`), `$ARGUMENTS`, `description` and `argument-hint` frontmatter |

Nothing else in the repository depends on Claude Code. Deleting these two files leaves a
working framework for other providers.

## How Claude Code maps to the framework

| Framework concept | Claude Code mechanism |
|---|---|
| Entry point | `CLAUDE.md`, which imports `AGENTS.md` |
| Orchestrator role (`core/collaboration.md`) | The main Claude Code session |
| Parallel stage | Task tool subagents, one per agent, given file paths rather than chat history |
| `web-search`, `web-fetch` | Built-in WebSearch and WebFetch tools |
| `search-performance`, `web-analytics`, `keyword-serp-data`, `page-scraping`, `ad-library-data` | MCP servers configured by the user (GSC, GA4, DataForSEO, Firecrawl, Apify) |
| `file-read`, `file-write` | Built-in file tools |

## Deliberate non-uses

- **Native skills auto-discovery**: Claude Code discovers skills in `.claude/skills/` or in
  plugins. This repo keeps skills in `skills/` so every provider can read them. Agents load
  skills by path from their frontmatter, so automatic skill matching is not needed. If you
  want it later, package the repo as a Claude Code plugin rather than copying skill files.
- **Native subagent definitions** (`.claude/agents/`): these need Claude-specific
  frontmatter and would duplicate agent prompts. Agents are run through the Task tool with
  the agent file path instead.

## Change from the original demo

The original `commands/setup.md` sat at the repository root. Claude Code only reads root
`commands/` when the repository is installed as a plugin, and there was no plugin manifest,
so `/setup` most likely did not register as a project command. It now lives in
`.claude/commands/`, the documented project command location.
