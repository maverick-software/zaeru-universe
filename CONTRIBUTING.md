# Contributing to the Zaeru Universe

Anyone can add to this universe. Here is how a story becomes canon.

## The flow

```
You write  →  You open a submission PR  →  The canon agent checks it  →  The founder decides  →  Merged = canon
                                                      │
                                           conflict found? → revision request with citations
```

1. **Read the foundation.** Start with the [Immutable Laws](canon/foundation/laws-of-the-universe.md), the [timeline](canon/timeline/master-timeline.md) and the [place registry](canon/registry/places.yaml).
2. **Write your work.** You can publish it anywhere, at any time, as long as it is labelled *noncanonical* until it is accepted.
3. **Open a submission pull request.** Put your story in `submissions/<your-handle>/<slug>/` and fill in the pull request template.
4. **Automated canon review.** Each day the canon agent reviews open submissions. It checks your work against the laws, timeline, registry, characters and accepted stories, and posts a report that cites the specific canon involved.
5. **Revise if needed.** If there are conflicts, the report explains each one and suggests a fix.
6. **Decision.** The founder or the foundation accepts or declines. The agent only recommends.
7. **Merged means canon.** Your story moves into `canon/stories/`, and any new places, characters and events are added to the registry and the timeline.

## What gets a submission declined

- Contradicting an accepted fact, event, character or law.
- Editing or deleting existing canon files. Canon is append-only.
- Placing new events before the present edge in a way that changes known history. If your story changes the past, it belongs in a **new branch timeline** (see Immutable Laws III to V). Declare it, and it will be registered.
- Establishing any one religion, god or afterlife as objectively true (Immutable Law VI). Faiths are recorded as beliefs.
- Technology or powers with no cost, limit or way to fail (Immutable Law VII).
- Using a name from [retired-names.md](canon/registry/retired-names.md) or another existing franchise.
- Content that infringes someone else's rights.

## Reserving a period

To keep a part of history free for your story, open an issue titled `Reserve: <span> / <place>`. Reservations last 12 months.
