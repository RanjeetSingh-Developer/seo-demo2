# Registry

The single discovery index for the framework. Use it to route a request to the right
agents, then load only those files. Per-agent details (inputs, dependencies, skills,
capabilities, outputs) live in each agent's frontmatter, which is authoritative.

## Agents

| Agent | Group | Owns | File |
|---|---|---|---|
| seo-analyst | analytics | Finding opportunities in performance data (GSC, GA4, DataForSEO) | `agents/seo-analyst.md` |
| reporting-agent | analytics | Recurring performance reports: trends, wins, risks, next actions | `agents/reporting-agent.md` |
| seo-technical-analyst | technical | Crawl, index, render, performance, structured data, AI-search readiness audits | `agents/seo-technical-analyst.md` |
| competitor-analyst | research | Organic SERP analysis and SEO briefs | `agents/competitor-analyst.md` |
| ad-intel-analyst | research | Competitor paid creative (Meta and LinkedIn Ad Libraries) | `agents/ad-intel-analyst.md` |
| content-strategist | content | Deciding what to create, update, consolidate, or skip; content briefs | `agents/content-strategist.md` |
| content-writer | content | New articles and pages from content briefs | `agents/content-writer.md` |
| content-optimizer | content | Improving existing content, titles, and metas | `agents/content-optimizer.md` |
| content-evaluator | content | Pre-publish quality, fact, tone, and CTR gate | `agents/content-evaluator.md` |
| project-manager | planning | Prioritized backlog and execution plan from other agents' outputs | `agents/project-manager.md` |
| setup-agent | system | Creating and updating site configuration | `agents/setup-agent.md` |
| website-setup-agent | system | Discovering repository architecture, pages, and SEO implementation | `agents/website-setup-agent.md` |
| landing-page-seo-agent | analysis | Source-aware landing page SEO analysis | `agents/landing-page-seo-agent.md` |
| blog-seo-agent | analysis | Source-aware blog SEO analysis and content planning | `agents/blog-seo-agent.md` |
| keyword-research-agent | research | Keyword mapping, intent, and cannibalization checks | `agents/keyword-research-agent.md` |
| landing-page-implementation-agent | implementation | Applying landing page SEO changes in source | `agents/landing-page-implementation-agent.md` |
| blog-implementation-agent | implementation | Applying blog SEO changes in source | `agents/blog-implementation-agent.md` |
| technical-seo-implementation-agent | implementation | Applying technical SEO changes in source | `agents/technical-seo-implementation-agent.md` |
| general-seo-implementation-agent | implementation | Applying other SEO source changes | `agents/general-seo-implementation-agent.md` |
| code-verification-agent | verification | Checking source validity, scope, and conventions | `agents/code-verification-agent.md` |
| seo-verification-agent | verification | Checking implemented SEO requirements | `agents/seo-verification-agent.md` |
| build-test-verification-agent | verification | Running discovered install, build, test, and lint commands | `agents/build-test-verification-agent.md` |
| conflict-resolution-agent | verification | Checking branch, diff scope, and git conflicts | `agents/conflict-resolution-agent.md` |

Orchestration (routing, ordering, parallelism) is a role, not an agent. See `core/collaboration.md`.

## Routing table

Match the request to the smallest set of agents that answers it.

