# Repository profile

site_id: nourhan-portfolio
repository_root: .
framework_folder: "Seo Agent"
base_branch: main
working_branch: current
create_branch_per_run: true
auto_merge: false
auto_deploy: false
languages: TypeScript, HTML, SCSS
frameworks: Angular 20.3.31; Angular CLI and build tooling 20.3.37
package_manager: npm; package-lock.json lockfileVersion 3
rendering: client-side standalone Angular application; no SSR or prerender target configured
routing: one document at / with fragment navigation; no router providers or route definitions found
content_sources:
  - src/index.html
  - src/app/app.component.ts
  - src/app/core/config/portfolio.config.ts
  - src/app/core/data/content.data.ts
  - src/app/core/data/projects.data.ts
  - src/app/components/**/*.html
live_url: unknown; site index says not-yet-deployed
source_fingerprint: sha256:ee702b19767b4023c6a25a83c6545c51979cf612fb7363c4a907ede6a11e8d8e
last_discovery_date: 2026-12-24

## Repository evidence

- `package.json`, `package-lock.json`, `angular.json`, `tsconfig.json`, and `tsconfig.app.json` define the stack and build.
- `src/main.ts` calls `bootstrapApplication(AppComponent)` without a router provider.
- `src/app/app.component.ts` assembles the navbar, hero, about, skills, projects, experience, approach, contact, and footer components.
- `angular.json` builds from `src/index.html` and `src/main.ts`, copies `src/assets`, and configures production as the default build. Output base: `dist/nourhan-portfolio`.
- No website deployment configuration was found in the tracked file inventory. GitHub workflows present are SEO automation and its maintenance workflow. Hosting, redirects, response headers, and deployed behavior are unverified.
- Laravel, PHP, and MySQL describe portfolio expertise and project stacks. This repository itself contains an Angular frontend, not a Laravel backend.

## Git delivery

The reporting base branch is `main`, the branch checked out for this run. GitHub workflows use a local feature branch and safe-output pull request delivery. Never commit to the base branch, merge, or deploy. This setup permits only `Seo Agent/sites/**` changes.

## Fingerprint definition and reproduction

The digest covers the sorted tracked file paths and bytes under `src/`, plus `package.json`, `package-lock.json`, `angular.json`, `tsconfig.json`, and `tsconfig.app.json` (45 files at discovery). Each entry is its lowercase SHA-256, two spaces, its repository-relative path, and a newline. Hash the UTF-8 concatenation with SHA-256. It excludes site setup artifacts, so committing these documents will not invalidate discovery.

Run from the repository root:

```python
import hashlib
import subprocess
from pathlib import Path

paths = sorted(p for p in subprocess.check_output(
    ['git', 'ls-files', '-z', '--', 'package.json', 'package-lock.json',
     'angular.json', 'tsconfig.json', 'tsconfig.app.json', 'src/'],
    text=True,
).split('\0') if p)
manifest = ''.join(
    f'{hashlib.sha256(Path(p).read_bytes()).hexdigest()}  {p}\n'
    for p in paths
)
print('sha256:' + hashlib.sha256(manifest.encode()).hexdigest())
```

Recheck the tracked file inventory for new manifests, routing, SEO, or hosting files outside these paths before reuse. Expand the fingerprint inputs if architecture changes introduce them. Untracked files are excluded.
