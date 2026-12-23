# agent-plugins

PRs target `dev`. `master` is what customers install, and only the release workflow moves it. "Maintaining" in [README.md](README.md) covers releasing and undoing a release.

Bump `version` in a plugin's `.claude-plugin/plugin.json` with every change to that plugin.

Before branching, make sure `$(git rev-parse --git-common-dir)/av/config.yaml` has this line, or `av` won't accept `dev` as a parent:

```yaml
additionalTrunkBranches: [dev]
```

Then start from `dev`:

```bash
git fetch origin
av branch --parent dev <name>
```
