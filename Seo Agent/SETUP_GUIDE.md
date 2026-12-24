# SEO Agent setup guide

Use this guide to run the reusable SEO Agent in this repository or copy it into another
GitHub repository, account, or website stack.

The reusable instructions live in `Seo Agent/`. Website facts live only in
`Seo Agent/sites/<site-id>/`. GitHub execution lives in `.github/workflows/`.
Do not hardcode a repository name, account, domain, or framework in the agent files.

## What the weekly workflow does

`.github/workflows/weekly-seo-audit.md` is the complete Monday automation.

1. Runs on `schedule: weekly on monday` and on `workflow_dispatch`.
2. Checks out the full repository.
3. Loads `Seo Agent/AGENTS.md` and analyzes stack, routing, pages, components, content,
   metadata, sitemap, robots, and structured data from source.
4. Researches SEO opportunities when web fetch works. Gemini does not provide native
   web search. If research is unavailable, it continues with repository analysis and
   reports that limitation.
5. Writes artifacts to `Seo Agent/sites/<site-id>/work/`.
6. Implements safe SEO source changes.
7. Runs the discovered install, build, test, and lint commands and retries failures
   caused by its own changes at most twice.
8. Opens one draft pull request titled with `[SEO Weekly]` into the branch that was run.
   It never commits to the default branch, never merges, and never deploys.

If an open `[SEO Weekly]` pull request already exists, the next run is skipped so a
second pull request is not created. Merge or close that pull request before the next
weekly run. The pull request also expires after 21 days.

## Files to copy into another repository

Copy these paths:

```
Seo Agent/
.github/workflows/weekly-seo-audit.md
.github/workflows/seo-technical-improvement.md
.github/workflows/seo-implement-and-verify.md
.github/workflows/seo-landing-page-optimization.md
.github/workflows/seo-blog-generation.md
.github/workflows/seo-website-setup.md
.github/workflows/seo-keyword-research.md
.github/workflows/seo-competitor-analysis.md
.github/workflows/shared/seo-engine.md
.github/workflows/shared/seo-agent-runtime.md
.github/workflows/shared/seo-implementation-runtime.md
.github/workflows/shared/seo-research-runtime.md
```

After compiling, also commit the generated `.lock.yml` files,
`.github/workflows/agentics-maintenance.yml` when the compiler creates it, and
`.github/aw/actions-lock.json` if the compiler writes or updates it.
`agentics-maintenance.yml` closes expired weekly pull requests so a stale review
does not block the next Monday run forever.

Do not copy another site's `sites/<site-id>/` folder unless that website is the one
being reused. For a new website:

1. Copy `Seo Agent/templates/site/` to `Seo Agent/sites/<new-site-id>/`.
2. Set `default_site` in `Seo Agent/sites/README.md`.
3. Run the Website Setup workflow, or fill the template files from repository evidence.
4. Leave `live_url` empty or `none` until the site is deployed. Source analysis still runs.

If the framework folder is not named `Seo Agent`, update the workflow prompts and
`framework_folder` in the site `repository-profile.md`.

## Website configuration

Each site folder needs these files, with no `{{REPLACE_ME}}` or `<!-- SETUP_INCOMPLETE -->`
left after setup:

- `site-profile.md`
- `seo-strategy.md`
- `tone-of-voice.md`
- `data-sources.md`
- `tracking-setup.md`
- `repository-profile.md`
- `page-inventory.md`
- `seo-implementation-map.md`
- `validation-commands.md`

`validation-commands.md` must contain the real install and build commands for that
repository, or `none` when a command does not exist. The agent must not invent a pass.

Optional paid tools in `data-sources.md` stay `off` unless you connect them. The default
research path is web fetch plus repository evidence. Gemini does not provide native web
search. No DataForSEO, Firecrawl, or other paid service is required.

## GitHub secrets

Add the secret required by the engine in `.github/workflows/shared/seo-engine.md`.

| Secret | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Yes, while the engine is `gemini` | Gemini CLI authentication |

Do not put the key in Markdown, workflow files, or site config.

```bash
gh secret set GEMINI_API_KEY --app actions
```

No other paid API secret is required for the current Gemini engine.

## Change the AI engine in one place

Every SEO workflow imports `.github/workflows/shared/seo-engine.md`. Change the engine
only in that file. Do not add `engine` or `model` back to the individual workflow files.

Current selection:

```yaml
engine: gemini
```

To switch later, for example to Claude:

1. Set `engine: claude` in `.github/workflows/shared/seo-engine.md`.
2. Set `model` only if that engine needs an exact model id. Codex has no default model.
3. Add the matching secret: `ANTHROPIC_API_KEY` for Claude, `OPENAI_API_KEY` or
   `CODEX_API_KEY` for Codex, `GEMINI_API_KEY` for Gemini.
4. If the new engine supports native web search, add `web-search: {}` to
   `.github/workflows/shared/seo-research-runtime.md` and
   `.github/workflows/shared/seo-implementation-runtime.md`.
5. Run `gh aw compile --strict --approve`.
6. Confirm each `.lock.yml` file contains the new engine id and validates the new secret.
7. Commit and push the Markdown files and regenerated lock files.

Keep `agy` off these workflows. It uses the same Gemini key, but its native timeout is
too short for the SEO runs.

## Threat detection with Gemini

