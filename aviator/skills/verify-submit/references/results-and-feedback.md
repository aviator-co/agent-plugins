# Acting on results and feedback

Read [reading-and-commenting.md](reading-and-commenting.md) first: how to read verdicts, evidence and threads, and how to reply.

Gather everything waiting on the author, results, feedback and edits to the title or intent. Find the cause of each before proposing anything, then bring them to the user together, with one proposal each.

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

## Edits to the title and intent

Anyone in the workspace can change a review's title and intent on its page. Each edit shows up as its own comment thread by whoever made it, on `session` for the title or `intent` for the intent. It opens with "Edited the title." or "Edited the intent.", then the text **Before** and **After**. An open one hasn't been acted on. With several open, read them oldest to newest, and act on the text the review has now (`aviator show r/<n> --json`).

**When the user made the edit,** treat it like a comment from them, with these differences:

- **The new text is settled.** They wrote it, so don't reword it or send your own version over it. If the code can't do what it says, ask them.
- **Take their voice from it.** Compare before with after: what they cut, the words they swapped, how long and how formal it is now. Write that way from then on, in criteria, decisions, specbits, comments and the PR's title and description, and redo any draft you haven't sent. Text already sent can stay unless they ask.
- **Work out what it changes.** Compare the new intent with the code, the criteria and the PR's description. Propose the code changes it asks for and the criteria that no longer fit. An edit that only rewords needs neither, so say that.
- **Flag what got lost.** If the edit drops or blurs something the old text said and it still matters, such as a limit, a case or a reason, don't put it back yourself. Say what's missing and ask whether that was meant, in a reply on the edit's thread. Raise it as an open decision instead when the code or the criteria depend on the answer. Leave out wording they plainly cut on purpose.

**When someone else made it,** treat it like a reviewer's comment. Show the user the before and after, and propose keeping the new text, along with what it changes, or putting the old text back. Don't take your voice from it.

Resolve the threads you read once what they asked for is pushed and the criteria match, or right away if they only reworded. Leave one open while a question on it is unanswered. One that appeared since is a new edit.

## After a fix

A fix can make the criteria stale, so finish with step 5 of the skill. Once everything is handled and pushed, pass attention back to the reviewer.

## Runs

A run checks every criterion again and costs the user one of their runs. The next automatic run picks up a fix anyway, so propose one only when the user wants the answer sooner. Push first, since a run checks the pushed head, then `aviator verify r/<n>`. If neither the commit nor the criteria changed, you get the last run back unless you add `--force`.

On a review with submitted evidence, a run waits for evidence from the PR's head. Load `verify-evidence` for that, and for a verdict the evidence didn't settle.

If a run is refused because the workspace is out of runs (402) or verification is turned off (409), nothing failed. Tell the user the review is ready, with its link: comments, decisions and approval still work, and an admin can add runs or turn verification on. Other 409s are different refusals, so go by their message.
