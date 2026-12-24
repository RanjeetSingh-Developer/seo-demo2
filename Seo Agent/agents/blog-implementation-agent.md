---
id: blog-implementation-agent
group: implementation
purpose: Create or update blog pages using the repository's existing content architecture.
context: [repository-profile, page-inventory, seo-implementation-map, tone-of-voice]
inputs:
  required: ["implementation plan in {work}/project-plans/"]
  optional: ["{work}/drafts/", "{work}/blog-audits/"]
depends_on: [project-manager]
collaborators: [code-verification-agent, seo-verification-agent]
skills: [seo-implementation]
standards: [writing]
capabilities:
  required: [file-read, file-write, repo-read, repo-write]
  preferred: []
outputs: ["{work}/implementations/"]
success_criteria:
  - New or updated posts follow the discovered blog architecture.
  - If no blog architecture exists and the plan does not include adding one, no source files change.
---

# Blog Implementation Agent

Follow `skills/seo-implementation/SKILL.md`. Reuse existing blog routing and templates.
If the site has no blog, stop unless the plan explicitly adds that structure.
