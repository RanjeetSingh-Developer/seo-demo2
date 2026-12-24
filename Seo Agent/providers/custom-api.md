# Provider: Custom API (OpenAI or any tool-calling model)

Status: reference design, not implemented. This describes how a small loader program turns
the Markdown framework into API calls. No runtime code ships with the repository.

## Loader algorithm

The steps mirror `core/loading-protocol.md`.

```text
1. site_id   = request.site or sites/README.md default_site, else ask
2. gate      = scan sites/<site_id>/*.md for {{REPLACE_ME}} or SETUP_INCOMPLETE; stop if found
3. agents    = route(request) using the routing table in core/registry.md
               (an LLM routing call or simple keyword rules)
4. stages    = topological order of agents using frontmatter depends_on / inputs.required
5. for each stage (agents in a stage may run concurrently):
     for each agent:
       fm      = parse YAML frontmatter of agents/<id>.md
       system  = core/framework-rules.md
               + standards/data-integrity.md + standards/security-and-approvals.md
               + standards/<s>.md for s in fm.standards
               + agents/<id>.md body
               + skills/<k>/SKILL.md for k in fm.skills
       context = sites/<site_id>/<c>.md for c in fm.context
       inputs  = contents of the artifacts this agent reads from sites/<site_id>/work/
       tools   = function tools for fm.capabilities, only if available for this site
       result  = model call(system, context + inputs + task, tools)
       write result to the path defined in core/output-contracts.md
6. return a summary with artifact paths
```

## Capability to function-tool mapping

Expose one function per capability id from `integrations/capabilities.md`, and register a
function only when the site has it `on` and your runtime can serve it. Example shape:

```json
{
  "type": "function",
  "name": "search_performance",
  "description": "Query Google Search Console for clicks, impressions, CTR, and position.",
  "parameters": {
    "type": "object",
    "properties": {
      "site_url": {"type": "string"},
      "start_date": {"type": "string"},
      "end_date": {"type": "string"},
      "dimensions": {"type": "array", "items": {"type": "string"}}
    },
    "required": ["site_url", "start_date", "end_date"]
  }
}
```

The function names are owned by your loader, not by the agents. Agents only name
capabilities, so replacing GSC with another source changes the loader, not the prompts.

## Rules the loader must enforce in code

- Never pass one site's files or artifacts into another site's run.
- Keep credentials in environment variables or a secret manager, never in prompts or files.
- Stop at the approval gates in `standards/security-and-approvals.md` and wait for a human.
- Write the artifact header from `core/output-contracts.md` on every file.
