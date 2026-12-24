---
description: Competitor and SERP analysis for a requested query, compared with this site's source content.
intent: Show the SEO team how competing pages satisfy a query and where this site's source content can improve.
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
strict: true
timeout-minutes: 30
imports:
  - shared/seo-engine.md
  - shared/seo-agent-runtime.md
  - shared/seo-research-runtime.md
safe-outputs:
  threat-detection: false
  create-issue:
    title-prefix: "[SEO Competitors] "
    max: 1
---

# Competitor Analysis

Read the active site inventory so this website is compared from source. Run
`competitor-analyst` for the requested query. If no query was provided, use the
highest-priority theme in the site SEO strategy.

Do not modify application source. Create one issue with the SEO brief and source-based
gaps. If search tools are unavailable, continue with repository analysis and state that
live competitor research was unavailable. Do not invent competitor findings.
If setup is incomplete and cannot be completed from repository evidence, `report_incomplete`.
