# Acting on results and feedback

Read [reading-and-commenting.md](reading-and-commenting.md) first: how to read verdicts, evidence and threads, and how to reply.

Gather everything waiting on the author, results and feedback both. Find the cause of each before proposing anything, then bring them to the user together, with one proposal each.

## Results that aren't a pass

| Cause | Proposal |
|---|---|
| The code is wrong | Fix it. If the user accepts the gap instead, remove the criterion. |
| The criterion is wrong | Reword it, or remove it if the diff can't affect it. |
| The run broke | Its verdicts say nothing about the code. Rerun with `--force`, after fixing the preview if that's what failed. |
| The code meets the criterion, but Verify can't confirm it | Waive it. If the user wants proof, regenerate the scenarios with feedback, or use local evidence if the preview can't produce what it needs. A scenario that only skipped a step needs the feedback. |
| An invariant doesn't fit, or the user accepts the failure | Waive it, with a category. |
| A `warn` | Report it. It needs no waiver, and a fix only if it points at a real problem. |
| Still unclear | Check [Understanding verification results](https://docs.aviator.co/verify/how-to-guides/understanding-verification-results), then say so and propose leaving it. |

**Don't reword a criterion just so it passes.** If the code meets it, rewording weakens what reviewers rely on, while a waiver keeps the claim on record.

**A waiver goes out under the user's name.** Draft its justification from the evidence: why the verdict is wrong, or what stays unproven. Tell them that a waived criterion stays waived on later pushes, so a regression there goes unseen. Rewording the criterion ends the waiver, so say that too if you reword one.

Some changes, like a waiver or a removed criterion, update the result without a run. Read it again to see.

## Comments and decisions

A comment on the PR's conversation always lists as open, with `can_resolve` false. Judge it by whether it's been answered, and skip bots' status comments.

Check each point against the code. An open decision is a question the author hasn't answered, or a call a reviewer reopened.

| The point | Proposal |
|---|---|
| Right | Fix it. Once the fix is pushed, resolve the thread, or settle the decision as `fixed`. Reply instead if the thread can't be resolved. |
| Wrong, or not worth the change | Reply with the reason, and leave the thread for the reviewer to resolve. For a decision, the user's answer settles it. |
| Needs the user's call | Put the question to them, then record their answer. |

A fix can make the criteria stale, so finish with step 5 of the skill. Once everything is handled and pushed, pass attention back to the reviewer.

## Runs

A run checks every criterion again and costs the user one of their runs. The next automatic run picks up a fix anyway, so propose one only when the user wants the answer sooner. Push first, since a run checks the pushed head, then `aviator verify r/<n>`. If neither the commit nor the criteria changed, you get the last run back unless you add `--force`.

On a review with submitted evidence, a run waits for evidence from the PR's head. Read [local-evidence.md](local-evidence.md) for that, and for a verdict the evidence didn't settle.

If a run is refused because the workspace is out of runs (402) or verification is turned off (409), nothing failed. Tell the user the review is ready, with its link: comments, decisions and approval still work, and an admin can add runs or turn verification on. Other 409s are different refusals, so go by their message.