| Request looks like | Agents | Workflow |
|---|---|---|
| "Set up / onboard / update config for a site" | setup-agent | `workflows/site-setup.md` |
| "Discover / initialize this website repository" | website-setup-agent, setup-agent | `workflows/website-setup.md` |
| "Run a codebase SEO audit" | website-setup-agent if inventory is missing or stale, then landing-page-seo-agent, blog-seo-agent, seo-technical-analyst, keyword-research-agent | `workflows/codebase-seo-audit.md` |
| "Analyze landing page SEO from source" | landing-page-seo-agent | none |
| "Analyze blog SEO from source" | blog-seo-agent | none |
| "Research keywords for this site" | keyword-research-agent | none |
| "Implement SEO changes" | matching implementation agents, then verification agents | `workflows/seo-implementation.md` |
| "Run the weekly SEO automation" | website-setup-agent if needed, then analysis, research, implementation, and verification agents | `workflows/weekly-seo-automation.md` |
| "Run a full SEO analysis" | Multiple, chosen by judgment | `workflows/full-analysis.md` |
| "Find opportunities", "analyze my GSC data" | seo-analyst | none |
| "Audit technical SEO for [url]" | seo-technical-analyst | none |
| "Audit technical SEO from source" | seo-technical-analyst | none |
| "Analyze competitors for [keyword]" | competitor-analyst | none |
| "Track competitor ads" | ad-intel-analyst | `workflows/recurring-reports.md` |
| "Create a content brief for [topic]" | content-strategist (plus competitor-analyst if no brief inputs exist) | `workflows/content-production.md` |
| "Write an article on [topic]" | content-strategist, content-writer, content-evaluator | `workflows/content-production.md` |
| "Improve / refresh [url]", "fix CTR for [url]" | content-optimizer, then content-evaluator | none |
| "Review this draft before publishing" | content-evaluator | none |
| "What should we work on next?" | project-manager | none |
| "Generate a weekly SEO report" | reporting-agent | `workflows/recurring-reports.md` |

## Skills

| Skill | Used by | File |
|---|---|---|
| seo-data-analysis | seo-analyst | `skills/seo-data-analysis/SKILL.md` |
| seo-reporting | reporting-agent | `skills/seo-reporting/SKILL.md` |
| technical-seo | seo-technical-analyst | `skills/technical-seo/SKILL.md` |
| competitor-analysis | competitor-analyst | `skills/competitor-analysis/SKILL.md` |
| competitive-ad-analysis | ad-intel-analyst | `skills/competitive-ad-analysis/SKILL.md` |
| seo-content-strategy | content-strategist | `skills/seo-content-strategy/SKILL.md` |
| seo-content-writing | content-writer | `skills/seo-content-writing/SKILL.md` |
| aeo-geo-optimization | content-writer | `skills/aeo-geo-optimization/SKILL.md` |
| content-optimization | content-optimizer | `skills/content-optimization/SKILL.md` |
| ctr-optimization | content-optimizer, content-evaluator | `skills/ctr-optimization/SKILL.md` |
| seo-quality-check | content-evaluator | `skills/seo-quality-check/SKILL.md` |
| fact-check | content-evaluator | `skills/fact-check/SKILL.md` |
| project-management | project-manager | `skills/project-management/SKILL.md` |
| codebase-seo-discovery | website-setup-agent | `skills/codebase-seo-discovery/SKILL.md` |
| source-seo-analysis | landing-page-seo-agent, blog-seo-agent, seo-technical-analyst | `skills/source-seo-analysis/SKILL.md` |
| keyword-research | keyword-research-agent | `skills/keyword-research/SKILL.md` |
| seo-implementation | implementation agents | `skills/seo-implementation/SKILL.md` |
| seo-change-verification | verification agents | `skills/seo-change-verification/SKILL.md` |

## Standards

| Standard | Applies to | File |
|---|---|---|
| data-integrity | All agents (always loaded) | `standards/data-integrity.md` |
| security-and-approvals | All agents (always loaded) | `standards/security-and-approvals.md` |
| writing | Agents that write content or reports | `standards/writing.md` |

## Workflows

| Workflow | Purpose | File |
|---|---|---|
| site-setup | Onboard or update a website | `workflows/site-setup.md` |
| full-analysis | Default end-to-end run | `workflows/full-analysis.md` |
| content-production | Query to publish-ready draft | `workflows/content-production.md` |
| recurring-reports | Weekly reporting and ad intel, schedulable | `workflows/recurring-reports.md` |
| website-setup | First-time repository discovery plus site configuration | `workflows/website-setup.md` |
| codebase-seo-audit | Source-first SEO audit using saved site inventory | `workflows/codebase-seo-audit.md` |
| seo-implementation | Source changes, verification, and pull request | `workflows/seo-implementation.md` |
| weekly-seo-automation | Weekly analyze, research, implement, validate, and pull request | `workflows/weekly-seo-automation.md` |

## Capabilities and integrations

Capability ids and their tool mappings: `integrations/capabilities.md`.
Scheduling pattern: `integrations/n8n.md`.

## Sites

Site index and default site: `sites/README.md`. Template for new sites: `templates/site/`.
