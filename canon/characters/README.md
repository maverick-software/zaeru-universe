# Character Records

One file per character: `canon/characters/<id>.md`. The founding characters will be added in the next foundation pass.

Each record starts with this front matter, which the review agent checks:

```yaml
---
id: aurel-vane            # unique, never reused
name: Aurel Vane
status: canon             # draft | canon
timeline: prime           # an id from canon/registry/timelines.yaml
born: 1204 AL             # or "unknown"
died: null                # set once and never changed (Immutable Law III)
home: aurendal            # an id from canon/registry/places.yaml
affiliations: []
first_appearance: stories/0001-...
---
```

**Rules:**
- A character's death in a timeline is permanent in that timeline (Immutable Law III). `died` can be set once and never cleared. The same person may exist in a branch timeline, filed as a separate record with a `timeline:` field.
- Facts established in accepted stories go in a **Canon facts** list with their source. They can be added to, never edited.
