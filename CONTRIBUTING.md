# Contributing to the Zaeru Universe

Anyone can add to this universe. Here is how a story becomes canon.

## The flow

```
You propose new content  →  Submit (PR or another approved channel)  →  Review team / AI agent checks and fits it to canon
        →  Foundation approves  →  Incorporated into the repo  →  NOW it may be used in published works
                         │
              conflict found? → revision request with citations
```

**The key rule:** you may publish works that use **only what is already in this repository**. Anything new, whether a character, place, species, technology, event or prequel history, must be **submitted, approved and incorporated first**. Until then, it is not lawful to use it in a published work.

1. **Read the foundation.** Start with the [Immutable Laws](canon/foundation/laws-of-the-universe.md), the [timeline](canon/timeline/master-timeline.md) and the [place registry](canon/registry/places.yaml).
2. **Draft privately.** Write and workshop freely, but don't publish anything containing new content yet.
3. **Submit.** Open a pull request with your content in `submissions/<your-handle>/<slug>/` and fill in the template, or use another channel the Foundation has approved.
4. **Canon review.** Each day the review team or canon agent reviews open submissions. It checks your work against the laws, timeline, registry, characters and accepted stories, and posts a report that cites the specific canon involved.
5. **Revise if needed.** If there are conflicts, the report explains each one and suggests a fix.
6. **Fitting it in.** The reviewers may adapt your content (renaming, trimming or adjusting details) so it fits the universe and follows the laws. You'll see the proposed incorporated version before it is merged.
7. **Decision.** The Foundation approves or declines.
8. **Incorporated means usable.** Your content is merged into `canon/`, and the registry and timeline are updated. From that moment **anyone**, including you, may use it. Use the incorporated version, which may differ from what you submitted.

## Prequels

You can submit content set **before** the present edge, such as the history of a fallen kingdom or a character's youth. It must not contradict anything already in canon, and it goes through the same approval.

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
