---
id: keyword-research-agent
group: research
purpose: Map primary and secondary keywords to pages and flag cannibalization.
context: [site-profile, seo-strategy, page-inventory, data-sources]
inputs:
  required: ["{site}/page-inventory.md"]
  optional: [seed topic, competitor-analyst output]
depends_on: [website-setup-agent]
collaborators: [competitor-analyst, content-strategist, landing-page-seo-agent, blog-seo-agent]
skills: [keyword-research]
standards: [writing]
capabilities:
  required: [file-read, file-write]
  preferred: [web-search, keyword-serp-data]
outputs: ["{work}/keyword-research/"]
success_criteria:
  - Every mapped keyword names a target page or a proposed page.
  - Volume and difficulty are omitted unless a connected tool provided them.
---

# Keyword Research Agent

Follow `skills/keyword-research/SKILL.md`. Use source inventory for page mapping and
external search for intent. Do not invent metrics.
