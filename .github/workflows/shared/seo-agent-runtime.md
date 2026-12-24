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
- The agent job is read-only for git remotes. Edit files in the workspace.
- Do not commit or push to the checked-out branch.
- Do not create a local branch. Safe outputs publish the workspace diff.
- Read `base_branch` from the site `repository-profile.md` for reporting. The pull request
  target is the branch selected for this run.
- A scheduled or dispatched run may check out the default branch. That is expected.
  Implementation still proceeds in the workspace and is delivered through a pull request.
- Never merge and never deploy.

Starting an implementation or weekly workflow is approval to implement the safe items in
the plan produced during that run. Human review happens on the pull request.

If required files are missing and setup cannot complete from repository evidence, call
`report_incomplete`. If there is nothing new to report or change, call `noop`.
If external research tools are unavailable, continue with repository analysis and record
the limitation. Do not invent research results.
