# Collaboration

How agents work together. Agents never pass conversation history to each other. They
communicate only through artifacts saved in `{work}` (see `core/output-contracts.md`).

## The orchestrator role

The orchestrator is whichever session receives the user's request (the main Claude Code
session, the Cursor agent, a ChatGPT conversation, a GitHub Agentic Workflow, or a custom
API controller). It is a role, not an agent file. It:

1. Routes the request using `core/registry.md`.
2. Checks each selected agent's `depends_on` and `inputs.required` against what already
   exists in `{work}`. Existing, relevant artifacts are reused, not regenerated.
3. Orders agents into stages: an agent runs only after its required artifacts exist.
4. Runs agents in the same stage in parallel when the runtime supports it, otherwise
   sequentially. Results must be identical either way.
5. Hands each agent only: its agent file, its declared skills and standards, the site
   context it declares, and the paths of its input artifacts.
6. Stops at approval gates (`standards/security-and-approvals.md`).
7. Summarizes results for the user with links to the saved artifacts.

The project-manager agent is not the orchestrator. It is a planning agent that turns
saved outputs into a prioritized backlog.

## Dependency graph

Solid arrows are required inputs. Dotted arrows are optional inputs.

```mermaid
flowchart LR
  SA[seo-analyst] --> CS[content-strategist]
  CA[competitor-analyst] --> CS
  CS --> CW[content-writer]
  CW --> CE[content-evaluator]
  SA -.-> CO[content-optimizer]
  CA -.-> CO
  CO --> CE
  SA -.-> PM[project-manager]
  STA[seo-technical-analyst] -.-> PM
  CA -.-> PM
  CS -.-> PM
  AIA[ad-intel-analyst] -.-> PM
  SA -.-> RA[reporting-agent]
  CE -.-> RA
  SETUP[setup-agent] --> ALL((every other agent))
```

| Agent | Requires (artifact from) | Optional inputs from |
|---|---|---|
| setup-agent | none | none |
| seo-analyst | none (performance data or user export) | none |
| seo-technical-analyst | none (target URL or domain) | none |
| competitor-analyst | none (target query) | seo-analyst |
| ad-intel-analyst | none (advertiser list from site profile) | its own previous report |
| content-strategist | at least one of seo-analyst, competitor-analyst | none |
| content-writer | content-strategist | competitor-analyst |
| content-optimizer | existing page content, plus a brief or analysis | seo-analyst, competitor-analyst |
| content-evaluator | content-writer or content-optimizer | content-strategist, competitor-analyst |
| project-manager | at least one other agent's output | all |
| reporting-agent | none (performance data) | seo-analyst, all `{work}` artifacts for activity reporting |

Every SEO agent also requires the active site to have passed setup (setup-agent).
Codebase-aware agents also require website-setup-agent discovery files, unless the
current task is discovery itself.

## Codebase implementation stages

| Stage | Agents | Gate to next stage |
|---|---|---|
| 1. Discovery | website-setup-agent, only if inventory is missing or stale | Discovery files saved |
| 2. Analysis | landing-page-seo-agent, blog-seo-agent, seo-technical-analyst, keyword-research-agent, competitor-analyst as the task requires | Analysis artifacts saved |
| 3. Plan | project-manager | Approved implementation plan saved |
| 4. Implementation | matching implementation agents, sequential when they share files | Change log saved |
| 5. Verification | code-verification-agent, seo-verification-agent, build-test-verification-agent, conflict-resolution-agent | All required verdicts are pass |
| 6. Delivery | orchestrator | Pull request from the current branch into the base branch |

If verification fails, return the issue to the relevant implementation agent, correct it,
and rerun the failed verification steps. Stop after 2 correction cycles and report the
unresolved items. Do not open a pull request that claims successful verification when a
required check failed.

## Parallel stages

Independent agents that can run at the same time:

| Stage | Agents | Why they are independent |
|---|---|---|
| Discovery | seo-analyst, seo-technical-analyst, competitor-analyst, ad-intel-analyst | None reads another's output |
| Strategy | content-strategist | Needs discovery outputs |
| Production | content-writer (new pages), content-optimizer (existing pages) | Different pages, different inputs |
| Validation | content-evaluator (one run per draft) | Needs production output |
| Planning and reporting | project-manager, reporting-agent | Read everything above, write separate files |

## Handoff rules

- An agent reads upstream artifacts by path. It does not re-run upstream analysis (RULE 5).
- If an upstream artifact is stale or missing, the agent says so and the orchestrator
  decides whether to re-run the upstream agent. Agents do not silently redo work.
- Escalation paths that exist in agent files:
  - reporting-agent escalates deep investigation to seo-analyst.
  - content-evaluator routes blocking issues back to the producing agent or the user,
    and does not rewrite content unless asked.
  - Analysts flag config changes (for example a missing competitor) to the user, and only
    setup-agent edits `{site}` config.
