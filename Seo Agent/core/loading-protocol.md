# Loading Protocol

A predictable, provider-neutral order for loading instructions. Any runtime (Claude Code,
Cursor, ChatGPT, a custom API loader) follows the same sequence. The goal is to load the
minimum set of files a task needs.

## Sequence

| Step | Action | Files |
|---|---|---|
| 1 | Read the provider entry point | `CLAUDE.md`, `AGENTS.md`, or the custom system prompt |
| 2 | Read global framework instructions | `core/framework-rules.md` |
| 3 | Identify the active website | `sites/README.md` |
| 4 | Pass the setup gate for that site | `{site}/*.md` (token scan only). Codebase setup may create repository config first. GitHub Agentic Workflows follow the unattended exception in `core/framework-rules.md` Rule 1. |
| 5 | Understand the task and route it | `core/registry.md` (routing table) |
| 6 | Identify responsible agents and their order | `core/registry.md`, `core/collaboration.md` if more than one agent |
| 7 | Load only those agents | `agents/<agent-id>.md` |
| 8 | Load each agent's declared skills and standards | `skills/<skill>/SKILL.md`, `standards/<standard>.md` |
| 9 | Load the workflow, if the task matches one | `workflows/<workflow>.md` |
| 10 | Register only the capabilities the agents declare | `integrations/capabilities.md`, `{site}/data-sources.md` |
| 11 | Load the site context each agent declares | `{site}/<file>.md` from the agent's `context:` list |
| 12 | Execute, pass artifacts, save outputs | `core/output-contracts.md`, `{work}/`. Implementation tasks also edit planned source files in `{repo}`. |

Steps 1 to 6 are cheap (small index files). Steps 7 to 11 scale with the number of
agents actually selected, not with the size of the framework.

## Agent frontmatter is the loading manifest

Every file in `agents/` starts with YAML frontmatter. A loader reads it to decide what
else to load. The fields:

```yaml
id: content-writer             # matches the filename
group: content                 # see core/registry.md
purpose: one line
context: [tone-of-voice, seo-strategy]   # files to load from {site}
inputs:
  required: [...]              # must exist before the agent runs
  optional: [...]
depends_on: [content-strategist]         # agents that can supply required inputs;
                                         # inputs.required says whether one or all are needed
collaborators: [content-evaluator]       # agents that usually run next or alongside
skills: [seo-content-writing]            # skills/<id>/SKILL.md
standards: [writing]                     # standards/<id>.md (data-integrity and
                                         # security-and-approvals are always loaded)
capabilities:
  required: [file-write]                 # integrations/capabilities.md ids
  preferred: [web-search]
outputs: ["{work}/drafts/"]
success_criteria: [...]
```

The Markdown body below the frontmatter holds the execution instructions. Providers that
ignore frontmatter still get correct behavior from the body; providers that parse it get
precise loading.

## Skills

Skills use the `SKILL.md` convention: YAML frontmatter with `name` and `description`,
then instructions. Load a skill when an active agent lists it, or when the user asks for
that capability directly.

## Handling missing pieces

- Required input artifact missing: run the upstream agent named in `depends_on`, or ask
  the user for the input. Never fabricate it.
- Required capability unavailable: use the fallback in `integrations/capabilities.md`.
  If there is no fallback, stop and tell the user what is missing.
- Skill or standard file missing: report it as a framework error. Do not improvise its content.
