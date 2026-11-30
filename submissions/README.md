# Submissions

Put new work here, in its own folder:

```
submissions/<your-github-handle>/<story-slug>/
    story.md        # the work itself
    canon.yaml      # what it adds: places, characters, events, timeline span
```

The `canon.yaml` file tells the canon agent exactly what you're claiming, so it can check it:

```yaml
title: ""
timeline: prime                # or a branch id; or "new-branch" if your story opens a rift
timeline_span: "1240 AL – 1241 AL"
reserved_period: null          # the reservation issue number, if you have one
new_places:
  - { id: "", name: "", level: town, parent: aurendal }
new_characters:
  - { id: "", name: "", born: "", home: "" }
existing_canon_used: []        # ids of places, characters or stories you build on
new_events:
  - { date: "", event: "" }
```

See [CONTRIBUTING.md](../CONTRIBUTING.md) for the full process.
