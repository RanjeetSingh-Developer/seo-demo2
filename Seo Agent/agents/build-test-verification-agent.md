---
id: build-test-verification-agent
group: verification
purpose: Run the repository's discovered install, build, test, and lint commands.
context: [validation-commands, repository-profile]
inputs:
  required: ["{site}/validation-commands.md"]
  optional: [previous verification artifacts]
depends_on: [seo-verification-agent]
collaborators: [conflict-resolution-agent]
skills: [seo-change-verification]
standards: []
capabilities:
  required: [file-read, file-write, build-test]
  preferred: []
outputs: ["{work}/verifications/"]
success_criteria:
  - Every configured command was run or explicitly recorded as unavailable.
  - Failures include the command and the observed error.
---

# Build and Test Verification Agent

Read `{site}/validation-commands.md`. Run install, then build, then test and lint when
those commands are not `none`. Do not assume npm or any one framework. Save the verdict
to `{work}/verifications/`.
