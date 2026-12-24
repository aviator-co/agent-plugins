---
name: verify-review
description: "Use a pull request's Aviator Verify review when reviewing it: read the intent, acceptance criteria, specbits, decisions, results, evidence and comments, weigh them against the code, and send feedback where the author will see it. Load alongside any review of someone else's PR in a repo that uses Aviator, together with whatever code review skill the user has, and when asked what's waiting on the user's review, what a Verify review says or to comment on, re-review or approve a PR that has one."
---

# Review a PR with Verify

A Verify review (`r/<n>`) holds what the diff can't show: what the change is for, why it was built this way, and what happened when it ran. This skill covers reading that record and answering on it. How to review the code itself is up to you, the user, and any review skill they have.

$ARGUMENTS: the PR or review, and anything the user wants looked at.

## 1. Find the review

```bash
aviator sessions --repo <owner/repo> --pr <number> --json
```

If the user didn't name a PR, `aviator attention list` shows what's waiting on them.

A stack can be split over several reviews, so look up each PR you're reviewing.

- **No review:** say so in a line, and review the PR without it.
- **Not signed in:** tell the user to run `aviator login`. If they don't have the CLI or an Aviator account, review without it.
- **Posting to GitHub** through Aviator also needs the user's GitHub account connected, under Settings → Personal → Integrations.

## 2. Read it

Read [reading-and-commenting.md](../verify-submit/references/reading-and-commenting.md). It has the command for each part and how to read a result. Go in this order:

1. **Intent and criteria:** what the change is for, and what it promises.
2. **Specbits:** what the change looks like.
3. **Open decisions:** what nobody has settled.
4. **Results,** with the evidence behind any that failed or matter most.
5. **Settled decisions and comment threads:** what's already been weighed and said.

Then read the code, and note the commits you read it at: `gh pr view <number> --repo <owner/repo> --json headRefOid,baseRefOid`. The record tells you where to look, and doesn't replace looking.

## 3. Weigh it

Everything in the review is a claim, much of it written by the author's agent. Check it against the code at head.

- **Intent:** is this the right thing to build? If not, start there, since nothing further down matters as much.
- **Criteria:** would meeting all of them mean the intent was met? A gap is a finding, even when everything passed.
- **Results:** a pass is worth what it rests on. Evidence the author submitted from their own run shows what they chose to capture. An old result or none at all isn't a finding.
- **Settled decisions:** one that holds against the code is closed, so don't raise it again. One you disagree with, or the code contradicts, is a finding that says what it missed. If a person made the call, they may know something the code doesn't show, so ask the user first. Look hardest at risks an agent accepted on its own.
- **Open decisions:** answer the ones the author raised. One a reviewer raised is the author's to answer.
- **Comments:** don't repeat a point already made. Add to its thread if you have something new.

Tell the user what you found, along with the open decisions and any you'd dispute. Leave out what checked out.

## 4. Respond

Put each point where it belongs:

| About | Where |
|---|---|
| The code | A comment on the line. For code outside the diff, use the changed line that causes the problem. |
| The intent, a criterion, a scenario, a step or a piece of evidence | A thread on it |
| A point someone already raised | A reply on its thread |
| A specbit | The line of code it gets wrong, or the intent. The CLI can't open a thread on a specbit. |
| An open decision the author raised | A comment with your answer. Settle it only if the user makes the call. |
| A settled decision you doubt, or the code contradicts | A comment saying what it missed, which reopens it |
| A question the author must settle, and a later reader would need the answer to | A new open decision, titled as the question. Most reviews raise none. |

Comments go through `aviator comments apply`, and decisions through `aviator decisions apply r/<n>`, written as the `decisions` skill says. The shared reference covers who gets credit and what to watch for. Show the user every draft, with where it will go and any thread you'd resolve or reopen, and act on their yes.

`--help` may not list comments on a line yet. One looks like this:

```json
{"threads": [
  {"anchor": {"type": "line", "pr_number": 12, "path": "src/app.py", "line": 42, "commit_sha": "<headRefOid>"},
   "author": {"role": "review_agent", "model": "<model id>", "harness": "<harness>"},
   "comments": [{"body": "This can be null when the account has no plan."}]}
]}
```

- Every item needs its `author`, replies to GitHub threads included, or the comment reads as the user's own.
- Use the commits you read the diff at, not the latest ones. If the author has pushed since, a line number on the new head can point at other code.
- The line has to be in the PR's diff. For a removed line, use its old number and add `"side": "left"` and `"base_sha": "<baseRefOid>"`.
- Send a PR's line comments in batches of up to 10, apart from any other threads. Replies to GitHub threads, and resolving them, count toward the 10 too.
- Each batch posts as one GitHub review, so one bad line fails them all. Check every line against the diff before resending. A batch that failed as `unconfirmed` may already be on GitHub, so look there first.

**Leave the author's side to the author.** Don't edit the intent or criteria, waive anything, submit evidence or start a run. If one is needed, ask for it in a comment.

**Approve only when the user says to,** after the comments are up, with `gh pr review <number> --repo <owner/repo> --approve`. An approval covers the PR's latest commit, so if that isn't the one you read, read what changed and tell the user first.

**If you don't approve,** pass attention back to the author once the comments are up, since comments on the Verify review notify nobody.

## 5. Review again

When the author has answered, read the new commits, the replies and any decisions that changed. Check in the code that each fix holds, whatever the thread says. Then show the user which of the review's threads you'd resolve, and which you'd reply on or reopen because they aren't settled.
