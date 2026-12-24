# n8n Integration (future step)

This system is designed manual-first, n8n-ready later. Here is the pattern for when
you are ready to add scheduling.

## What to automate

The reporting-agent is the primary candidate. It produces a structured markdown report
in `sites/<site-id>/work/reports/` with consistent headers and a parseable KPI table.
The ad-intel-analyst is the second candidate (weekly cadence, fixed report format).
Both are described in `workflows/recurring-reports.md`.

## n8n workflow pattern

1. **Trigger**: cron schedule (e.g. every Monday 9am), one run per site
2. **Execute**: call your AI provider's API with the reporting-agent prompt and the site's
   company context, assembled as described in `providers/custom-api.md`
3. **Read output**: parse the report file from `sites/<site-id>/work/reports/`
4. **Deliver**: send to Slack channel, email, or Notion page

Setting up a schedule is an approval gate (`standards/security-and-approvals.md`).

## Why not automate everything?

Most agents benefit from human judgment at the input stage (which URL to audit, which
keyword to target). The reporting agent is the exception: its input is "whatever
happened this week in GSC/GA4," which does not require a human decision.

Automate the reporting loop first. Add others only when you find yourself running
the same command with the same inputs on a regular cadence.
