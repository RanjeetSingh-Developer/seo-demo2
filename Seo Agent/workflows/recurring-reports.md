# Workflow: Recurring Reports

Runs that repeat on a fixed cadence with no human decision at the input stage. These are
the candidates for scheduling (`integrations/n8n.md`).

| Report | Agent | Cadence | Input | Output |
|---|---|---|---|---|
| SEO performance report | reporting-agent | Weekly or monthly | GSC/GA4 data or exports for the period | `{work}/reports/` |
| Competitor ad intel | ad-intel-analyst | Weekly (Monday recommended) | Competitor list in `{site}/site-profile.md`, previous ad-intel report | `{work}/ad-intel-reports/ad-intel-{YYYY-MM-DD}.md` |

## Rules for unattended runs

- Run once per site. Never combine sites in one report.
- If no performance data source is connected and no export exists, the reporting-agent
  produces an activity report from `{work}` artifacts and states clearly that it is not
  a performance report.
- Compare against the previous report of the same type in `{work}` when one exists.
- Outputs follow the fixed section headers and pipe-delimited tables defined in the
  agent file and skill, so a scheduler can forward them without reformatting.
