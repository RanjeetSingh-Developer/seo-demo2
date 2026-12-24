---
description: Keyword research and page mapping from the saved site inventory.
intent: Give the SEO team a keyword-to-page map grounded in repository content and current search intent, without changing source files.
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
    title-prefix: "[SEO Keywords] "
    max: 1
---

# Keyword Research

Load the active site inventory, then run `keyword-research-agent`. Use competitor
research only when needed to judge intent. Do not invent search volume or difficulty.
Do not modify application source.

Create one issue with the keyword map, cannibalization risks, and recommended pages.
If search tools are unavailable, continue with repository-based mapping and state that
search volume, difficulty, and live SERP evidence were unavailable.
If setup is incomplete and cannot be completed from repository evidence, `report_incomplete`.
