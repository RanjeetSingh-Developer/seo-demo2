# Workflow: Content Production

Take a target query from SERP research to a publish-ready draft.

## Steps

| Step | Agent | Reads | Writes |
|---|---|---|---|
| 1 | competitor-analyst | Target query, `{site}/site-profile.md` | `{work}/seo-briefs/`, `{work}/scraped-content/` |
| 2 | content-strategist | SEO brief from step 1 (and any `{work}/seo-analysis/`) | `{work}/content-briefs/` |
| 3 | content-writer | Content brief from step 2, `{site}/tone-of-voice.md` | `{work}/drafts/` |
| 4 | content-evaluator | Draft from step 3, brief from step 2 | `{work}/evaluations/` |

Skip step 1 if a current SEO brief for the query already exists in `{work}/seo-briefs/`.
Skip steps 1 and 2 if the user supplies a content brief.

## Exit criteria

- The evaluation verdict is "ready to publish", or the user has the list of blocking items.
- Every `[NEEDS SOURCE]` marker in the draft is either resolved with a verified fact or
  listed as a blocker in the evaluation.
- Publishing is a human action (`standards/security-and-approvals.md`).

## Variant: refresh an existing page

Replace step 3 with content-optimizer, reading the live page and any SEO brief or
seo-analyst output for that URL. Step 4 is unchanged.
