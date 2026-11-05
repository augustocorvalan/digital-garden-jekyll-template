---
---

Pages for shows the artist curated (currently all at Sleepwalker Collective). Each show is its own page, and `sleepwalker-collective.md` is the central page that lists them.

A show page uses `layout: exhibit`:

```yaml
---
layout: exhibit
title: Show Title
description: artist name or short tagline     # shown on the home page card
created_at: 2025-07-19                         # opening date; sorts the home cards (newest first), shown as a year
gallery_name: Sleepwalker Collective
gallery_location: Baltimore, MD
gallery_url: /sleepwalker-collective           # links the show back to the central page
show_date: July 19–25, 2025
show_home: true                                # list it on the home page (Curation section)
thumbnail: /assets/images/<slug>/<slug>-thumbnail.jpg   # 800×1067
images:
    - /assets/images/<slug>/<slug>-01.jpg
---

Description of the show. Link back with <a class="internal-link" href="/sleepwalker-collective">Sleepwalker Collective</a>.
```

When adding a show: also add it to the "Shows" list in `sleepwalker-collective.md` and a row to `_data/cv/curation.csv`.
