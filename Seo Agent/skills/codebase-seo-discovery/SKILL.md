---
name: codebase-seo-discovery
description: Discover a website repository's stack, routing, pages, content sources, SEO implementation, and validation commands. Use for first-time setup or when the saved repository fingerprint is stale.
---

# Codebase SEO Discovery

Inspect the repository. Do not assume a framework.

## Discover
1. Languages, frameworks, package manager, and lockfiles.
2. How the app starts, builds, and is tested.
3. Routing or page structure, including single-page anchors if there is no router.
4. Public pages and where their content lives.
5. Metadata, canonicals, robots directives, structured data, sitemap, and robots.txt.
6. Reusable templates and components that control page output.
7. Deployment or hosting files if present.

## ASP.NET Core MVC
If the repository contains `.csproj`, `.sln`, `Program.cs`, or `Views/`, treat it as a
possible ASP.NET Core app and confirm from source. Do not assume Angular or `src/`.

Inspect at least:
- `*.csproj` and `global.json` for `TargetFramework` and the SDK version
- `Program.cs` or `Startup.cs` for HTTPS redirection, static files, and routing
- `Controllers/` and `*Controller.cs` for routes and `ViewData` titles
- `Views/**/*.cshtml`, especially `Views/Shared/_Layout.cshtml`, `_ViewStart.cshtml`, and `_ViewImports.cshtml`
- `Pages/` when Razor Pages are also present
- `Areas/` when the site uses areas
- `wwwroot/` for `robots.txt`, sitemaps, static HTML, and public assets
- `web.config` when IIS rewrite or redirect rules exist

Record the real install and build commands, usually `dotnet restore` and `dotnet build`.
Use `dotnet test` only when a test project exists. Do not invent npm commands for an MVC app.

## Fingerprint
Hash or otherwise record the manifests, routing files, metadata sources, and SEO files
listed in `{site}/repository-profile.md`. If the saved fingerprint still matches, reuse
the inventory.

## Output
Write `{site}/repository-profile.md`, `page-inventory.md`, `seo-implementation-map.md`,
and `validation-commands.md`. Save a discovery report to `{work}/discovery/`.
Do not modify website application source during discovery.
