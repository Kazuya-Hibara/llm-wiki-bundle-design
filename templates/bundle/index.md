<!--
  TEMPLATE: a store's structural index (the full curated map of one level).
  Copy to `<store>/index.md`. Unlike hot.md, this is EXHAUSTIVE:
  it lists every direct child (page or child bundle) of this level.

  hot.md = warm entry (trigger -> pointer, size-capped).
  index.md = full map (curated, exhaustive, no size cap).
  Both exist and do different jobs. See docs/schema.md section 6.3.

  `okf_version` goes on the STORE ROOT index only. Remove it on a child index.
-->
---
title: Example Bundle
type: index
summary: One line stating what this store answers and what lives next door.
updated: 2026-01-01
okf_version: "1.0"   # store root only; a lint error on a child index
---

# Example Bundle

## Scope

One paragraph: what this store covers, and what deliberately lives in a
neighboring store instead. Set the boundary here so a reader knows when they
are in the wrong place.

## Contents

<!-- Curated and EXHAUSTIVE. Every direct child, one line each.
     Links may be [[wikilink]] or [text](path). A child bundle links to its index.md. -->

- [[topic-a]] — what this page answers
- [[topic-b]] — what this page answers
- [reference/values](reference/values.md) — the lookup table for X
- [child-bundle/index](child-bundle/index.md) — the sub-area covering Y (a child bundle)

## Quick index by task (optional, curated)

<!-- An optional helper section: route common tasks straight to a page.
     Add helper sections freely; they make a good index a copyable exemplar. -->

- doing X -> [[topic-a]]
- debugging Y -> [child-bundle/index](child-bundle/index.md)

## Related (optional)

- [[../index|Parent map]]
- a sibling store that this one cross-links to

<!-- A non-root index ends with a parent backlink:
     ↑ [[../index.md|Parent]]
     The store root index (this template) omits it. -->
