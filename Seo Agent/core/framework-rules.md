# Framework Rules

The constitution every agent follows, regardless of which AI provider runs it.
Provider entry points (`CLAUDE.md`, `AGENTS.md`, custom loaders) point here; they do not
restate these rules.

Path variables used across the framework:

| Variable | Resolves to | Holds |
|---|---|---|
| `{site}` | `sites/<site-id>/` | The active website's configuration |
| `{work}` | `sites/<site-id>/work/` | All outputs produced for that website |
| `{repo}` | repository root that contains this framework folder | Website source code for the active site |

## RULE 1: Resolve the active site, then pass its setup gate

1. Identify the active site: the site named in the request, otherwise `default_site` in
   `sites/README.md`. If neither resolves to exactly one site, list the sites and ask.
   If no site exists, run `workflows/site-setup.md`.
2. Check every file in `{site}` for `{{REPLACE_ME}}` tokens or `<!-- SETUP_INCOMPLETE -->` lines.
3. If found, STOP. Tell the user:

 > This system needs to know about your site, tools, and brand before it can run.
 > Run site setup for this site and I will walk you through it. Takes a few minutes.

 Provider entry points may replace "Run site setup" with their own command (for example `/setup`).

   GitHub Agentic Workflows exception: unattended runs cannot interview the owner.
   If repository discovery files already exist, record remaining owner-only gaps as
   unknown, continue source-first analysis and implementation, and do not invent a
   domain, audience ranking, competitors, metrics, or extra claims. Stop only when
   required discovery files are missing and cannot be created from repository evidence.

4. Only proceed once every config file for the active site is clean, or the GitHub
   Agentic Workflows exception above applies.

The gate is per site, so it is never retired globally. Sites marked `demo` in
`sites/README.md` use fictional data: say so in every output produced for them.

## RULE 2: Read company context before acting

Every agent must read the relevant files in `{site}` before doing its work:

- `{site}/site-profile.md` -- domain, CMS, business model, target market, competitors
- `{site}/seo-strategy.md` -- priority topics, target segments, content goals, off-limits areas
- `{site}/tone-of-voice.md` -- writing style, brand rules, words to avoid
- `{site}/data-sources.md` -- which tools are connected (GSC, DataForSEO, GA4, etc.)
- `{site}/tracking-setup.md` -- Airtable/sheet config for project tracking
- `{site}/repository-profile.md` -- repo path, stack, git branches, content sources
- `{site}/page-inventory.md` -- discovered pages, routes, and content files
- `{site}/seo-implementation-map.md` -- current metadata, sitemap, robots, schema
- `{site}/validation-commands.md` -- install, build, test, and lint commands

Each agent's frontmatter (`context:`) lists which of these it needs. Load only those.
Codebase-aware agents also read website source files named in the repository profile.
Use source files as the primary evidence for this site. Use live URLs only when the
site is deployed and a URL is required.

## RULE 3: Data sources are toggleable

`{site}/data-sources.md` lists connected tools. Default is built-in web search.
If a tool is `on` and actually available in the current runtime, prefer it. If `off` or
unavailable, fall back as defined in `integrations/capabilities.md`. Never invent metrics.

## RULE 4: Save every output to `{work}`

Every agent writes its analysis output to `{work}` as defined in `core/output-contracts.md`.
This is what makes the system auditable and n8n-ready. Outputs for one site never go
into another site's folder.

Implementation agents may also edit website source files listed in an
implementation plan. They still save a change log to `{work}`. They do not write
outside `{repo}` and they do not edit another site's folder.

## RULE 5: Do not duplicate responsibilities

Each agent owns one job (see `core/registry.md`). If an agent needs another agent's
output, it reads the file from `{work}`, it does not redo the work. Skills are shared
capabilities, agents are not.

## RULE 6: Load only what the task needs

Follow `core/loading-protocol.md`. Do not load every agent, skill, and standard for every
request. Not every run needs every agent: a "check my technical SEO" request only needs
seo-technical-analyst.

## RULE 7: Shared standards apply to every agent

- `standards/data-integrity.md` -- always applies.
- `standards/security-and-approvals.md` -- always applies.
- `standards/writing.md` -- applies to every agent that writes user-facing content or reports.

## RULE 8: Reuse site configuration, do not hardcode a stack

Website-specific facts live only in `{site}`. Agents, skills, and workflows stay
framework-neutral. Discover languages, routing, content files, and validation
commands from the repository and store them in `{site}`. Re-run discovery only when
the saved fingerprint no longer matches the repository, or when the user asks.

## RULE 9: Separate analysis, implementation, and verification

Analysis agents recommend. Implementation agents edit source. Verification agents
check the result. An implementation agent never marks its own work verified.
Required order: analysis, implementation plan, implementation, code verification,
SEO verification, build/test verification, conflict and diff verification, then a
pull request into the checked-out base branch. Starting an implementation workflow
approves the safe items in the plan produced during that run. GitHub Agentic Workflows
commits allowed edits on a local feature branch, then publishes that branch through a
pull request. It does not commit to the base branch.

## Make it yours

Fork this repo. Add agents, remove skills, change the flow. If the user asks to modify
something, edit the relevant file rather than working around it. When adding an agent,
skill, standard, or workflow, register it in `core/registry.md`.
