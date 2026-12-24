# Workflow: Full Analysis

The default end-to-end run when the user asks for a full SEO analysis of the active site.

## Default order

1. seo-analyst
2. seo-technical-analyst
3. competitor-analyst
4. content-strategist
5. project-manager
6. content-writer (if new content needed)
7. content-optimizer (if refresh needed)
8. content-evaluator (before publishing)
9. reporting-agent (summary)

Not every run needs every agent. Use judgment. A "check my technical SEO" request only
needs seo-technical-analyst (see the routing table in `core/registry.md`).

## Stages (for runtimes that support parallel agents)

The order above respects every dependency. Where the runtime can run agents in parallel,
group them as follows. Each stage starts only when the previous stage's required
artifacts exist in `{work}`.

| Stage | Agents | Gate to next stage |
|---|---|---|
| 1. Discovery | seo-analyst, seo-technical-analyst, competitor-analyst | Their outputs saved |
| 2. Strategy | content-strategist | Content briefs saved |
| 3. Planning | project-manager | Prioritized plan saved. Show the user the top items. |
| 4. Production | content-writer and/or content-optimizer, only for items the user approves from the plan | Drafts saved |
| 5. Validation | content-evaluator, one run per draft | Evaluations saved |
| 6. Summary | reporting-agent | Report saved |

ad-intel-analyst is not part of the default run. Add it to stage 1 when the user asks
for paid-channel context.

## Stop conditions

- Active site fails the setup gate (`core/framework-rules.md`, RULE 1).
- A required capability has no fallback (`integrations/capabilities.md`).
- An approval gate is reached (`standards/security-and-approvals.md`).
