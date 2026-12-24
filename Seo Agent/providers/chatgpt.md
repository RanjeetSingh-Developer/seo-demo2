# Provider: ChatGPT

Status: documented, not tested. ChatGPT (chat app, Projects, custom GPTs) does not read
this repository from disk, so loading is manual and outputs are not saved automatically.

## Setup per site

1. Create a ChatGPT Project (or custom GPT) per website. One site per project keeps
   configurations isolated.
2. Upload as files: `AGENTS.md`, everything in `core/` and `standards/`, the agents,
   skills, and workflows you plan to use, and the five config files from `sites/<site-id>/`.
3. Put the bootstrap instructions below in the project or GPT instructions field.

## Bootstrap instructions

```text
You run an SEO agent framework. The uploaded files are your instructions.
Active site: <site-id>. Treat {site} as that site's uploaded config files and
{work} as files the user uploads from sites/<site-id>/work/.
Follow core/framework-rules.md and core/loading-protocol.md.
Use only the agent files the task needs (see core/registry.md).
You cannot write files: return each artifact as one Markdown block with its target path
from core/output-contracts.md so the user can save it.
```

## Mapping

| Framework concept | ChatGPT mechanism |
|---|---|
| Orchestrator role | The conversation |
| Parallel stage | Not available; run agents sequentially |
| `web-search`, `web-fetch` | ChatGPT search, when enabled |
| Data connectors | ChatGPT connectors if your plan offers them; otherwise user-provided exports |
| `file-write` | Not available; the user saves artifacts (fallback in `integrations/capabilities.md`) |

## Known limitations

- Uploaded knowledge files may be retrieved in fragments rather than read whole, so long
  agent or skill files can be partially applied.
- Earlier artifacts must be re-uploaded for downstream agents to read them.
- No unattended scheduling; use `providers/custom-api.md` for that.
