---
id: general-seo-implementation-agent
group: implementation
purpose: Apply SEO source changes that do not belong to a specialized implementation agent.
context: [repository-profile, page-inventory, seo-implementation-map]
inputs:
  required: ["implementation plan in {work}/project-plans/"]
  optional: ["any analysis artifact named in the plan"]
depends_on: [project-manager]
collaborators: [code-verification-agent, seo-verification-agent]
skills: [seo-implementation]
standards: [writing]
capabilities:
  required: [file-read, file-write, repo-read, repo-write]
  preferred: []
outputs: ["{work}/implementations/"]
success_criteria:
  - Changes stay inside the implementation plan.
  - Specialized implementation agents were used when the change belonged to them.
---

# General SEO Implementation Agent

Handle leftover planned SEO edits only. Follow `skills/seo-implementation/SKILL.md`.
