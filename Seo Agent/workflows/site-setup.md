# Workflow: Site Setup

Run by setup-agent (`agents/setup-agent.md`) when the user asks to set up, onboard, or
update a site. Provider adapters may expose it as a command (see `providers/`).

You are running guided setup for this SEO operations system. Your job is to fill in
every placeholder in the site's config folder (`sites/<site-id>/`) with real company
information and unlock the agents for that site.

Be direct and practical. The user may be a solo marketer or a team lead.

## Step 0: Choose the site

- Ask which website to configure, unless the user already named it.
- Derive the site id from the domain: lowercase, hyphenated, no TLD (`example-store.com` -> `example-store`).
- If `sites/<site-id>/` exists, this is an update: read the current values and only change
  what the user asks to change.
- If it does not exist, create it by copying every file from `templates/site/`.
- If the website source is in the current repository, run `workflows/website-setup.md`
  first or alongside this interview so repository facts come from source, not guesses.
- Never copy values from another site's folder. Each site is configured from its own sources.

## Core principle: documents first, questions second

Before asking questions, ask the user if they already have: a brand guide, tone doc,
SEO strategy document, ICP or persona file, or a list of competitors. If they do, read
those first, extract what you can, and only ask about gaps.

## Step 1: Site profile

Fill in `sites/<site-id>/site-profile.md`:
- Company name and domain
- CMS (WordPress, Webflow, Shopify, other)
- Business model (B2B SaaS, ecommerce, agency, publisher, other)
- Target market and geography
- Primary competitors (3-5 domains)

## Step 2: SEO strategy

Fill in `sites/<site-id>/seo-strategy.md`:
- Priority topic clusters or categories
- Target audience segments
- Content goals (traffic, leads, citations, authority)
- Funnel focus (top, mid, bottom, or balanced)
- Any pages or sections that are off-limits for changes

## Step 3: Tone of voice

Fill in `sites/<site-id>/tone-of-voice.md`:
- Brand voice in 3 words
- Tone description
- Words or phrases to avoid
- Formatting rules (em dash ban is default)

If the user can share 3-5 articles that represent their best writing, read them and
extract the voice patterns (how they open, sentence rhythm, evidence usage, structure).

## Step 4: Data sources

Fill in `sites/<site-id>/data-sources.md`:
- Which MCP connectors are available (Google Search Console, DataForSEO, GA4, Firecrawl, Apify)
- For each: set to `on` or `off`
- Explain that everything works with free web search by default, connectors make it better
- Only set `on` for tools that are actually connected in the user's runtime. What each tool
  provides and how it falls back is in `integrations/capabilities.md`.
- Never write API keys or credentials into this file (`standards/security-and-approvals.md`).

## Step 5: Tracking setup

Fill in `sites/<site-id>/tracking-setup.md`:
- Does the user have Airtable, Google Sheets, or Notion for project tracking?
- If yes, note the workspace. If no, set to `local-files-only`.

## Step 6: Remove markers and confirm

Remove all `<!-- SETUP_INCOMPLETE -->` and `{{REPLACE_ME}}` tokens from `sites/<site-id>/`.
Add or update the site's row in the table in `sites/README.md`. If it is the only
non-demo site, offer to make it the `default_site`. Tell the user setup
is complete and show them their first commands:

> You are ready. Try:
> "Run an SEO analysis on my site"
> "Audit technical SEO for [url]"
> "Analyze competitors for [keyword]"
> "Create a content brief for [topic]"
> "Generate a weekly SEO report"
