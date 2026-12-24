<!-- SETUP_INCOMPLETE -->
site_id: {{REPLACE_ME}}
repository_root: .
framework_folder: "Seo Agent"
base_branch: main
working_branch: current
create_branch_per_run: false
auto_merge: false
auto_deploy: false
languages: {{REPLACE_ME}}
frameworks: {{REPLACE_ME}}
package_manager: {{REPLACE_ME}}
rendering: {{REPLACE_ME}}
routing: {{REPLACE_ME}}
content_sources:
  - {{REPLACE_ME}}
live_url: {{REPLACE_ME}}
source_fingerprint: {{REPLACE_ME}}
last_discovery_date: {{REPLACE_ME}}

## Notes
Discovery writes observed repository facts here. Do not hardcode a framework in agents.
`working_branch: current` means local interactive runs keep the checked-out branch.
GitHub Agentic Workflows commits allowed edits on a local feature branch and publishes
that branch through a pull request. Never commit implementation changes directly to
`base_branch`.
