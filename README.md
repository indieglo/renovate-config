# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) policy for every repo under this account and the Origen-Story organisation.

- `default.json` is the policy. Any repo opts in with a `renovate.json5` containing `{ "extends": ["github>indieglo/renovate-config"] }`. Renovate also offers it automatically in the onboarding PR of any new repo in this account.
- `org-inherited-config.json` makes the Mend-hosted Renovate app apply the same policy to every repo in the account that has no config of its own.

What the policy does: minor and patch updates arrive as one grouped PR per week; major updates wait on each repo's Dependency Dashboard issue until approved there; releases must be 14 days old before they are proposed; GitHub Actions stay pinned to commit SHAs.

Why majors wait: a major is planned work with the app running and tests green between each step, not a merge-button decision. Why a dashboard: Dependabot pauses on repos nobody has touched for 90 days, so a dormant project needs a standing list to come back to.

Repo-specific exceptions belong in that repo's own `renovate.json5`, never here.
