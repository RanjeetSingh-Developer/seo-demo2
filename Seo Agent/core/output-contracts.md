# Output Contracts

Every agent output is a Markdown file in the active site's `{work}` folder. Files are
the only interface between agents, schedulers (n8n), and humans.

## Location and naming

```
sites/<site-id>/work/<output-type>/<agent-id>-<slug>-<YYYY-MM-DD>.md
```

- `<output-type>` is the folder from the table below. Create it if it does not exist.
- `<slug>` is the lowercase, hyphenated target (query, URL path, or topic).
- Recurring reports with no natural slug may use the documented exception in the table.
- Never write into another site's `work/` folder.

Artifacts created before this contract existed keep their original names so existing
links stay valid.

## Output types

| Agent | Output type folder | Filename exception |
|---|---|---|
| seo-analyst | `seo-analysis/` | none |
| seo-technical-analyst | `technical-audits/` | none |
| competitor-analyst | `seo-briefs/` (brief), `scraped-content/` (raw pages) | none |
| ad-intel-analyst | `ad-intel-reports/` (report), `ad-intel-raw/` (raw data) | `ad-intel-{YYYY-MM-DD}.md` |
| content-strategist | `content-briefs/` | none |
| content-writer | `drafts/` | none |
| content-optimizer | `optimized-content/` | none |
| content-evaluator | `evaluations/` | none |
| project-manager | `project-plans/` | none |
| reporting-agent | `reports/` | none |
| setup-agent | writes `{site}` config, not `{work}` | n/a |
| website-setup-agent | writes `{site}` discovery files and `{work}/discovery/` | none |
| landing-page-seo-agent | `landing-page-audits/` | none |
| blog-seo-agent | `blog-audits/` | none |
| keyword-research-agent | `keyword-research/` | none |
| landing-page-implementation-agent | `implementations/` | none |
| blog-implementation-agent | `implementations/` | none |
| technical-seo-implementation-agent | `implementations/` | none |
| general-seo-implementation-agent | `implementations/` | none |
| code-verification-agent | `verifications/` | none |
| seo-verification-agent | `verifications/` | none |
| build-test-verification-agent | `verifications/` | none |
| conflict-resolution-agent | `verifications/` | none |

## Artifact header

Start every new artifact with this block so downstream agents and parsers can trust it:

```markdown
<!--
agent: <agent-id>
site: <site-id>
date: <YYYY-MM-DD>
inputs: [<relative paths of artifacts read>]
data_sources: [<tools actually used, e.g. web-search, google-search-console>]
status: <complete | blocked | needs-review>
-->
```

Link upstream artifacts with relative paths (for example `../seo-briefs/<file>.md`).

## Machine-readable conventions

These are what make outputs schedulable without reformatting:

- Fixed section headers per agent, as defined in the agent file and its skill.
- Tables in pipe-delimited Markdown (KPI tables, angle mix, opportunity tables).
- Recommended actions as a numbered list, highest impact first.
- Unverified claims marked inline as `[NEEDS SOURCE: <what is needed>]`
  (see `standards/data-integrity.md`).
