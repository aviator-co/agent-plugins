# Stacked PRs

A review can hold up to 10 consecutive PRs of a stack. It has one intent and one criteria list for all of them, and Verify runs once, on the top PR. A stack can be split over several reviews.

## Choose the review

Go up the stack from the bottom. Each PR joins the review of the PR below it, unless:

- One intent wouldn't describe them both.
- Each could be verified and merged on its own. PRs that are only exercised through the ones above them (tables, then the service, then the UI) belong together.
- One of them isn't the user's.
- The review below is full, or can't take it.

Look up the PR below with `aviator sessions --repo <owner/repo> --pr <number> --json` (`--branch` before it has a PR), then `state` in `aviator show r/<n> --json`. Look up the user's PRs above it too (`gh pr list --base <branch>`, repeated).

| The review below | Can it take this PR? |
|---|---|
| `draft` | Yes. |
| `active` | Yes, but adding cancels its running verification and holds every PR's check until it runs again. |
| No `state`, a regular one-PR review | Yes, with the same cost as `active`. It becomes a ready review that holds a stack. |
| Archived | No. `state` is `archived`, or missing on a regular review that `aviator sessions --pr <number> --status active` no longer lists. |
| Submitted with `--external-evidence` | No, whatever its state. |

Ask the user once, in its own message, with your recommendation and what it costs. "This builds on #12, which is in r/42. Add it there, or start a new review?" When nothing in the stack has a review yet, propose the whole grouping: "I'd put #1 to #3 in one review and #4 in its own. OK?" Wait for the answer before creating a branch, writing code or drafting anything. With no user present, give each PR its own review.

A new review that will hold one PR is a normal submission. One that will hold several starts as a draft.

## Write for the whole review

The intent and criteria cover every PR in the review: the diff from the lowest PR's base to the top PR. Leave out what a review lower in the stack already covers.

Every change to which PRs a review holds sends the **full** intent and criteria again, with the `version` you read them at. So each time: read them with `aviator show r/<n> --json`, rewrite them for the PRs it will hold, fix conflicts and duplicates, and show the user the result with the title and the specbits. A specbits submit replaces the review's whole set, so the `specbits` skill starts from the set the review has and drafts the full one for the PRs it will hold. Choosing which PRs go where isn't a yes to the text. With several reviews, show each one under its PRs, so a criterion in the wrong review stands out. If the version is refused, read again and redo it.

**Title:** give a review a `--title` when it holds, or will hold, several PRs. Otherwise it's titled after its whole intent. Write it like a PR title for the whole change, under 60 characters. It sticks, so send a new one only when what the review is about changes. A one-PR review takes its PR's title, so leave `--title` off. If a review with a title you sent goes down to one PR, send that PR's title.

## Start a stacked review

1. Submit the lowest PR's branch with `aviator verify --draft --title "..."` and the usual flags. `--draft` works though `--help` doesn't list it. A draft never runs.
2. Check that `state` is `draft`. If it isn't, stop and tell the user: the branch now has a review that isn't the draft you need.
3. Open that PR, then add the others as they open. Several can go in one `add`, in any order. Hook reminders to submit their branches don't apply, since they join this review.
4. Show the user the PRs, title, intent, criteria and specbits, and on their yes run `aviator verify ready r/<n>`. This starts no run.

With local evidence, still use `--draft`, not `--external-evidence`. Once every PR is in, capture at the top PR's head and submit that instead of running `ready`: the submission makes the review active.

If all the PRs are already open, `aviator verify add --new` creates a ready review for them in one call.

## Change a review's PRs

Each PR's `Review:` line has to name the review it's in now. On a draft, the line alone adds the PR but leaves the intent and criteria as they were, so use `add`. On a ready or regular review, the line alone adds nothing.

**Add:** `aviator verify add r/<n> --pr <number>`. On a draft, the user's yes can wait for `ready`. A ready or regular review has no later step, so get it before the `add`, then propose a run.

**Remove:** restack the PRs above it first, then `aviator verify remove r/<n> --pr <number>`, with the intent and criteria for the PRs that stay, and the specbits without the ones about the removed PR. Get a yes even if none of them changed. Then delete the `Review:` line and the blank line after it from the removed PR's body, or editing that body later could add it back to a draft. A PR closed without merging blocks its review until it's reopened or removed.

**Split:** the PRs that r/<n>'s intent, criteria and decisions are mostly about keep r/<n>, since its decisions and history stay there. Ask if it's close. Write the title, intent, full criteria and specbits for both sides from their own diffs, and show the user both before running anything. Then:

1. `aviator verify remove r/<n>` with the PRs that move, and the text for the ones that stay.
2. `aviator verify add --new --from r/<n>` with the PRs that move, and theirs. It's ready straight away, so propose a run.
3. Point each moved PR's `Review:` line at the new review.

After any of these, submit the specbits the user saw, for every review that changed, since nothing was pushed to prompt it.

## What the server refuses

- A PR in two reviews. It has to be removed from the first.
- PRs that don't form one chain, each based on the one below and containing its head. Two PRs on the same parent can't share a review.
- Removing a review's last PR. A review can't be deleted: it's archived once all its PRs are merged or closed, and reopening one doesn't bring it back, so give that PR a new review.
- `ready`, `draft` and `remove` on a regular review.

`aviator verify draft r/<n>` takes a ready review back to draft, to regroup it. A run in progress still finishes.

When a change is refused, say why, name the review the PR is already in, and stop. Don't restack or retarget PRs to make it fit unless the user asks, and never rewrite the branch of a PR in a ready review.
