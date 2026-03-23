# Thumbnail Prompt Tracker

Central place to log YouTube thumbnail experiments: prompt used, generated image, and Lleïr's verdict (liked or not).

## Structure

```
projects/thumbnail-tracker/
├── README.md                ← this file
├── assets/                  ← exported images (or references)
└── entries/                 ← one markdown file per experiment
```

Each entry file includes:

- **Date / video reference**
- **Prompt text** (exact wording fed to the image model)
- **Source photo(s)** if relevant
- **Output thumbnail(s)** with links to files under `assets/`
- **Feedback** (`liked`, `meh`, `descartado`, etc.)
- **Notes** (iteraciones pendientes, ideas, etc.)

## Workflow

1. When you craft a new thumbnail prompt, drop the final wording and any supporting notes into `entries/<slug>.md`.
2. Save the exported thumbnail image (or a downsized copy) under `assets/` and reference it from the entry.
3. Mark Lleïr's decision using the `Feedback` field.
4. Iterate. Over time this becomes a mini design library + history of what funciona.
