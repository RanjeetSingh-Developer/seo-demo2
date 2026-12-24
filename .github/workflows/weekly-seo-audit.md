---
description: Weekly SEO automation that analyzes the repository, implements source improvements, validates them, and opens a review pull request.
intent: Run every Monday and on demand, apply evidence-based SEO changes in source, and submit one pull request without writing to the default branch.
on:
  workflow_dispatch:
  schedule: weekly on monday
  skip-if-match: 'is:pr is:open in:title "[SEO Weekly]"'
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
timeout-minutes: 60
imports:
  - shared/seo-engine.md
  - shared/seo-agent-runtime.md
  - shared/seo-implementation-runtime.md
checkout:
  fetch-depth: 0
safe-outputs:
  threat-detection: false
  create-pull-request:
    title-prefix: "[SEO Weekly] "
    draft: true
    max: 1
    expires: 21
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
  create-issue:
    title-prefix: "[SEO Weekly] "
    max: 1
---

# Weekly SEO Automation

Run `Seo Agent/workflows/weekly-seo-automation.md` for the active site.

This workflow implements source changes. A recommendations-only pull request is not success.

Required behavior:
- Check out and analyze the complete repository. Do not assume a framework.
- For ASP.NET Core MVC, inspect controllers, Razor views, shared layouts, Pages, Areas, and `wwwroot`. Edit the files that actually emit titles, metadata, headings, canonicals, robots, sitemap, and structured data.
- Use source files as the primary evidence. Use a live URL only when one is configured and reachable.
- Research SEO trends, query intent, and comparable pages when search tools work.
- If external research is unavailable, continue with repository analysis and state that limitation.
- Do not invent rankings, traffic, search volume, keyword difficulty, or competitor findings.
- Save research, analysis, plans, implementations, and verification results under the active site `work/` folder.
- Starting this workflow is approval to implement the safe items in the plan written during this run.
- The checked-out branch may be the default branch. Edit the workspace only. Do not commit or push to that branch.
- Do not create a local git branch. `create-pull-request` publishes the workspace diff onto an automation branch.
- Implement meaningful SEO improvements in source, including metadata, landing pages, content, and technical SEO when the evidence supports them.
- Do not invent a live canonical URL, production domain, client metrics, or missing image assets.
- Run the discovered install, build, test, and lint commands. If a check fails, fix the issue caused by this run and retry at most 2 times.
- Never claim a validation passed unless the command was actually run and succeeded.
- After verification passes, open one draft pull request. The body must list implemented changes, research findings or the research limitation, validation results, and remaining recommendations.
- Never merge. Never deploy.

If an open `[SEO Weekly]` pull request already exists, the run is skipped before the agent starts.
If setup cannot be completed, or verification still fails after retries, `report_incomplete`.
If there is no safe source change to make, `noop`.
