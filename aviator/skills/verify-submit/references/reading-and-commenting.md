# Reading and commenting on a review

For both sides of a review, its author and its reviewers.

## What a review holds

```bash
aviator sessions --repo <owner/repo> --pr <number> --json   # the PR's review, whoever made it
aviator show r/<n> --json             # intent, criteria, the PRs it holds
aviator specbits list r/<n> --json    # diagrams and tables of the change
aviator decisions list r/<n> --json   # `decisions show r/<n> <id>` has one's thread
aviator comments list r/<n> --json    # threads from Aviator and from GitHub
aviator results r/<n> --json          # verdicts
aviator scenarios r/<n> --json        # what Verify ran, and the evidence it captured
aviator evidence <id> -o <file>       # one piece of evidence
```

Run them as written, not in a shell loop over their names, which zsh doesn't split into words. Fetch every page of a list. A command that failed tells you nothing, so never report it as an empty part of the review. If a comments list has no `github_synced_at`, GitHub's comments haven't been copied yet: list again shortly, or read them with `gh`.

## Reading results

- **Which commit.** Compare the result's commit with the PR's head, or with the top PR's head when the review holds a stack. A push doesn't start a run, so a result behind the head is normal.
- **Whether it finished.** `pending`, `in_progress` and `deferred` runs have no verdicts yet. A `deferred` one is waiting for the commit's invariants to be selected, and starts on its own.
- **Whether there is one.** With verification off, set to manual, or on a draft, a review has no results and is still ready to review.
- **What a verdict rests on.** `evidence_ids` names the evidence it cited. Open that evidence, since `reason` is only the verifier's view. A criterion a scenario covers that cites none was judged from the code alone, so say so.
- **`warn` doesn't block the merge.** A waived criterion wasn't proven: someone accepted it, and the waiver says why.

## Commenting

`aviator comments apply --help` has the format. It replies to, resolves and opens threads on the parts of a review, and replies to GitHub's threads, posting there under the user's account.

- **Show the user every comment first.** It goes out under their name.
- **Credit whoever wrote it,** with an `author` on every new comment, replies to GitHub included. You are `coding_agent` when the change is yours, and `review_agent` when you're reviewing someone else's, with your model, harness and the skills that shaped it. A comment you drafted is yours even after the user approves it. `person` is for what the user said or decided.
- **A decision's thread goes through the `decisions` skill.** A comment on a settled decision reopens it, and nobody is notified, so do it on purpose and tell the user to let the other side know.
- **If the server refuses something here,** it may be older than the CLI, as on a self-hosted instance. Posting through `gh` instead makes the comment read as the user's own, so ask first.

## Passing attention

A PR's attention says who acts next. It moves by itself when someone comments, reviews or approves on GitHub. It doesn't when they only comment on the Verify review, answer a decision or push a fix. If you're done and it's still with the user (`aviator attention r/<n>`), pass it on:

```bash
aviator attention r/<n> --set <reviewer> --remove me   # author, to whoever raised the points
aviator attention r/<n> --author --remove me           # reviewer, back to the author
```
