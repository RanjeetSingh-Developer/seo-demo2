---
description: Analyze landing pages from source, implement safe improvements, verify, and open a review pull request.
intent: Improve landing-page SEO in source through a reviewed pull request, without merging or deploying.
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
    title-prefix: "[SEO Landing] "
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
    required-title-prefix: "[SEO Landing]"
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
    title-prefix: "[SEO Landing] "
    max: 1
---

# Landing Page Optimization

The current branch may be the default branch. If it is, create a local feature branch,
commit the allowed files, and open the draft pull request from that branch. Never commit
or push directly to the default branch. Starting this workflow approves implementation of
the safe landing-page items in the plan written during this run.

1. Run landing page analysis from source.
2. Write an implementation plan under the active site `work/` folder.
3. Run `Seo Agent/workflows/seo-implementation.md` with the landing-page implementation agent.
4. Verify code, SEO, build/test, and git scope. Retry failed checks at most 2 times.
5. If an open `[SEO Landing]` pull request already exists, push to it when allowed.
   Otherwise open a draft pull request.

The pull request body must list changed files, SEO improvements, keywords, verification
results, and remaining issues. Never merge. Never deploy.

If verification still fails after retries, `report_incomplete`.
