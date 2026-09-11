<!--
  TEMPLATE: a store's hot index (warm index).
  In a real store this file is named `hot.md`, not README.md.
  It is placed here as a copyable skeleton. Copy it to `<store>/hot.md`,
  fill in the curated zone, and let the maintenance lane own the AUTO zones.

  Doctrine: docs/hot-index-doctrine.md   Contract: docs/schema.md section 1
  Budget: <= 200 lines / 25 KB. Entries are trigger -> pointer, not summaries.
-->
---
schema: hot-md/v1
store: bundle-example
updated: 2026-01-01        # a script stamps this; do not hand-edit
half_life: 90d            # past this, the sweep flags the store for review
summary: One line describing what this store is for.
---

# Example Bundle — hot

## What's here (curated)

<!-- Each entry: a trigger condition, then a pointer. Say WHEN to go there, then point.
     Do not summarize the page's contents here (that duplicates the page and rots). -->

- when you need <the thing this store is best at> -> [[topic-a]] — one-line note
- when <a common situation> comes up -> [[topic-b]] — one-line note
- for <a lookup you do often> -> [reference/values](reference/values.md)

## Start here (curated)

- new to this store? read [[index]] for the full map
- the deepest, most-reused page is [[topic-a]]

<!-- AUTO-ADDED:BEGIN -->
<!-- A maintenance lane appends promotion candidates here (append-only).
     A tidy pass later promotes them into the curated zone above, or deletes them. -->
<!-- AUTO-ADDED:END -->

<!-- AUTO:BEGIN -->
## Recent activity (auto)
<!-- Regenerated from git / log by the maintenance lane. Do not hand-edit. -->
- 2026-01-01: example — most recent change, summarized (src: git)

## Children (auto)
<!-- Links to child stores' hot indexes with freshness. Regenerated. Do not hand-edit. -->
- [child-bundle/hot.md](child-bundle/hot.md) — one-line summary (updated: 2026-01-01, fresh)
<!-- AUTO:END -->
