# Workflow: Weekly SEO Automation

End-to-end source-first SEO run. Analyze the repository, research opportunities, implement
safe source changes, verify them, and prepare one pull request for human review.

This workflow is the reusable GitHub Agentic Workflows procedure. It does not depend on a
live website. Use a live URL only when `{site}/repository-profile.md` or `site-profile.md`
has a real URL.

## Approval
Starting this workflow, including a Monday schedule, approves implementation of the safe
items in the plan produced during the same run. Human approval happens on the pull request.
Do not wait for a second approval. Do not call `report_incomplete` only because the current
branch is the configured base branch.

## Git delivery
- Edit files in the checked-out workspace.
- Do not commit or push to the base branch.
- If the current branch is the base branch, create a local feature branch, commit the
  allowed files, and open the pull request from that branch. GitHub Agentic Workflows
  publishes the committed branch and opens a pull request into the checked-out base
  branch.
- Never merge. Never deploy. Never force-push.
- If an open pull request with the weekly title prefix already exists, stop and `noop`.
  Do not open a duplicate pull request.

## Order
1. Load `AGENTS.md` and pass the setup gate. If `{site}` still has setup markers, run
   `workflows/website-setup.md` first and fill every field that repository evidence can
   support. If the only remaining gaps are unconfirmed owner decisions, record those
   gaps, continue source-first implementation, and do not call `report_incomplete`
   solely because owner confirmation is pending. Refresh discovery when the fingerprint
   is stale.
2. Record framework, routing, pages, components, content sources, metadata, sitemap,
   robots, structured data, and validation commands from source. For ASP.NET Core MVC,
   include controllers, Razor views, shared layouts, and `wwwroot`.
3. Run the analysis set this repository needs:
   - landing-page-seo-agent
   - blog-seo-agent
   - seo-technical-analyst
   - keyword-research-agent
   - competitor-analyst when search tools are available
4. Research current SEO guidance, query intent, and comparable pages. Do not invent
   rankings, traffic, search volume, keyword difficulty, or competitor metrics.
   If external research is unavailable, continue with repository analysis and record
   the limitation in `{work}` and in the pull request body.
5. Save research, audits, and plans under `{work}`.
6. Run project-manager. Write `{work}/project-plans/` with the files to change.
7. Implement safe, reversible items from that plan with the matching implementation
   agents. Include metadata, landing-page or content improvements, and technical SEO
   when the source evidence supports them.
8. Leave high-risk work unimplemented and list it in the pull request: invented claims,
   deleted pages, off-limits areas, paid services, or a new application architecture.
9. Verify with code, SEO, build/test, and conflict agents. Run only commands from
   `{site}/validation-commands.md`. If a check fails, return it to the implementation
   agent and retry at most 2 times.
10. If required checks still fail, do not open a pull request that claims success.
    `report_incomplete` with the failing command and observed error.
11. If verification passes and source files changed, open one pull request. The body
    must include implemented changes, research findings or the research limitation,
    validation results, and remaining recommendations.
12. If analysis finds nothing safe to change, `noop`. Do not open a recommendations-only
    pull request.

## Stop conditions
- Required discovery files are missing and cannot be created from repository evidence.
- Required source inventory cannot be produced.
- Verification still fails after 2 correction cycles.

Pending owner confirmation of domain, audience, competitors, or claim permissions is
not a stop condition for this unattended workflow.
