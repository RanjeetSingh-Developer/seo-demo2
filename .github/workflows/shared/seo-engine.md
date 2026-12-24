---
engine: codex
---

# SEO engine

This is the only file that selects the AI engine for every SEO GitHub Agentic Workflow.

Current engine: `codex`
Required secret: `OPENAI_API_KEY`

Leave `model` unset for Gemini. Gemini CLI uses its own default model, and gh-aw does not
resolve model aliases for this engine. Set `model` only when you pin an exact Gemini model id.

Do not put API keys in this file. Store them as GitHub Actions secrets.

## Switch the engine later

1. Change `engine` in the frontmatter above.
2. Add `model` only when the new engine needs an exact model id. Codex has no default
   model, so a Codex switch must set one.
3. Add the matching repository secret. Remove a secret only after no compiled workflow
   still requires it.
4. If the new engine supports native web search, you may add `web-search: {}` back to
   `shared/seo-research-runtime.md` and `shared/seo-implementation-runtime.md`.
5. Re-enable threat detection when the compiler can run it with the same engine and the
   matching secret is available. Until then, keep `threat-detection: false` on each
   workflow `safe-outputs` block.
6. Run `gh aw compile --strict --approve`.
7. Confirm every regenerated `.lock.yml` file shows the new `agent_id` and validates the
   new secret.
8. Commit the Markdown files and regenerated `.lock.yml` files, then push them.

Engine and secret pairs:
- `gemini` uses `GEMINI_API_KEY`
- `agy` uses `GEMINI_API_KEY`
- `codex` uses `OPENAI_API_KEY` or `CODEX_API_KEY`
- `claude` uses `ANTHROPIC_API_KEY`
- `copilot` uses Copilot authentication

Keep `gemini` for these SEO workflows. `agy` is experimental and has a short native
timeout, which is too small for the 30 to 60 minute SEO runs.
