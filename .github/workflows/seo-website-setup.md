---
description: First-time website repository discovery and site configuration for the SEO Agent framework.
intent: Make a newly connected website repository ready for reusable SEO automation by storing discovery and site configuration without changing application source.
on:
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
timeout-minutes: 30
imports:
  - shared/seo-engine.md
  - shared/seo-agent-runtime.md
checkout:
  fetch-depth: 0
safe-outputs:
  threat-detection: false
  create-pull-request:
    title-prefix: "[SEO Setup] "
    draft: true
    max: 1
    if-no-changes: error
    allowed-files:
      - "Seo Agent/sites/**"
  push-to-pull-request-branch:
    target: "*"
    required-title-prefix: "[SEO Setup]"
    max: 1
    allowed-files:
      - "Seo Agent/sites/**"
  create-issue:
    title-prefix: "[SEO Setup] "
    max: 1
---

# Website Setup

Run `Seo Agent/workflows/website-setup.md`.

Do not modify application source.

The current branch may be the default branch. Write or refresh `Seo Agent/sites/<site-id>/`
in the workspace.

If the workspace is on the default branch:
1. Create a local branch, for example `git checkout -b seo/setup-nourhan-portfolio`.
2. Commit only `Seo Agent/sites/**`.
3. Call `create-pull-request` once, with `branch` set to the current local branch.

Do not commit to the default branch. Do not push.

If an open `[SEO Setup]` pull request already exists, check out that pull request branch,
commit the new files, and push with `push-to-pull-request-branch`. Otherwise open a draft
pull request.

If setup files are already complete and the fingerprint still matches, `noop`.
If owner confirmation is still missing, keep `SETUP_INCOMPLETE` markers and still open
the draft pull request.
