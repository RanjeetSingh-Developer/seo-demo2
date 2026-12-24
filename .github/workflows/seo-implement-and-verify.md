---
description: Analyze the repository, implement safe SEO source changes, verify them, and open a review pull request.
intent: Apply evidence-based SEO source changes and submit them for human review through a pull request.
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
    title-prefix: "[SEO Implement] "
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
    required-title-prefix: "[SEO Implement]"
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
    title-prefix: "[SEO Implement] "
    max: 1
---

# SEO Implementation and Verification

Run analysis if needed, write an implementation plan under the active site `work/`
folder, then run `Seo Agent/workflows/seo-implementation.md`.

Starting this workflow is approval to implement the safe items in the plan written
during this run. The current branch may be the default branch. If it is, create a local
feature branch, commit the allowed files, and open the draft pull request from that
branch. Never commit or push directly to the default branch.

Open or update one draft pull request only after required verification passes.
Never merge. Never deploy.

If verification still fails after 2 retries, `report_incomplete`.
