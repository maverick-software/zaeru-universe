# Character Records

One file per character: `canon/characters/<id>.md`. The founding characters will be added in the next foundation pass.

Each record starts with this front matter, which the review agent checks:

```yaml
---
id: aurel-vane            # unique, never reused
name: Aurel Vane
status: canon             # draft | canon
born: 1204 AL             # or "unknown"
died: null                # set once and never changed (Law IV)
home: aurendal            # an id from canon/registry/places.yaml
affiliations: []
first_appearance: stories/0001-...
---
```

**Rules:**
- A dead character stays dead (Law IV). `died` can be set once and never cleared.
- Facts established in accepted stories go in a **Canon facts** list with their source. They can be added to, never edited.
