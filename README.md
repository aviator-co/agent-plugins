# Aviator agent plugins

Skills that teach coding agents to work with [Aviator](https://aviator.co): stacked pull requests with the `av` CLI, and Verify with the `aviator` CLI. The skills follow the [Agent Skills](https://agentskills.io) format and are packaged as Claude Code plugins.

## Plugins

| Plugin | Skill | Ask for things like |
| --- | --- | --- |
| [aviator](aviator/README.md) | `verify-submit` | "submit this to Verify", "write acceptance criteria for this PR", "why did Verify fail?" |
| | `verify-review` | "review this PR", "what does Verify say about this PR?" |
| | `decisions` | "record the decisions behind this PR", "what's been decided on this PR?" |
| | `verify-evidence` | "I'll run it locally, submit the evidence to Verify" |
| | `specbits` | "add a before and after to this review", "does this PR need a diagram?" |
| [av-cli](av-cli/README.md) | `av-cli` | "create PRs for my stack", "sync my branches" |

### Onboarding walkthroughs

[`onboarding/`](onboarding) holds two walkthroughs for someone new to Verify: `author.md` for their first review of their own change, and `reviewer.md` for reviewing a teammate's. They aren't skills, so no plugin installs them and they don't sit in an agent's context. Ask your agent to run `aviator onboard author` or `aviator onboard reviewer`, which prints one for that session.

## Prerequisites

The skills work by running CLIs on your machine, so they need an agent that can run shell commands there, such as Claude Code.

Install the CLI for each plugin you use:

```bash
brew trust aviator-co/tap            # needed on Homebrew 6 and later
brew install aviator-co/tap/aviator  # for the aviator plugin
brew install aviator-co/tap/av       # for the av-cli plugin
```

Without Homebrew, see [installing `aviator` without Homebrew](https://docs.aviator.co/verify/setting-up-your-machine#without-homebrew) and [installing `av`](https://docs.aviator.co/aviator-cli/installation).

Then set them up:

- **aviator:** connect GitHub and your repository to Aviator, then run `aviator init` to sign in and set up the [agent hooks](https://docs.aviator.co/verify/how-to-guides/set-up-agent-hooks) that prompt your agent to use verify-submit. [Setting up your machine](https://docs.aviator.co/verify/setting-up-your-machine) walks through each step.
- **av-cli:** run `av init` in your repository, and sign in to GitHub with `gh auth login` or a [personal access token](https://docs.aviator.co/aviator-cli/configuration#github-personal-access-token).

## Install

### Claude Code

```
/plugin marketplace add aviator-co/agent-plugins
/plugin install aviator@aviator-plugins
/plugin install av-cli@aviator-plugins
```

To load a local checkout for one session instead:

```bash
git clone https://github.com/aviator-co/agent-plugins.git
claude --plugin-dir ./agent-plugins
```

### Codex

```
codex plugin marketplace add aviator-co/agent-plugins
codex plugin add aviator@aviator-plugins
codex plugin add av-cli@aviator-plugins
```

Start a new Codex session to pick up the skills. For the aviator plugin, set up the hooks with `aviator init --agents codex`, then run `/hooks` in Codex and trust the Aviator hook. Nothing fires until you do.

### Other agents

The skills themselves are plain Agent Skills folders, under `aviator/skills/` and `av-cli/skills/`. Agents that read that format can load them directly. Load all of a plugin's skills, since they refer to each other.

## Learn more

- [Verify docs](https://docs.aviator.co/verify), including [setting up your machine](https://docs.aviator.co/verify/setting-up-your-machine), [agent hooks](https://docs.aviator.co/verify/how-to-guides/set-up-agent-hooks), and the [`aviator` CLI reference](https://docs.aviator.co/verify/reference/cli)
- [av docs](https://docs.aviator.co/aviator-cli) and [repository](https://github.com/aviator-co/av)

## Maintaining

Merge PRs into `dev`, which our team installs from, with `/aviator merge`. `master` is what customers get, and only the release workflow moves it.

Bump `version` in a plugin's `.claude-plugin/plugin.json` with every change to that plugin. Installed copies stay on the version they have until that string changes.

### Release

1. Check [what's going out](https://github.com/aviator-co/agent-plugins/compare/master...dev) and that the skill evals passed on it. Try `av-cli` changes by hand, since the evals don't cover them. If a skill needs a new CLI feature, release the CLI first.
2. In Aviator's Releases, turn on **All branches**, cut a release from `dev`, and deploy it to production. The main **Cut Release** button uses `master`, which ships nothing.

If Releases is down, run the [release workflow](https://github.com/aviator-co/agent-plugins/actions/workflows/release.yml) on the `dev` branch.

### Undo a release

`master` only moves forward, so an older release can't be deployed again.

1. On a branch from `dev`, restore the plugin from the last good commit on `master`: `git restore --source=<commit> --staged --worktree <plugin>`. Set its `version` above `dev`'s.
2. Merge that PR into `dev` and release.
3. Revert it on `dev` to bring back unreleased work, and bump the version again. The bad change comes back too, so fix it before the next release.

### Stuck updates

If an update doesn't show up for a user, they can clear the plugin's cache and install it again:

```bash
rm -rf ~/.claude/plugins/cache/aviator-plugins/<plugin>
```

## Contributing

Open an issue or PR on [GitHub](https://github.com/aviator-co/agent-plugins).

## License

MIT, see [LICENSE](LICENSE).
