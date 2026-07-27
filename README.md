# LiftLog Community Programs

Curated program catalog for the LiftLog iOS app. The app fetches `catalog.json` and
shows these programs in the **Community Programs** section on the Home page.

## Submitting a program

In LiftLog: open your program → **Share as JSON** → send the JSON to the maintainer.
Programs are added by commit after a quick review.

## catalog.json format

```json
{
  "programs": [
    {
      "id": "unique-slug",
      "name": "Program Name",
      "author": "Your Name",
      "days": [ { "name": "Day 1", "focus": "…", "exercises": [ { "name": "…", "sets": 4, "reps": "6-8", "rest": "2 min" } ] } ]
    },
    {
      "id": "unique-run-slug",
      "name": "Interval Run",
      "author": "Your Name",
      "kind": "run",
      "intervals": [ { "type": "run", "durationSec": 120, "label": "Run 1/8" } ]
    }
  ]
}
```

Lift programs use `days`; run programs use `intervals` (single session) or `weeks`.
