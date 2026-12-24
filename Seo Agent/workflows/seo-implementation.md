# Workflow: SEO Implementation

Apply SEO changes in the workspace, verify them, then open or update a pull request into
the checked-out base branch.

## Preconditions
- Active site passed setup, or setup was completed from repository evidence in this run.
- An implementation plan exists in `{work}/project-plans/`. Write it in this run if the
  implementation workflow or user started implementation and no current plan exists.
- Starting an implementation workflow is approval to implement the safe items in that plan.

## Git delivery
- Edit the workspace. Do not commit or push to the base branch.
- Local interactive runs stay on the current branch and then open a pull request.
- GitHub Agentic Workflows requires a local feature branch and a local commit before
  `create-pull-request`. If the current branch is `base_branch`, create a local branch,
  commit the allowed files, and open the pull request from that branch.
- Do not stop only because the current branch is `base_branch`.

## Order
1. conflict-resolution-agent checks branch, working tree, and overlapping pull requests.
2. Matching implementation agents run sequentially when they share files.
3. code-verification-agent
4. seo-verification-agent
5. build-test-verification-agent
6. conflict-resolution-agent rechecks the diff
7. Open or update one pull request into the checked-out base branch

## Failure handling
Return failed checks to the relevant implementation agent. Retry at most 2 times.
If checks still fail, do not claim success. Report the remaining issues.

## Delivery rules
- Humans review and merge.
- Do not merge.
- Do not deploy.
- Do not commit to `base_branch`.
