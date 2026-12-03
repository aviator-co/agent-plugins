---
name: specbits
description: "Decide whether a pull request needs specbits, the short tables, notes and diagrams in its Verify review's Overview section that show a reviewer what the change looks like. Write the ones that help and submit them with `aviator specbits`. Load after verify-submit creates or refreshes a session, and when the user asks for specbits, an overview, or a diagram for a PR or review."
---

# Specbits for a Verify review

A review page's Overview section shows specbits the author's agent submitted: each is a short markdown body, a Mermaid diagram, or both. A reviewer reads them after the intent and before the diff.

**A specbit shows what the change looks like. The why is already in the intent and the decisions. Add one wherever it makes the change easier to understand than those and the diff already do.** Keep each one small.

## Arguments

$ARGUMENTS - Optional: the review (`r/<n>`), or what the user wants shown.

## 1. Find the review

- **Signed in:** on an auth error, tell the user to run `aviator login`.
- **Recent enough:** if `aviator specbits --help` fails, the CLI predates the command. Tell the user to run `brew upgrade aviator-co/tap/aviator` for 0.0.41 or later, and stop.
- **The review:** `aviator sessions --repo <owner/repo> --branch <branch> --json`. With none, load the `verify-submit` skill first, then come back.
- **What's there now:** `aviator specbits list r/<n> --json` and `aviator decisions list r/<n> --json`.

Read `aviator specbits submit --help` before writing a file. The CLI is the source of truth for the format and limits.

## 2. Find what helps

The reader knows the codebase and has just read the intent. With the intent, the decisions and the change itself in mind, ask what about this change is hard to see from those. A specbit is for that. Read the diff against the branch's parent when the conversation doesn't already hold the change.

When the conversation holds material already shaped for a person, such as a design doc, or a diagram or table the user asked for or accepted, look there first. It has to pass the same test as anything else, match the code at head, and be cut down to what this review covers. With nothing like that in the conversation, don't go looking for it.

Leave it out when:

- It explains why. That's a decision, and it goes on the record through the `decisions` skill. A before and after shows the change, so it isn't a why.
- The intent or the criteria already say it, or one diff hunk shows all of it. A hunk shows the case that changed, not the cases around it.
- It describes how the surrounding system already works. The before half of a before and after is there to show the change, so keep only the context the change touches.

These categories are a starting point, not a fixed list. Nothing enforces them, and different teams want to see different things in a review, so use another name when the change calls for one. They're places to look, not boxes to fill:

- **Behavior:** what the system now does in each case, as a before and after. Include the cases that stay the same when a reader would wonder about them.
- **Data model:** a table, column or contract that changed shape, as a before and after.
- **Flow:** a new or changed path between systems, services, states or actors.
- **User copy:** the strings a user can now see, by state or trigger, as a table.
- **Config changes:** new enums, flags, limits and other values a reader should know, with what each one does.
- **Security considerations:** what the change exposes, trusts or checks, and where.
- **Infrastructure:** new services, queues, jobs, buckets or permissions the change needs.

### What this repo asks for

A repo's teams can say what they want to see in reviews of their code, in guidance files. `aviator specbits guidance --json` prints the ones that apply to the files this branch changed. On a stacked branch, pass `--base <parent>`.

Each is a place to look, under the `category` it names, and the question is still whether a specbit there makes this change clearer. Its `--help` has the file format, for when the user asks to add guidance.

When nothing helps, tell the user that in a line and stop.

## 3. Write them

Keep each one small enough to take in at a glance. Specbits start collapsed, so the title carries the weight.

- **`title`:** what it shows, specific to this change.
- **`category`:** the tab it sits under. Use one from the list above when it fits, or your own.
- **`body`:** a table, or a few sentences.
- **`diagram`:** Mermaid source, only when a picture is clearer than a table or a sentence. Draw the change at the level a reader thinks in: systems, services, states, actors. A diagram that walks from function to function is the diff redrawn, so don't submit one. Draw what the PR adds or changes plus the one neighbor on each side, and mark nodes with `:::new`, `:::changed` and `:::removed`.
- **File links go inline, on the phrase they support.** Write `[polls every 2s for 20s](frontend/src/components/QueueButton.tsx:165-180)`, with the target as `path`, `path:40` or `path:40-48` from the repo root. The page links to that file in the PR's diff when `head_sha` is the PR's head and the PR changed the file, and to the file at the commit otherwise. On a review that covers a stack, only the PR at the specbits' commit gets diff links. Link the few places a reader would jump to, and leave `references` out.
- **`head_sha`:** `git rev-parse HEAD` of the branch. Without it no link goes to the diff.
- **`pr_numbers`:** only on a review that covers several PRs, to name the PR a specbit is about.
- **`summary`:** leave it out unless several specbits need a sentence to frame them.
- **`author`:** you, as `coding_agent`, with your model id, harness name, and the skills loaded this session that shaped the specbits. Don't list this skill.

Leave out secrets, customer names and production data.

## 4. Show the user, then submit

Show each specbit's category and title with one line on what it clarifies, and the body or diagram source in full. Ask "Anything to change before I submit these?" and submit on an explicit yes. With no user present, submit nothing and report the drafts.

```bash
aviator specbits submit r/<n> --file <set.json> --json
```

A submit replaces the whole set, so the file holds every specbit that should remain. Then open the review and check that each diagram rendered and each link goes where you meant.

## 5. Keep them true

After every push, submit the whole set again with the new `head_sha`, so its links follow the PR's head. Check that each link's lines still point at the same code. When the push changes what a specbit shows, update it first, with the user's yes as in step 4. A resubmission that changes only `head_sha` and line numbers doesn't need one. A set can be replaced but not emptied, so if no specbit helps any more, tell the user.
