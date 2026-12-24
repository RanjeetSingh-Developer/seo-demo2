# Capabilities and Integrations

Agents declare capabilities (what they need). This file maps each capability to the
tools that can provide it and to the fallback when none is connected. Swapping a tool,
or an AI provider, changes this mapping, not the agents.

Per-site on/off toggles live in `{site}/data-sources.md` and `{site}/tracking-setup.md`.
A capability is available only if its tool is toggled `on` for the site AND actually
connected in the current runtime. Never claim a tool is available because a toggle says `on`.

## Capability catalog

| Capability id | What it provides | Tools (toggle key) | Fallback when unavailable |
|---|---|---|---|
| `web-search` | Live SERP results and general research | Built-in search of the runtime | None. Tell the user search is unavailable. |
| `web-fetch` | Read a public URL | Built-in fetch of the runtime | Ask the user to paste the page content. |
| `search-performance` | Clicks, impressions, CTR, position by page and query | Google Search Console (`google-search-console`) | User-provided GSC export (CSV). Otherwise report the gap. |
| `web-analytics` | Sessions, engagement, conversions | GA4 (`ga4`) | User-provided GA4 export. Otherwise report the gap. |
| `keyword-serp-data` | Search volume, keyword difficulty, structured SERP data | DataForSEO (`dataforseo`) | `web-search`. State that volume and difficulty metrics are unavailable. |
| `page-scraping` | Full-page extraction of competitor or own pages | Firecrawl (`firecrawl`), Apify (`apify`) | `web-fetch` |
| `ad-library-data` | Competitor ads from Meta and LinkedIn Ad Libraries | Apify (`apify`) | `web-search` plus `web-fetch` of the public ad libraries |
| `project-tracking` | Push backlog records to a tracker | Airtable, Google Sheets, Notion (`tracking_tool` in `tracking-setup.md`) | `local-files-only`: records stay in `{work}/project-plans/` |
| `file-read` | Read framework, site config, and `{work}` artifacts | Workspace filesystem | Provider-dependent, see `providers/` |
| `file-write` | Save artifacts to `{work}` | Workspace filesystem | Return the artifact in chat and tell the user where to save it |
| `repo-read` | Read website source, routes, metadata, and build files | Workspace filesystem | Ask the user for the relevant source excerpts. |
| `repo-write` | Edit planned website source files | Workspace filesystem | Stop and return a patch the user can apply. |
| `git-ops` | Inspect branch, status, diff, and open pull requests | Git CLI / GitHub read tools | Stop and report that git state could not be verified. |
| `build-test` | Run discovered install, build, test, and lint commands | Project package manager and scripts | Report which commands are missing. Do not invent results. |

Not yet defined because no agent uses it: Core Web Vitals field data APIs, rank tracking,
backlink data. Add a row here before an agent declares one of these.

## Agent to capability map

| Agent | Required | Preferred (falls back if unavailable) |
|---|---|---|
| seo-analyst | `file-write`, `search-performance` (or export) | `web-analytics`, `keyword-serp-data` |
| seo-technical-analyst | `file-write` | `repo-read`, `web-fetch`, `page-scraping`, `web-search` |
| competitor-analyst | `file-write`, `web-search`, `web-fetch` | `page-scraping`, `keyword-serp-data` |
| ad-intel-analyst | `file-write`, `web-search`, `web-fetch` | `ad-library-data` |
| content-strategist | `file-read`, `file-write`, `web-search` | `keyword-serp-data` |
| content-writer | `file-read`, `file-write` | `web-search` |
| content-optimizer | `file-read`, `file-write` | `repo-read`, `web-search`, `web-fetch`, `page-scraping`, `search-performance` |
| content-evaluator | `file-read`, `file-write`, `web-search` | `web-fetch` |
| project-manager | `file-read`, `file-write` | `project-tracking` |
| reporting-agent | `file-read`, `file-write`, `search-performance` (or export) | `web-analytics` |
| setup-agent | `file-read`, `file-write` | `web-fetch` (to read brand docs the user links) |
| website-setup-agent | `file-read`, `file-write`, `repo-read` | `web-fetch` |
| landing-page-seo-agent | `file-read`, `file-write`, `repo-read` | `web-search`, `web-fetch` |
| blog-seo-agent | `file-read`, `file-write`, `repo-read` | `web-search`, `web-fetch` |
| keyword-research-agent | `file-read`, `file-write` | `web-search`, `keyword-serp-data` |
| landing-page-implementation-agent | `file-read`, `file-write`, `repo-read`, `repo-write` | none |
| blog-implementation-agent | `file-read`, `file-write`, `repo-read`, `repo-write` | none |
| technical-seo-implementation-agent | `file-read`, `file-write`, `repo-read`, `repo-write` | none |
| general-seo-implementation-agent | `file-read`, `file-write`, `repo-read`, `repo-write` | none |
| code-verification-agent | `file-read`, `file-write`, `repo-read` | `git-ops` |
| seo-verification-agent | `file-read`, `file-write`, `repo-read` | none |
| build-test-verification-agent | `file-read`, `file-write`, `build-test` | none |
| conflict-resolution-agent | `file-read`, `file-write`, `git-ops` | none |

## Connecting a tool

1. Connect it in the runtime (an MCP server in Claude Code or Cursor, a function tool in a
   custom API loader). Keep credentials in the runtime's secret store, never in this repo.
2. Set its toggle to `on` in `{site}/data-sources.md`.
3. If it is a new tool, add it to the "Tools" column above. If it provides a new
   capability, add a row and declare the capability in the agents that need it.

## Scheduling

Scheduling is not a capability agents call. It is an external trigger around them.
See `integrations/n8n.md`.
