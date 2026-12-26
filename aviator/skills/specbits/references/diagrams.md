# Drawing a specbit's diagram

A reviewer should get the point of a diagram in a few seconds, at the width of the review page. Most hard-to-read diagrams hold too much, so cut before you arrange.

## Limits

- **At most 8 nodes, and usually 4 to 6.** Past that, drop what the change doesn't touch, or split it into two specbits. A before and after in one diagram counts both halves.
- **Node labels of 1 to 4 words**, naming the thing: `Verify queue`, not `Verify queue that holds pending runs`. The detail goes in the body.
- **Edge labels of 1 to 3 words**, and only where the arrow isn't obvious: always on a decision's branches, rarely elsewhere.
- **One level of subgraph**, and only when a boundary matters to the change, such as two services, or to hold a before and an after. Never a subgraph around everything.
- **No colors or styles of your own** (`style`, `classDef`, `linkStyle`, `rect rgb(...)`, themes). They don't follow dark mode. The marks are the only color.

## Direction

- `flowchart LR` for up to 5 steps in a row with labels of 1 or 2 words, or 3 steps with longer ones.
- `flowchart TB` for anything longer, or a path that branches several ways. A wide diagram is scaled down to fit the page, which shrinks its text.

## Marks and icons

Mark only what the change touches. If every node is `:::new`, the marks say nothing, so leave them off and say it's all new in the title. Don't draw a legend into the diagram.

`:::new` works on a node wherever it's named, except on a state declared with a display name (`state "Timed out" as TimedOut`). Mark that one with its own line, `class TimedOut new`.

An icon helps a reader spot a kind of thing. Start a flowchart label with one: `db["fa:fa-database Runs"]`. Use them on the few nodes where they help, not on all of them. These are available, and any other name is left out of the drawing:

`bolt`, `browser`, `clock`, `cloud`, `code-pull-request`, `database`, `envelope`, `file`, `gear`, `github`, `globe`, `key`, `layer-group`, `lock`, `robot`, `server`, `slack`, `user`

## Flowchart

Too much: sentences as labels, steps the change doesn't touch, and a box around everything.

```mermaid
flowchart LR
  subgraph System
    A[User pushes a commit to the PR] -->|GitHub sends us a webhook| B[Webhook handler receives the event]
    B -->|parses the payload| C[Look up the repository]
    C -->|finds the PR| D[Load the pull request]
    D -->|compares the SHA| E{Is the head SHA different from the last run's?}:::new
    E -->|no, it is the same| F[Do nothing and return early]:::new
    E -->|yes, it is different| G[Create a new run]
    G -->|enqueues the task| H[Worker picks up the run]
  end
```

Better: the decision the change adds, and one neighbor on each side.

```mermaid
flowchart LR
  push["fa:fa-code-pull-request PR pushed"] --> changed{Head changed?}:::new
  changed -->|no| skip[Skip]:::new
  changed -->|yes| run[Start run]
```

When the path itself changed, put each version in its own subgraph. Mark what's gone with `:::removed` in the before, and what's new or changed in the after:

```mermaid
flowchart LR
  subgraph Before
    a1[PR pushed] --> a2[Start run]
  end
  subgraph After
    b1[PR pushed] --> b2{Head changed?}:::new
    b2 -->|yes| b3[Start run]
    b2 -->|no| b4[Skip]:::new
  end
```

## Sequence diagram

Use it for messages between 2 to 4 participants, up to about 8 messages. Leave out calls inside one participant. It has no marks, so put what's new in one short note.

```mermaid
sequenceDiagram
  participant A as Agent
  participant S as Aviator
  participant W as Worker
  A->>S: Submit evidence
  S-->>A: Accepted
  Note over S,W: New: waits for every file
  S->>W: Start run
```

Too much would be a participant for each class, and a message for each function call.

## State diagram

Name states the way the product does, and label a transition with what triggers it. Leave out states the change doesn't reach.

```mermaid
stateDiagram-v2
  state "Timed out" as TimedOut
  Queued --> Running
  Running --> TimedOut: 30 min
  TimedOut --> Queued: retry
  class TimedOut new
```

Too much would be every internal status value, with transitions labeled by the function that makes them.

## ER diagram

Show the tables that changed and the ones they point at, with only the columns that changed plus the keys. Quote relationship labels, since some plain words, such as `to`, are Mermaid keywords and fail to parse.

```mermaid
erDiagram
  review ||--o{ handoff : "has"
  handoff }o--|| user : "handed to"
  handoff:::new {
    int review_id FK
    int user_id FK
    timestamp expires_at
  }
```

Too much would be every column of `review` and `user`.
