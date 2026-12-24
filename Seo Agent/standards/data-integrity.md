# Data Integrity Standard

Applies to every agent. This consolidates the "real data only" rules that individual
agents and skills restate for their own domain.

## Rules

- Use real data only. Never guess, estimate, or invent metrics, statistics, sources,
  customer names, quotes, ad data, or competitor claims.
- Cite real, retrievable sources only. An honest gap is better than an invented citation.
- Every recommendation must tie to observed data, and every insight must lead to a
  specific action.
- If a data source is not connected and no export was provided, say which metrics cannot
  be reported and why. Do not fill the gap with plausible numbers.
- Competitor claims get the strictest treatment: cite a real source or cut the claim.
- Proxy signals must be labeled as proxies (for example, ad runtime is not confirmed spend).
- LLM classification must be labeled as such and flagged for spot-checking before it is
  quoted externally.

## Marking unverified claims

When a draft needs a fact that is not yet available, insert an inline marker instead of
inventing a value:

```
[NEEDS SOURCE: what is needed and from whom]
```

A marker may only be removed by replacing it with a verified fact or by cutting the claim.
content-evaluator treats any remaining marker as a publish blocker.

## Confidence levels

Use the levels defined in `skills/fact-check/SKILL.md` (Verified, Likely accurate,
Uncertain, Inaccurate) when reporting how certain a claim is.

## Data source fallback

Which tool to use for which capability, and what to fall back to, is defined in
`integrations/capabilities.md` and toggled per site in `{site}/data-sources.md`.
