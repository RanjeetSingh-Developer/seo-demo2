# Growth Ops Agents

An AI-powered SEO operations framework. Specialized agents analyze, prioritize, optimize, implement, validate, and report on SEO for one or more websites. Claude Code is the primary interactive runtime; the framework itself is provider-independent (see `providers/`).

This folder is reusable. Copy `Seo Agent/` into another website repository, add a `sites/<site-id>/` configuration, and set `default_site` in `sites/README.md`. Do not hardcode a website stack in agents or workflows.

## What it does

- Discovers a website repository: stack, pages, content sources, and current SEO implementation
- Analyzes landing pages, blogs, keywords, competitors, and technical SEO from source files
- Uses live URLs for competitor research and for the site itself after it is deployed
- Implements SEO changes in source after an implementation task starts
- Verifies code, SEO, build/test, and git scope before a pull request
- Generates recurring reports and a prioritized execution backlog

## Architecture

```
AGENTS.md        -> provider-neutral entry point
CLAUDE.md        -> Claude Code entry point (imports AGENTS.md)
core/            -> rules, loading protocol, registry, collaboration, output contracts
agents/          -> specialized agents, each owns one responsibility
skills/          -> reusable methods
standards/       -> data integrity, writing, security and approvals
workflows/       -> multi-agent procedures
integrations/    -> capability-to-tool mapping, n8n scheduling pattern
providers/       -> Claude Code, Cursor, ChatGPT, GitHub Agentic Workflows, custom API notes
templates/site/  -> blank site config used by setup
sites/<site-id>/ -> one website's config plus its work/ outputs
.claude/commands -> Claude Code slash commands (/setup)
```

## Setup

```
/setup <site-id>
```

For a repository-backed site, also run website setup. That discovers source facts and stores them in `sites/<site-id>/`. Outside Claude Code, ask the agent to "run website setup for <site-id>".

## Two execution modes

1. First-time setup: discover the repository, write site configuration, and produce an initial audit. Do not change application source unless an implementation task is requested.
2. Regular automation: load the saved site configuration, run only the agents the task needs, implement the safe items from the plan, verify them, and open or update a pull request into the checked-out base branch. GitHub Agentic Workflows commits those edits on a local feature branch and publishes that branch through a pull request.

## Reuse on another site

1. Copy this folder into the other repository.
2. Create `sites/<new-site-id>/` from `templates/site/`.
3. Fill the config files, including `repository-profile.md`.
4. Set `default_site` in `sites/README.md`.
5. Keep GitHub workflow prompts pointed at this folder and the chosen site id.
6. Follow `SETUP_GUIDE.md` for GitHub secrets, permissions, workflow files, and compilation.

## Quick start

After setup:

```
"Run a codebase SEO audit"
"Audit technical SEO from source"
"Research keywords for this site"
"Analyze competitors for [keyword]"
"Implement SEO changes"
"Run the weekly SEO automation"
"Generate a weekly SEO report"
```

## Tools this system works with

All optional. Everything works with built-in web search and repository files by default.

| Tool | Cost | What it adds |
|---|---|---|
| Google Search Console | Free | Ranking and click data after the site is live |
| DataForSEO | Pay-per-call | Keyword and SERP data |
| GA4 | Free | Traffic and conversion data |
| Firecrawl / Apify | Low cost | Competitor page scraping |
| Airtable / Google Sheets | Free tier | Project tracking |

## Delivery

Implementation changes are delivered through a pull request. The SEO team reviews the pull request, merges into the base branch, and deploys manually. See `SETUP_GUIDE.md` to reuse this folder in another repository.
