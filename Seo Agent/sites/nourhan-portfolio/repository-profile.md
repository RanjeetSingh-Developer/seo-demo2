site_id: nourhan-portfolio
repository_root: .
framework_folder: "Seo Agent"
base_branch: main
working_branch: current
create_branch_per_run: false
auto_merge: false
auto_deploy: false
languages: TypeScript, HTML, SCSS
frameworks: Angular 20 standalone application
package_manager: npm
rendering: client-side rendered single-page application
routing: no application router; one document with in-page section anchors
content_sources:
  - src/index.html
  - src/app/app.component.ts
  - src/app/components/*/*.html
  - src/app/core/data/content.data.ts
  - src/app/core/data/projects.data.ts
  - src/app/core/config/portfolio.config.ts
live_url: none
source_fingerprint: package.json:3CC8FC0BEABF;package-lock.json:F197B148EB0E;angular.json:B58704A78E13;index.html:F2399565515F;main.ts:E1C797CD7E5B;app.component.ts:491E03E8FAEA;portfolio.config.ts:747A2ADA6E4B
last_discovery_date: 2026-12-23

## Notes
This file is site-specific. Other websites replace these values during discovery.
`working_branch: current` means local interactive runs keep the checked-out branch.
GitHub Agentic Workflows publishes workspace edits onto an automation branch and opens a
pull request into the checked-out branch. Do not commit implementation changes to `main`.
