---
id: website-setup-agent
group: system
purpose: Discover repository architecture, pages, SEO implementation, and validation commands for the active site.
context: []
inputs:
  required: [repository root]
  optional: [site-id, previous repository-profile]
depends_on: []
collaborators: [setup-agent]
skills: [codebase-seo-discovery]
standards: []
capabilities:
  required: [file-read, file-write, repo-read]
  preferred: [web-fetch]
outputs: ["sites/<site-id>/", "{work}/discovery/"]
success_criteria:
  - Discovery files describe the actual repository, not a guessed stack.
  - Application source is unchanged.
  - A source fingerprint is saved for later reuse.
---

# Website Setup Agent

## Role
Run first-time or refresh discovery for a website repository.

## How to work
1. Follow `skills/codebase-seo-discovery/SKILL.md`.
2. Create `{site}` from `templates/site/` if it does not exist.
3. Fill the discovery files from observed source.
4. Leave brand interview fields for setup-agent when they are still unknown.
5. Do not modify application source.

Reuse saved discovery when the fingerprint still matches.
