---
name: source-seo-analysis
description: Analyze on-page and technical SEO from website source files, using live URLs only for competitor or deployed-site checks.
---

# Source SEO Analysis

Use repository files as the primary evidence for this website.

## Read
- `{site}/page-inventory.md`
- `{site}/seo-implementation-map.md`
- The source files those inventories name

## Check
- Title, meta description, canonical, robots, Open Graph
- H1-H3 hierarchy and heading uniqueness
- Internal links and missing destinations
- Thin or missing sections
- Duplicate metadata across pages
- Rendering constraints visible in source, such as client-only content
- For ASP.NET Core MVC, metadata and headings in `_Layout.cshtml`, page views, `ViewData`, and tag helpers

## External research
Use web search or fetch only for competitor pages, SERP intent, or a live URL when one
exists. Never invent rankings, traffic, or search volume.

## Output
Findings with file path, evidence, severity, and recommended source change.
