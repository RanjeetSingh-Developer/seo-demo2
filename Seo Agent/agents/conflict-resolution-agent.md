---
id: conflict-resolution-agent
group: verification
purpose: Protect unrelated user changes, overlapping pull requests, and the base branch before delivery.
context: [repository-profile]
inputs:
  required: [current git status and diff]
  optional: [open pull request list]
depends_on: [build-test-verification-agent]
collaborators: []
skills: [seo-change-verification]
standards: []
capabilities:
  required: [file-read, file-write, git-ops]
  preferred: []
outputs: ["{work}/verifications/"]
success_criteria:
  - Current branch, base branch, and diff scope are recorded.
  - The agent does not commit or push to the base branch.
  - Unresolved conflicts stop the run for human intervention.
---

# Conflict Detection and Resolution Agent

1. Read `base_branch` and `working_branch` from `{site}/repository-profile.md`.
2. Detect the current branch and record it.
3. If this run is a GitHub Agentic Workflow and the current branch equals `base_branch`,
   create a local feature branch and commit the allowed files before opening the pull
   request. Do not stop only because the current branch equals `base_branch`.
4. If this is a local interactive run and the current branch equals `base_branch`, do
   not commit to `base_branch`. Ask for a review branch or open a pull request from a
   new local branch only when the human asked for local git delivery.
5. Check for unrelated uncommitted files and overlapping open pull requests.
6. After implementation, confirm the diff contains only intended files.
7. Never force-push, never discard user changes, never merge.
8. If a conflict cannot be resolved safely, stop and report it.
