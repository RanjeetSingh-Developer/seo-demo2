# Workflow: Website Setup

First-time or refresh setup for a website repository.

## Steps
1. Resolve `site-id`. If `{site}` does not exist, copy `templates/site/`.
2. Run website-setup-agent. Save discovery files and a `{work}/discovery/` report.
3. Run setup-agent / `workflows/site-setup.md` for remaining brand, strategy, voice,
   data-source, and tracking fields. Use repository evidence first, then ask only for gaps.
4. Remove setup markers only when every `{site}` config file is complete.
5. Run `workflows/codebase-seo-audit.md` for the initial assessment.
6. Do not modify website application source unless a separate implementation task was
   explicitly requested.

## Reuse
If `source_fingerprint` still matches, skip full discovery and reuse the saved inventory.
