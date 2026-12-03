---
name: specbits
description: "Decide whether a pull request needs specbits, the short tables, notes and diagrams in its Verify review's Overview section. Write the few that help and submit them with `aviator artifacts`. Load after verify-submit creates or refreshes a session, and when the user asks for specbits, artifacts, an overview, or a diagram for a PR or review."
---

# Specbits for a Verify review

A review page's Overview section shows specbits the author's agent submitted: each is a short markdown body, a Mermaid diagram, or both. A reviewer reads them after the intent and before the diff. The CLI command for them is still `aviator artifacts`.

**Keep them minimal. Add one only when it makes the change clearer than the intent, the diff and the decisions already do.** Submitting none is a fine result. When you're unsure, leave it out and say what you considered.

## Arguments

$ARGUMENTS - Optional: the review (`r/<n>`), or what the user wants shown.

## 1. Find the review

- **Signed in:** on an auth error, tell the user to run `aviator login`.
- **Recent enough:** if `aviator artifacts --help` fails, the CLI predates the command. Tell the user to run `brew upgrade aviator-co/tap/aviator` for 0.0.38 or later, and stop.
- **The review:** `aviator sessions --repo <owner/repo> --branch <branch> --json`. With none, load the `verify-submit` skill first, then come back.
- **What's there now:** `aviator artifacts list r/<n> --json` and `aviator decisions list r/<n> --json`.

Read `aviator artifacts submit --help` before writing a file. The CLI is the source of truth for the format and limits.

## 2. Decide whether anything helps

The reader knows the codebase and has just read the intent. Read the intent, the diff against the branch's parent, and the decisions, then ask what about this change is hard to see from those. A specbit is for that, and nothing else.

Leave it out when:

- It explains why. That's a decision, and it goes on the record through the `decisions` skill.
- The intent already says it, or one diff hunk shows all of it. A hunk shows the case that changed, not the cases around it.
- It describes how the surrounding system already works.

These categories are a starting point, not a fixed list. Nothing enforces them, and different teams want to see different things in a review, so use another name when the change calls for one. They're places to look, not boxes to fill:

- **Behavior:** what the system now does in each case, as a before and after. Include the cases that stay the same when a reader would wonder about them.
- **Data model:** a table, column or contract that changed shape, as a before and after.
- **Flow:** a new or changed path between systems, services, states or actors.
- **User copy:** the strings a user can now see, by state or trigger, as a table.
- **Config changes:** new enums, flags, limits and other values a reader should know, with what each one does.
- **Security considerations:** what the change exposes, trusts or checks, and where.
- **Infrastructure:** new services, queues, jobs, buckets or permissions the change needs.

### What this repo asks for

A repo's teams can say what they want to see in reviews of their code, in guidance files. Each is markdown with a `category` and optional `paths` at the top, then prose:

```markdown
---
category: "Data model"
paths: ["migrations/**", "src/**/models.py"]
---
The table or column before and after, and whether existing rows need a backfill.
```

- **`.aviator/specbits/*.md`:** `paths` are globs from the repo root. A file without `paths` applies to every change. Read `general.md` first when it exists.
- **`<name>.specbits.md` in any directory:** `paths` are relative to that directory, and a file without them applies to everything under it. Look in the directories the change touches and their parents.

Read the files that apply to the changed files. Every one that applies counts, and none overrides another. They're more places to look, each under the `category` it names, and the question is still whether a specbit there makes this change clearer.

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
aviator artifacts submit r/<n> --file <set.json> --json
```

A submit replaces the whole set, so the file holds every specbit that should remain. Then open the review and check that each diagram rendered and each link goes where you meant.

## 5. Keep them true

After a push that changes what a specbit shows, update it and submit the whole set again, with the user's yes as in step 4. A set can be replaced but not emptied, so if no specbit helps any more, tell the user.
