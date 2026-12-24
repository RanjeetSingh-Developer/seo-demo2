# Workflow: Codebase SEO Audit

Source-first audit of the active site. This workflow recommends. It does not implement.

## Steps
1. Pass the setup gate. Load `{site}` discovery files.
2. If discovery is missing or the fingerprint is stale, run website-setup-agent.
3. Run the smallest analysis set the request needs:
   - landing-page-seo-agent for landing pages
   - blog-seo-agent for blog structure
   - seo-technical-analyst for technical SEO
   - keyword-research-agent for keyword mapping
   - competitor-analyst only when competitor or SERP research is requested or required
4. Run project-manager to produce a prioritized implementation plan.
5. Save artifacts under `{work}`. Do not edit application source.

## Stop conditions
- Setup gate fails.
- Required source inventory cannot be produced.
