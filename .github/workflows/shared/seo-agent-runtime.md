---
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
---

# SEO Agent runtime

Load `Seo Agent/AGENTS.md` and follow its loading protocol. Paths inside that framework
are relative to `Seo Agent/`. Read only the agents, skills, standards, and site files
the current task needs.

Active site: use the workflow input when present, otherwise `default_site` in
`Seo Agent/sites/README.md`.

Git rules for GitHub Agentic Workflows:
- Do not push. Never merge and never deploy.
- If this workflow has no `create-pull-request` tool, do not create a branch, do not
  commit, and do not modify source. Publish the result with `create-issue`.
- If this workflow can open a pull request:
  - The agent may edit the workspace and create a local branch.
  - Do not commit to the checked-out default branch.
  - If the current branch is the pull request base branch, create a unique local branch
    with `git checkout -b seo/<workflow>-<short-name>` before committing.
  - Commit only files allowed by this workflow's safe-outputs `allowed-files`.
  - Call `create-pull-request` with `branch` equal to `git branch --show-current`.
  - If an open pull request for this workflow already exists and
    `push-to-pull-request-branch` is available, check out that pull request branch,
    commit the new files, and publish with that tool.
- Read `base_branch` from the site `repository-profile.md` for reporting. The pull request
  target is the branch selected for this run.
- A scheduled or dispatched run may check out the default branch. That is expected.
  Pull request delivery still proceeds on a local feature branch.

Starting an implementation or weekly workflow is approval to implement the safe items in
the plan produced during that run. Human review happens on the pull request.

If required discovery files are missing and setup cannot complete from repository
evidence, call `report_incomplete`. Pending owner confirmation of domain, audience,
competitors, or claim permissions is not a blocker for source-first GitHub runs.
Record those gaps, continue with repository evidence, and do not invent the missing
decisions. If there is nothing new to report or change, call `noop`.
If external research tools are unavailable, continue with repository analysis and record
the limitation. Do not invent research results.
