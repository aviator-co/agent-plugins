# aviator

Get your pull requests checked against what they were meant to do. Your agent turns what you worked out in the session into an intent and acceptance criteria, and [Aviator Verify](https://docs.aviator.co/verify) checks each PR against them.

The skills run the `aviator` CLI on your machine, so they need an agent with a terminal, such as Claude Code. They don't work in Claude chat.

## Install

In Claude Code:

```
/plugin marketplace add aviator-co/agent-plugins
/plugin install aviator@aviator-plugins
```

## Set up agent hooks (recommended)

Agent hooks remind your agent to use verify-submit and verify-review at the right moments, so you don't have to ask:

- When a session starts, they tell the agent to capture the intent and acceptance criteria before opening a PR, and to read the Verify review before reviewing someone else's.
- When the agent opens a PR, they add a reminder.
- When the agent pulls up a PR to review, they point it at that PR's Verify review.
- After a commit or push, they have the agent check the branch's Verify session.

The hooks only add reminders. They never submit anything or block the agent. Set them up with the `aviator` CLI:

```bash
aviator init                # for every repo on your machine
aviator init --scope team   # for everyone on the repo, once you commit the settings it writes
aviator init --scope local  # for this repo, just for you
```

[Set up agent hooks](https://docs.aviator.co/verify/how-to-guides/set-up-agent-hooks) has the details and how to remove them.

## Use

Ask in plain words:

- "submit this to Verify"
- "write acceptance criteria for this PR"
- "we changed the retry logic, update the criteria"
- "Verify failed on my PR, what's wrong?"
- "address the comments on my PR"
- "record the decisions behind this PR"
- "what's been decided on this PR?"
- "review this PR"
- "we don't have a preview for this, I'll run it locally and submit the evidence"
- "add a before and after to this review"

Or run a skill directly with `/aviator:verify-submit`, `/aviator:verify-review`, `/aviator:decisions`, `/aviator:verify-evidence` or `/aviator:specbits`.

## What you get

**verify-submit** reads your changes and the decisions made in the session, then drafts an intent (what the change accomplishes and why) and acceptance criteria (observable behaviors it must satisfy). Nothing is submitted until you confirm them. It then opens a Verify session for the PR and puts the session's `Review:` link at the top of the PR description, which is how Verify connects the two. In a stack, one session can hold several consecutive PRs, with criteria for their combined diff. verify-submit proposes the grouping and asks you once before it submits.

As the PR changes, it updates the criteria on the existing session. When Verify results come back with failures or inconclusive verdicts, or a reviewer comments or reopens a decision, it checks each one against the code and proposes what to do. You decide. If you rewrite the title or intent on the review page, it picks up your wording for what it writes next and proposes the code and criteria changes your edit calls for. If a teammate does, it shows you the change and what it would mean.

**verify-review** is for reviewing someone else's PR. Your agent reads its review (the intent, criteria, specbits, decisions, results, evidence and comments), checks it against the code, and drafts feedback for the part each point is about. It works alongside any code review skill you already use. Nothing is posted, and no PR approved, until you say so.

**decisions** pulls the decisions out of your session (what was chosen and why, the risks accepted, the bugs fixed, the questions answered) and shows you the drafts. Once you confirm, it records them on each PR's Verify session, credited to you or to the agent that made each call, so reviewers can see why the code looks the way it does. Anyone with access to the session can read them, and they can't be deleted. verify-submit shows you the drafts alongside the acceptance criteria, and you can run it yourself after more work.

**verify-evidence** is for changes Verify can't run in a preview. It works out what would prove each criterion, runs the change the way your repo documents, and captures what each step showed: screenshots, page markup, console output, API responses. It asks before running anything that creates data or reaches past your local app, and summarizes what it'll submit before anything uploads. Verify judges the criteria from that evidence, and after each new commit it waits for evidence from that commit. Every file is a real capture from the run, never written or edited, since your reviewers see it as what the change did.

**specbits** shows a reviewer what the change looks like, in the review's Overview, so they can understand it without reading the diff: a before and after of what the system does, a changed data shape, a flow between services, the strings a user now sees. It writes them as a Mermaid diagram, a short table or a few sentences, with links into the PR's diff, and shows them to you before submitting. verify-submit loads it after it creates or refreshes a session.

Teams can say what they want to see for their code in guidance files: markdown with a `category`, optional `paths` globs, and a sentence or two of prose. They go in `.aviator/specbits/`, or next to the code as `<name>.specbits.md`. The skill reads the ones that apply to the files a PR changes.

## Requirements

[Setting up your machine](https://docs.aviator.co/verify/setting-up-your-machine) walks through each of these:

- An [Aviator](https://app.aviator.co) account, with GitHub connected under Settings → Personal → Integrations, and your repository [connected](https://docs.aviator.co/verify/how-to-guides/connect-a-repository)
- The `aviator` CLI, signed in with `aviator init` or `aviator login`:

  ```bash
  brew trust aviator-co/tap  # needed on Homebrew 6 and later
  brew install aviator-co/tap/aviator
  ```

  Without Homebrew, see [Without Homebrew](https://docs.aviator.co/verify/setting-up-your-machine#without-homebrew) for the install scripts, apt, yum and Go.

- The GitHub CLI (`gh`), signed in

### Self-hosted Aviator

The CLI talks to `https://api.aviator.co` by default. To use a self-hosted instance, set `AVIATOR_API_HOST`, or `apiHost` in `~/.config/aviator/config.yaml`:

```bash
export AVIATOR_API_HOST=https://aviator.your-company.com
```

## What it runs and sends

The plugin contains only skills: no hooks, MCP servers, or scripts. The agent hooks above are separate, written into your agent's settings by `aviator init`. The skills have your agent run `aviator`, `gh`, and `git`, the CLIs you installed and signed in to yourself.

- **Locally:** reads your branch's diff and changed files, and can write the criteria list to a file for the `aviator` CLI to read. verify-evidence also runs your app the way your repo documents and saves its captures under `/tmp` or the session's scratch directory.
- **To Aviator** (`api.aviator.co`, or your `AVIATOR_API_HOST`), through the `aviator` CLI: the intent, the acceptance criteria, the decisions you confirm (their text, plus the model, harness and skills behind the agent's calls), the evidence files and manifest you approve, the specbits you approve, the comments you approve (with the same details about the agent), and the repository and branches they apply to. It reads back session status and Verify results.
- **To GitHub**, through `gh` or `av`: reads pull request bases and descriptions, and adds the `Review:` line to the top of the description of the PR for this work. Comments on code go through Aviator and post to the PR under your GitHub account. If you ask your agent to approve a PR, it does that with `gh`.

The CLIs use the logins you gave them. The plugin never reads or passes on tokens, and sends nothing anywhere else.
