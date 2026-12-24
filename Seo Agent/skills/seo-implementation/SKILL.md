---
name: seo-implementation
description: Apply SEO recommendations to website source files while preserving architecture and conventions.
---

# SEO Implementation

Edit source only after an implementation plan exists in `{work}/project-plans/`.
When the user or an implementation workflow starts implementation, that start approves
the safe items in the plan produced during the same run.

## Rules
- Read `{site}/repository-profile.md` and follow the discovered stack and conventions.
- Change only files listed in the plan.
- Reuse existing components, content sources, and styles.
- For ASP.NET Core MVC, edit the Razor layout, views, controllers, and `wwwroot` files
  that emit the public HTML. Keep the existing MVC structure. Do not replace it with a
  JavaScript frontend.
- Keep behavior intact. Do not refactor unrelated code.
- If the architecture has no blog, routing, or CMS for the requested page type, stop and
  report the missing structure instead of inventing a new application architecture
  unless the plan explicitly approves that structure.
- Do not invent live URLs, credentials, client metrics, or missing media files.
- Save a change log to `{work}/implementations/`.
- Do not verify your own work. Hand off to the verification agents.
