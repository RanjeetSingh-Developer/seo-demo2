# Provider: GitHub Agentic Workflows

Status: adapter for running this framework from `.github/workflows/*.md`.

Markdown files under `Seo Agent/` are instructions. GitHub Agentic Workflows does not
execute them unless the workflow prompt tells the runtime to load this framework.

Copy and configuration steps: `SETUP_GUIDE.md`.

## Entry point
Start at `Seo Agent/AGENTS.md`. Then follow `core/framework-rules.md` and
`core/loading-protocol.md`. Load only the agents the workflow task needs.

## Mapping

| Framework concept | GitHub Agentic Workflows mechanism |
|---|---|
| Orchestrator | The workflow agent job |
| Site config | `Seo Agent/sites/<site-id>/` |
| Analysis output | GitHub issue through `safe-outputs.create-issue` |
| Implementation delivery | Workspace edits plus `create-pull-request` or `push-to-pull-request-branch` |
| `repo-read` / `file-read` | Workspace checkout |
| `repo-write` | Agent edits in the workspace; safe outputs publish the diff |
| `web-search` / `web-fetch` | Engine-dependent. Current Gemini workflows enable `web-fetch`. Native web search is unavailable on Gemini, so research continues from fetched pages and repository evidence. |
| `build-test` | Discovered commands from `{site}/validation-commands.md`, including `dotnet restore` and `dotnet build` for ASP.NET Core MVC |
| Secrets | GitHub Actions secrets, never Markdown. The engine and required secret are selected only in `.github/workflows/shared/seo-engine.md`. |

## Git rules for this provider
- Check out the branch selected for the run. Scheduled runs use the default branch.
- The agent may edit the workspace and create a local feature branch. It must not push.
- If the current branch is the pull request base branch, create a local branch, commit
  only allowed files, and call `create-pull-request` with that local branch name.
- Safe outputs publish the committed local branch and open or update one pull request
  into the checked-out branch.
- Implementation may start from the default branch. Do not stop only because the current
  branch equals `base_branch`.
- Keep pull requests in draft until a human marks them ready.
- Never merge. Never deploy.

## Setup gate for unattended runs
Interactive setup may wait for owner answers. GitHub Agentic Workflows cannot.
When discovery files already exist, continue source-first work, record unconfirmed
owner decisions as unknown, and do not call `report_incomplete` only because those
decisions are pending. Never invent a production domain, metrics, competitors, or
claims that source does not support.

## Runtime limits
- One agent job per workflow. Run specialized agents sequentially inside that job by
  reading their Markdown files. Do not copy those files into the workflow body.
- Compile every workflow with `gh aw compile` and commit the `.lock.yml` file.
- Analysis workflows create issues. Implementation workflows create or update pull requests.
- The weekly workflow is `weekly-seo-audit.md`. It analyzes, researches, implements,
  validates, and opens one `[SEO Weekly]` pull request.
