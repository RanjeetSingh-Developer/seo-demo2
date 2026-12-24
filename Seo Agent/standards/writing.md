# Writing Standard

Framework-wide writing rules. They apply to every agent that produces user-facing content,
briefs, evaluations, or reports. Site-specific voice rules in `{site}/tone-of-voice.md`
are applied on top of these and win where they are stricter.

## Rules

- Never use em dashes. Use commas, full stops, or colons.
- Never invent statistics, sources, or competitor claims (see `standards/data-integrity.md`).
- Cite real, retrievable sources only.
- Prefer structured output (tables, JSON, prioritized lists) over prose.
- Every recommendation must tie to observed data.
- Be specific. "Improve structure" is useless; name the section, the problem, and the fix.

## Voice precedence

1. Voice examples in `{site}/tone-of-voice.md` (if provided) outrank written rules.
2. Written rules in `{site}/tone-of-voice.md` (tone, words to avoid, formatting rules).
3. This standard.
