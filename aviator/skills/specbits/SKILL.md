---
name: specbits
description: "Decide whether a pull request needs specbits, the short diagrams, tables, images and notes in its Verify review's Overview section that show a reviewer what the change looks like. Write the ones that help and submit them with `aviator specbits`. Load after verify-submit creates or refreshes a session, and when the user asks for specbits, an overview, or a diagram for a PR or review."
---

# Specbits for a Verify review

A review page's Overview section shows specbits the author's agent submitted: each is a Mermaid diagram or an image, a short markdown body, or one of the two with a body. A reviewer reads them right after the intent, and ideally never needs the diff.

**A specbit shows what the change looks like, so a reviewer can understand it without reading the diff. Add one wherever it shows something the intent doesn't already say.** The Overview is the first place a reviewer looks, so a specbit can show something the criteria or the decisions also cover. Keep each one small, and let how many there are follow how complex the change is: one short diagram or table can be the whole Overview of a simple change, and a complex one takes several.

## Arguments

$ARGUMENTS - Optional: the review (`r/<n>`), or what the user wants shown.

## 1. Find the review

- **Signed in:** on an auth error, tell the user to run `aviator login`.
- **The review:** `aviator sessions --repo <owner/repo> --branch <branch> --json`. With none, load the `verify-submit` skill first, then come back.
- **What's there now:** `aviator specbits list r/<n> --json` and `aviator decisions list r/<n> --json`.

Read `aviator specbits submit --help` before writing a file. The CLI is the source of truth for the format and limits.

## 2. Find what helps

The reader knows the codebase and has just read the intent. With the intent and the change itself in mind, ask what a reviewer would have to read the diff to find out. A specbit is for that. Read the diff against the branch's parent when the conversation doesn't already hold the change.

When the conversation holds material already shaped for a person, such as a design doc, or a diagram or table the user asked for or accepted, look there first. It has to pass the same test as anything else, match the code at head, and be cut down to what this review covers. With nothing like that in the conversation, don't go looking for it.

Leave it out when:

- It explains why. That's a decision, and it goes on the record through the `decisions` skill. A before and after shows the change, so it isn't a why, and neither is what a decision led to: the values a flag takes, the cases a rule now covers.
- The intent already says it.
- It describes how the surrounding system already works. The before half of a before and after is there to show the change, so keep only the context the change touches.

These categories are a starting point, not a fixed list. Nothing enforces them, and different teams want to see different things in a review, so use another name when the change calls for one. They're places to look, not boxes to fill:

- **Behavior:** what the system now does in each case, as a before and after. Include the cases that stay the same when a reader would wonder about them.
- **Data model:** a table, column or contract that changed shape, as a before and after. Draw models and how they relate as an ER diagram.
- **Flow:** a new or changed path between systems, services, states or actors, or through a set of decisions, drawn.
- **User copy:** the strings a user can now see, by state or trigger, as a table.
- **Config changes:** new enums, flags, limits and other values a reader should know, with what each one does.
- **Security considerations:** what the change exposes, trusts or checks, and where.
- **Infrastructure:** new services, queues, jobs, buckets or permissions the change needs.

### What this repo asks for

A repo's teams can say what they want to see in reviews of their code, in guidance files. `aviator specbits guidance --json` prints the ones that apply to the files this branch changed. On a stacked branch, pass `--base <parent>`.

Each is a place to look, under the `category` it names, and the question is still whether a specbit there makes this change clearer. Its `--help` has the file format, for when the user asks to add guidance.

When nothing helps, tell the user that in a line, with what you considered, and stop. Never skip specbits without saying so.

## 3. Write them

Keep each one small enough to take in at a glance. Specbits start collapsed, so the title carries the weight.

- **`title`:** what it shows, specific to this change.
- **`key`:** your own short name for the specbit, such as `retry-flow`, unique in the set. Reviewers' comments follow a specbit by its key, so it stays the same when the title or category changes. Leave it out if `submit --help` doesn't list it.
- **`category`:** the tab it sits under. Use one from the list above when it fits, or your own.
- **The form follows the shape of what it shows.** Draw it when it has an order, branches or connections: steps and decisions as a flowchart, messages between services or actors as a sequence diagram, a lifecycle as a state diagram, models and their relations as an ER diagram. Use a table for separate cases a reader looks up, such as copy, values and fields. Use an image for what the change looks like on screen.
- **`diagram`:** Mermaid source. Draw what a reader would name: systems, services, states, actors, decisions and their outcomes. A decision flow is worth drawing even when one function holds it, but never draw which function calls which, since that's the diff redrawn. Draw what the PR adds or changes plus the one neighbor on each side, and mark nodes with `:::new`, `:::changed` and `:::removed`. A sequence diagram has no such marks, so say what's new in a note. When the path itself changed, draw the before and the after side by side in one diagram, or as two specbits when one would be too much to take in.
- **`image`:** a picture a diagram can't draw, such as the screen the change produces. `{"file": "<path>", "alt": "..."}` uploads a PNG, JPEG or WebP file. `{"evidence_id": <id>, "alt": "..."}` shows a screenshot already on the review, with its id from `aviator scenarios r/<n> --json`. Write `alt` as what the image shows. Never draw in an image what Mermaid can draw, since a reviewer can't comment on a line of it or follow a link from it. Leave it out if `submit --help` doesn't list it.
- **`body`:** a few sentences or a table. Beside a diagram or an image, it holds what that can't: the copy, the values, the file links. Never repeat a diagram as rows. Define a term the first time the body uses it, when a reader outside the change wouldn't know it.
- **File links go inline, on the phrase they support.** Write `[polls every 2s for 20s](frontend/src/components/QueueButton.tsx:165-180)`, with the target as `path`, `path:40` or `path:40-48` from the repo root. When a PR of the review changes the file, the link opens that file in the review's Code page; otherwise it opens the file at the specbits' commit. Link the few places a reader would jump to, and leave `references` out.
- **`head_sha`:** `git rev-parse HEAD` of the branch: the commit the line numbers refer to, and the commit other files open at.
- **`pr_numbers`:** only on a review that covers several PRs, to name the PR a specbit is about. When several PRs change a linked file, the link opens the diff of the one named here, else the one whose head is `head_sha`, else the one highest in the stack.
- **`summary`:** leave it out unless several specbits need a sentence to frame them.
- **`author`:** you, as `coding_agent`, with your model id, harness name, and the skills loaded this session that shaped the specbits. Don't list this skill.

Leave out secrets, customer names and production data.

## 4. Show the user, then submit

Show each specbit's category and title with one line on what it clarifies, and the body or diagram source in full. Ask "Anything to change before I submit these?" and submit on an explicit yes. With no user present, submit nothing and report the drafts.

```bash
aviator specbits submit r/<n> --file <set.json> --json
```

A submit replaces the whole set, so the file holds every specbit that should remain, each with the `key` that `list --json` shows for it. Then open the review and check that each diagram rendered, each image loaded and each link goes where you meant.

## 5. Keep them true

After every push, submit the whole set again with the new `head_sha`, so its line numbers match the PR's head. Keep each specbit's `key`, and give a new one only to a specbit that shows something else. Check that each link's lines still point at the same code, and that every row and number still matches it. When the push changes what a specbit shows, update it first, with the user's yes as in step 4. A resubmission that changes only `head_sha` and line numbers doesn't need one. A set can be replaced but not emptied, so if no specbit helps any more, tell the user.
