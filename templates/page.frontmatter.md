<!--
  TEMPLATE: a knowledge page (page/v1 frontmatter).
  Copy for any non-reserved knowledge page. Reserved files
  (index.md, hot.md, log.md, README.md, BRAIN.md, _* dirs) do NOT use this.

  Required: title, type, summary, updated.
  Everything else is recommended or store-local and may be omitted.
  See docs/schema.md section 7.
-->
---
# --- required ---
title: Descriptive Page Title
type: pattern            # a value from THIS store's _meta/taxonomy.md (no global enum)
summary: One line, <= 200 chars, stating this page's answer. This feeds the generated index.
updated: 2026-01-01

# --- recommended (format-checked if present, fine to omit) ---
tags: [function:example, layer:pattern, altitude:playbook]   # faceted axis:value only
created: 2026-01-01
sources: ["[[_sources/2026-01-01-source-name]]"]             # required in practice for ingested pages
half_life: durable       # `durable` (Port-level) or `<N>d` (14-90d, Adapter-level)
evidence: robust         # robust | mixed | myth  (claim robustness, separate from source quality)
aliases: ["alternate name"]

# --- store-local extensions (add freely; keep the required four) ---
# role: ...
# status: ...

# --- optional judgment layer (only if this store has a BRAIN.md) ---
# brain:
#   applies_when:
#     - "the observable cue that makes this page apply"
#   fails_when:
#     - "where following this backfires <-#anchor-in-this-page"
#   weight: strong        # core | strong | situational | niche
#   axes: [example-axis]
---

# Descriptive Page Title

Body starts here. One topic per page. Keep it focused enough that the `summary:`
above is a fair one-line stand-in, so an agent can decide from the summary alone
whether to read the whole page.

## Related

<!-- Cross-links are bidirectional by convention: if you link a page here,
     add a link back from that page. The linter flags one-directional links. -->

- [[a-related-page]] — why it relates
- [[another-page]] — why it relates