These workflows compile with gh-aw v1.4.8. That compiler cannot run Gemini threat
detection and would otherwise fall back to Copilot, which needs a separate Copilot
credential. This personal repository authenticates the SEO agent with `GEMINI_API_KEY`
only, so each workflow sets:

```yaml
safe-outputs:
  threat-detection: false
```

The compiler does not apply that setting from the shared engine import when a workflow
already declares its own `safe-outputs`. Keep the flag on each workflow until you switch
to an engine whose detection can run with a secret this repository actually has, then
remove the flag and recompile. Review every automation pull request before merging.

## GitHub permissions and settings

Repository Settings → Actions → General:

1. Enable Actions.
2. Workflow permissions can stay at the repository default. The compiled lock files
   request the job permissions they need. The agent job stays read-only.
3. Enable **Allow GitHub Actions to create and approve pull requests**. Without this,
   `create-pull-request` cannot open the review pull request.

The weekly and implementation workflows declare:

```yaml
permissions:
  contents: read
  issues: read
  pull-requests: read
```

Safe-output jobs in the compiled `.lock.yml` files receive the write access needed to
create the automation branch, push the patch, and open the pull request.

Scheduled workflows run from the default branch. Commit and push the workflow Markdown
and compiled lock files to the default branch before expecting the Monday schedule to
run. Manual dispatch can select another branch after those files exist.

## Other stacks

The workflows do not assume Angular. Discovery reads the repository.

The implementation runtime installs Node.js 22 for this Angular site and for Gemini CLI.
It also installs the .NET 10 SDK when the repository contains a `.csproj`, `.sln`, or
`global.json`. That covers ASP.NET Core MVC. If the MVC project needs a different SDK,
set `runtimes.dotnet.version` in
`.github/workflows/shared/seo-implementation-runtime.md` to the version in `global.json`
or the project target framework, then recompile.

For another toolchain, add the matching runtime to that same file. Example:

```yaml
runtimes:
  node:
    version: "22"
  python:
    version: "3.12"
```

Allowed pull request paths cover common source folders and ASP.NET Core MVC files,
including `Views/`, `Controllers/`, `Pages/`, `Areas/`, `wwwroot/`, `*.cshtml`,
`Program.cs`, `web.config`, HTML, robots, and sitemaps. Path matching is case-sensitive
on GitHub runners, so both `Views/` and `views/` are listed. If a site keeps SEO files
somewhere else, add that path to `allowed-files` in the workflow Markdown and recompile.

## ASP.NET Core MVC

Copy the same SEO files into the MVC repository. Do not create a separate MVC workflow
set. Website Setup discovers the stack from source.

The agent looks for:
- `Views/**/*.cshtml` and `Views/Shared/_Layout.cshtml`
- `Controllers/` and `ViewData` titles
- `Pages/` and `Areas/` when those exist
- `wwwroot/robots.txt`, sitemaps, and other public files
- `Program.cs`, `Startup.cs`, and `web.config` when they control redirects or hosting

Validation uses the discovered .NET commands, usually `dotnet restore` and
`dotnet build`. The agent must not invent npm commands for an MVC repository.

After copying, set `default_site`, add `GEMINI_API_KEY`, compile, and run Website Setup
before the weekly workflow.

## Compile, validate, and run

Install GitHub CLI and the `gh-aw` extension, then authenticate:

```bash
gh auth login
gh extension install github/gh-aw
gh aw version
```

From the repository root:

```bash
gh aw compile --strict --approve
gh aw compile --strict --approve --validate
```

Use `--approve` after an engine switch. The compiler treats the new engine secret as a
restricted secret and warns until that change is approved.

Commit the updated Markdown files and generated `.lock.yml` files. Push them to GitHub.

Manual run of the weekly workflow:

```bash
gh workflow run weekly-seo-audit.lock.yml --ref <branch>
gh run list --workflow weekly-seo-audit.lock.yml --limit 5
gh run watch
```

Website setup, when a new repository still needs discovery:

```bash
gh workflow run seo-website-setup.lock.yml --ref <branch>
```

After a successful weekly run, review the draft pull request. Merge it only after you
accept the source changes.

## What success looks like

- The agent job finishes without `report_incomplete`.
- `Seo Agent/sites/<site-id>/work/` contains research or a recorded research limitation,
  analysis, the implementation plan, the change log, and verification results.
- Application source contains the implemented SEO changes.
- Validation commands were run and passed, or the workflow failed instead of claiming success.
- One draft `[SEO Weekly]` pull request exists against the branch that was run.

## Limitations

- Live rankings, Search Console, and analytics stay unavailable until those tools are
  connected and the site is deployed.
- Canonical URLs and absolute sitemap URLs need a real production origin. The agent
  must not invent one.
- A JavaScript-rendered site may still need prerendering or SSR for some crawlers.
  That is an architecture change and is not added unless the existing stack already
  supports it.
- The Monday schedule does not run until the workflow files are on the default branch.
- If an MVC repository needs a .NET SDK other than 10.0, update
  `runtimes.dotnet.version` before expecting `dotnet build` to pass.
- If a site builds with a toolchain other than Node.js or .NET, add that runtime before
  build verification can pass.
- Gemini has no native web search. Research uses web fetch and repository evidence, and
  the agent must report when live search results were unavailable.
- AI threat detection is off for the current Gemini workflows on gh-aw v1.4.8. Review
  the pull request diff before merging.
- Workflow source changes must be committed and pushed before a GitHub Actions run uses
  the new engine. Scheduled runs read those files from the default branch.
