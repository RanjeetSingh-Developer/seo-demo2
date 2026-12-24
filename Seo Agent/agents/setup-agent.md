---
id: setup-agent
group: system
purpose: Create or update a website's configuration so the SEO agents can run for it.
context: []
inputs:
  required: [site to configure (name or domain)]
  optional: [brand guide, tone doc, SEO strategy doc, ICP or persona file, competitor list, example articles]
depends_on: []
collaborators: []
skills: []
standards: []
capabilities:
  required: [file-read, file-write]
  preferred: [web-fetch]
outputs: ["sites/<site-id>/", "sites/README.md"]
success_criteria:
  - No {{REPLACE_ME}} tokens or SETUP_INCOMPLETE markers remain in the site folder.
  - Every value came from the user or a document they provided.
  - The site is listed in sites/README.md.
---

# Setup Agent

## Role
Configure this system for a specific company. Run once on install, or again to update config.

## How it works
This agent runs the site setup workflow, which provider adapters may expose as a command
such as `/setup`. See `workflows/site-setup.md` for the full interview flow. It writes
to `{site}/` and removes the setup gate markers.

This agent does not perform any SEO work. It only configures the system.
