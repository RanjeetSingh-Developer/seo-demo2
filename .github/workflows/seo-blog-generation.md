---
description: Analyze blog architecture from source and implement safe blog SEO changes when the repository supports them.
intent: Improve or add blog SEO only when the repository architecture supports it, then submit a reviewed pull request.
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
timeout-minutes: 45
imports:
  - shared/seo-engine.md
  - shared/seo-agent-runtime.md
  - shared/seo-implementation-runtime.md
safe-outputs:
  threat-detection: false
  create-pull-request:
    title-prefix: "[SEO Blog] "
    draft: true
    max: 1
    if-no-changes: error
    allowed-files:
      - "src/**"
      - "public/**"
      - "app/**"
      - "pages/**"
      - "Pages/**"
      - "components/**"
      - "content/**"
      - "blog/**"
      - "docs/**"
      - "assets/**"
      - "static/**"
      - "lib/**"
      - "layouts/**"
      - "templates/**"
      - "views/**"
      - "Views/**"
      - "resources/**"
      - "wwwroot/**"
      - "Controllers/**"
      - "controllers/**"
      - "Areas/**"
      - "areas/**"
      - "**/wwwroot/**"
      - "**/Views/**"
      - "**/views/**"
      - "**/Controllers/**"
      - "**/controllers/**"
      - "**/Pages/**"
      - "**/pages/**"
      - "**/Areas/**"
      - "**/areas/**"
      - "**/*.html"
      - "**/*.cshtml"
      - "**/*.cshtml.cs"
      - "**/*.razor"
      - "**/*Controller.cs"
      - "**/Program.cs"
      - "**/Startup.cs"
      - "**/web.config"
      - "**/robots.txt"
      - "**/sitemap.xml"
      - "**/sitemap*.xml"
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Blog]"
    max: 1
    allowed-files:
      - "src/**"
      - "public/**"
      - "app/**"
      - "pages/**"
      - "Pages/**"
      - "components/**"
      - "content/**"
      - "blog/**"
      - "docs/**"
      - "assets/**"
      - "static/**"
      - "lib/**"
      - "layouts/**"
      - "templates/**"
      - "views/**"
      - "Views/**"
      - "resources/**"
      - "wwwroot/**"
      - "Controllers/**"
      - "controllers/**"
      - "Areas/**"
      - "areas/**"
      - "**/wwwroot/**"
      - "**/Views/**"
      - "**/views/**"
      - "**/Controllers/**"
      - "**/controllers/**"
      - "**/Pages/**"
      - "**/pages/**"
      - "**/Areas/**"
      - "**/areas/**"
      - "**/*.html"
      - "**/*.cshtml"
      - "**/*.cshtml.cs"
      - "**/*.razor"
      - "**/*Controller.cs"
      - "**/Program.cs"
      - "**/Startup.cs"
      - "**/web.config"
      - "**/robots.txt"
      - "**/sitemap.xml"
      - "**/sitemap*.xml"
      - "Seo Agent/sites/**"
  create-issue:
    title-prefix: "[SEO Blog] "
    max: 1
---

# Blog Generation

The current branch may be the default branch. If it is, create a local feature branch,
commit the allowed files, and open the draft pull request from that branch. Never commit
or push directly to the default branch. Starting this workflow approves implementation of
the safe blog items in the plan written during this run.

Run `blog-seo-agent` first. If the inventory shows no blog architecture, do not invent
one. Create an issue describing the gap and `noop` unless the plan from this run
explicitly adds blog structure that the existing stack can support without a new
application architecture.

If blog work is in scope, follow the implementation and verification workflow, then
open or update a draft pull request. Never merge. Never deploy.

If verification still fails after 2 retries, `report_incomplete`.
