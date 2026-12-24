---
name: seo-change-verification
description: Verify implemented SEO source changes for code validity, SEO requirements, build/test results, and git scope.
---

# SEO Change Verification

Verification agents inspect the implementation. They do not silently rewrite it.

## Code
Changed files parse, imports resolve, routing still matches the inventory, and the diff
stays inside the planned file list.

## SEO
Titles, descriptions, headings, canonicals, structured data, internal links, and
duplicate metadata match the plan and `standards/`.

## Build and test
Run only commands from `{site}/validation-commands.md`. If a command is `none`, record
that it is not configured. Never invent a pass.

## Git
Confirm current branch, base branch, dirty unrelated files, open pull requests, and
whether the diff contains only intended files.

## Verdict
`pass`, `fail`, or `blocked`. A fail returns to the implementation agent. After 2 failed
correction cycles, stop and report.
