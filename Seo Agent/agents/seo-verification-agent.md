---
id: seo-verification-agent
group: verification
purpose: Verify implemented titles, metas, headings, canonicals, schema, links, and content quality.
context: [seo-strategy, page-inventory, seo-implementation-map, tone-of-voice]
inputs:
  required: ["implementation change log in {work}/implementations/"]
  optional: ["content-evaluator output", "implementation plan"]
depends_on: [code-verification-agent]
collaborators: [content-evaluator, build-test-verification-agent]
skills: [seo-change-verification, seo-quality-check]
standards: [writing]
capabilities:
  required: [file-read, file-write, repo-read]
  preferred: []
outputs: ["{work}/verifications/"]
success_criteria:
  - Every planned SEO requirement is marked pass or fail with file evidence.
---

# SEO Verification Agent

Follow the SEO section of `skills/seo-change-verification/SKILL.md`. Reuse
content-evaluator when a draft or article body was produced. Do not approve your own
implementation; this agent does not implement.
