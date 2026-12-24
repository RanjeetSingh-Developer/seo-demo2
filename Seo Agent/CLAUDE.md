# CLAUDE.md

Claude Code entry point. All generic framework instructions live in `AGENTS.md` and the
files it references. This file only adds what is specific to Claude Code.

@AGENTS.md

If the import above did not load, read `AGENTS.md` now and follow it before doing anything else.

## Claude Code specifics

- **Setup command**: `/setup [site-id]` is defined in `.claude/commands/setup.md` and runs
  `workflows/site-setup.md`. When the setup gate blocks a site, tell the user to type
  `/setup <site-id>`.
- **Parallel agents**: when `core/collaboration.md` puts several agents in the same stage,
  you may run them as parallel subagents with the Task tool. Give each subagent only: the
  agent file path, the active site id, and the input artifact paths. Do not pass this
  conversation's history.
- **Connectors**: Google Search Console, GA4, DataForSEO, Firecrawl, and Apify are reached
  through MCP servers configured in Claude Code. Use one only if it is `on` in
  `{site}/data-sources.md` AND its tools are present in this session. Capability mapping:
  `integrations/capabilities.md`.
- **Built-in tools**: web search and web fetch map to the `web-search` and `web-fetch`
  capabilities.

More detail, including what is not Claude-specific: `providers/claude-code.md`.


