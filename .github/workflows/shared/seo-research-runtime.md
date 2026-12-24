---
checkout:
  fetch-depth: 0
tools:
  web-fetch: {}
network:
  allowed:
    - defaults
    - github
---

# SEO research runtime

Enables web fetch for analysis workflows. Native web search depends on the engine in
`shared/seo-engine.md`. If fetch or search is unavailable, the workflow must continue
with repository analysis and report the limitation instead of inventing findings.
