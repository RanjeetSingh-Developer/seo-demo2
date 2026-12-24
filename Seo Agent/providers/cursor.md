# Provider: Cursor

Status: documented, not tested.

## Entry point

This copy of the framework lives in `Seo Agent/`. Start at `Seo Agent/AGENTS.md`.
Cursor may also apply `Seo Agent/CLAUDE.md`. Either path leads to `core/framework-rules.md`
and `core/loading-protocol.md`. Cursor may not resolve the `@AGENTS.md` import inside
`CLAUDE.md`; that file tells the agent to read `AGENTS.md` directly if the import did not load.

## Mapping

| Framework concept | Cursor mechanism |
|---|---|
| Orchestrator role | The Cursor agent chat |
| Parallel stage | Cursor subagents if available in your plan and version; otherwise run the stage sequentially |
| `web-search`, `web-fetch` | Cursor's built-in web tools |
| Data connectors | MCP servers in `.cursor/mcp.json` or Cursor settings |
| `file-read`, `file-write` | Built-in file tools |

## Setup command

There is no `/setup` adapter for Cursor yet. Ask the agent to "run site setup for <domain>";
the routing table sends that to `workflows/site-setup.md`. If you want a slash command,
add a Cursor command file that points to `workflows/site-setup.md`, the same way
`.claude/commands/setup.md` does. Do not copy the workflow content into it.

## Things to verify before relying on Cursor

- That `AGENTS.md` is picked up automatically in your Cursor version.
- That MCP connectors are visible to the agent before toggling them `on` in a site's `data-sources.md`.
