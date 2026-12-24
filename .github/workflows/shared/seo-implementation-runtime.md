---
checkout:
  fetch: ["*"]
  fetch-depth: 0
runtimes:
  node:
    version: "22"
  dotnet:
    version: "10.0"
    if: hashFiles('**/*.csproj') != '' || hashFiles('**/*.sln') != '' || hashFiles('**/global.json') != ''
tools:
  web-fetch: {}
network:
  allowed:
    - defaults
    - node
    - dotnet
    - github
---

# SEO implementation runtime

This import enables repository checkout, web fetch, and the build tools used by the
discovered stack. Node.js stays available for this Angular repository and for Gemini CLI.
The .NET SDK is installed only when the repository contains a C# project, solution, or
`global.json`, which covers ASP.NET Core MVC. NuGet restore is allowed through the
`dotnet` network ecosystem. Native web search depends on the engine selected in
`shared/seo-engine.md`.

If an MVC repository targets a different SDK than 10.0, change `runtimes.dotnet.version`
to match `global.json` or the project `TargetFramework`, then recompile.
