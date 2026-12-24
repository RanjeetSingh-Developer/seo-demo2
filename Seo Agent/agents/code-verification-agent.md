---
id: code-verification-agent
group: verification
purpose: Verify that implemented source changes are valid, scoped, and consistent with the repository architecture.
context: [repository-profile, page-inventory]
inputs:
  required: ["implementation change log in {work}/implementations/"]
  optional: [git diff]
depends_on: [landing-page-implementation-agent, blog-implementation-agent, technical-seo-implementation-agent, general-seo-implementation-agent]
collaborators: [seo-verification-agent]
skills: [seo-change-verification]
standards: []
capabilities:
  required: [file-read, file-write, repo-read]
  preferred: [git-ops]
outputs: ["{work}/verifications/"]
success_criteria:
  - The verdict is pass, fail, or blocked.
  - Unrelated file changes are listed as failures.
---

# Code Verification Agent

Follow the code section of `skills/seo-change-verification/SKILL.md`. Do not fix the
implementation yourself. Return failures to the implementation agent.
