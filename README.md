# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) policy for every repo under this account and the Origen-Story organisation.

- `default.json` is the policy. Any repo opts in with a `renovate.json5` containing `{ "extends": ["github>indieglo/renovate-config"] }`. Renovate also offers it automatically in the onboarding PR of any new repo in this account.
- `org-inherited-config.json` makes the Mend-hosted Renovate app apply the same policy to every repo in the account that has no config of its own.

What the policy does: minor and patch updates arrive as one grouped PR per week; major updates wait on each repo's Dependency Dashboard issue until approved there; releases must be 7 days old before they are proposed; security fixes are proposed at once, outside the weekly schedule, once the fixed release is 1 day old; GitHub Actions stay pinned to commit SHAs.

Why 7 days: a hijacked release of a popular package is usually found and pulled within hours to a day, and npm lets an author unpublish within 72 hours, so a week clears both with margin. The attacks that went unnoticed for longer (weeks to months) would not have been stopped by 14 or 30 days either. Why 1 day for security fixes: a known vulnerability that reaches the repo is a certain risk, set against a small chance that the fix itself is bad; a day clears most of that chance and the churn of a rushed fix. Renovate cannot tell whether an advisory reaches a repo, so it proposes every security fix; whoever merges decides whether it goes in that day or waits for the weekly group. (Renovate's own default for security fixes is no wait at all; this sets one day.)

Why majors wait: a major is planned work with the app running and tests green between each step, not a merge-button decision. Why a dashboard: Dependabot pauses on repos nobody has touched for 90 days, so a dormant project needs a standing list to come back to.

Repo-specific exceptions belong in that repo's own `renovate.json5`, never here.
