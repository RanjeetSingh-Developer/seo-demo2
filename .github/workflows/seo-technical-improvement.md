---
description: Analyze technical SEO from source, implement safe fixes, verify them, and open a review pull request.
intent: Correct technical SEO issues in repository source through a reviewed pull request on an automation branch.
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
    title-prefix: "[SEO Technical] "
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
    required-title-prefix: "[SEO Technical]"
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
    title-prefix: "[SEO Technical] "
    max: 1
---

# Technical SEO Improvement

Run technical analysis from source, write a plan under the active site `work/` folder,
implement the safe technical fixes from that plan, verify, and open or update a draft
pull request.

The current branch may be the default branch. If it is, create a local feature branch,
commit the allowed files, and open the draft pull request from that branch. Never commit
or push directly to the default branch. Starting this workflow approves implementation of
the safe items in the plan written during this run.

If an open `[SEO Technical]` pull request already exists, check out that pull request
branch, commit the new verified changes, and push with `push-to-pull-request-branch` when
the safe-output target allows it. Otherwise open one draft pull request. Never merge.
Never deploy.

If verification still fails after 2 retries, `report_incomplete`.
