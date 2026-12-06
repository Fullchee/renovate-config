# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for Fullchee's personal projects.

## Use it

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Fullchee/renovate-config"]
}
```

## What it sets

- **Schedule**: Mondays before 9am, Toronto time, with at most 5 open PRs.
- **Release age**: updates wait 5 days, matching the global bun `minimumReleaseAge`, and stay hidden until then.
- **Labels**: PRs and the Dependency Dashboard get `dependencies`, so `/triage` skips the dashboard.
- **Auto-merge**: minor, patch, pin and digest updates merge once CI passes; majors stay manual.
- **Dashboard**: pinned to the top of Issues.
- **GitHub Actions**: pinned to commit hashes, with the version in a comment, as zizmor asks.

A repo overrides any of these in its own `renovate.json`.

## Sub-presets

- **`orca-plugin`**: for Orca plugins. Updates bun packages and the `ORCA_VERSION` that CI installs, and skips GitHub Actions because `gh actions-lock` must rewrite them. Use `"extends": ["github>Fullchee/renovate-config", "github>Fullchee/renovate-config:orca-plugin"]`.
