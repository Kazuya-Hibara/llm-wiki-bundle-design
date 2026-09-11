# Schema — the machine contracts

This is the machine-facing side of the design. Five small contracts turn a pile of Markdown into something a script can maintain and a linter can check. The rule of authority is simple: **this document is the source of truth.** If a script drifts from a contract here, fix the script.

The contracts are orthogonal. Three of them are index machinery (state, ledger, hot-index zones); two are conventions for how a store and its pages are laid out. An optional sixth adds a judgment layer.

| Contract | Governs | Written by |
|---|---|---|
| `hot-md/v1` | each store's `hot.md` — the warm index, zoned | humans / a tidy pass (curated) + a maintenance lane (auto zones) |
| `store-state/v1` | per-store machine state | scripts only, in a central state directory |
| `ledger/v1` | which stores exist (membership SSOT) | curated by hand |
| `bundle/v1` | a store's on-disk layout | authored per store |
| `page/v1` | knowledge-page frontmatter | the compile step + authors |
| `brain/v1` (optional) | a per-store judgment-axis layer | a dedicated extraction pass |

Paths below use placeholders. `<vault>` is the root that holds all stores. `<atlas>` is the covering index directory. `<store-id>` is a store's stable id in the ledger. `example-bundle` stands in for any real store name.

---

## 1. `hot-md/v1` — the hot-index contract

A store's `hot.md` is its always-loaded warm index. The contract splits it into zones so an automated lane can regenerate part of it without touching what a human curated.

### 1.1 Frontmatter

```yaml
---
schema: hot-md/v1
store: <store-id>
updated: 2026-01-01      # a script stamps this; do not hand-edit
half_life: 90d           # past this, the sweep flags it for review
summary: <one-line description of this store>
---
```

`updated` is a field only a script writes. After a human edits the curated part, the value is briefly stale; the next sweep repairs it.

### 1.2 Body structure (top to bottom)

```markdown
# <store name> — hot

## What's here (curated)
- <trigger condition> -> [<pointer>](path) — one-line summary
  (entry form is "trigger + pointer", not a list of summaries)

<!-- AUTO-ADDED:BEGIN -->
- <entry a maintenance lane promoted here> (auto-added 2026-01-01)
<!-- AUTO-ADDED:END -->

<!-- AUTO:BEGIN -->
## Recent activity (auto)
- 2026-01-01: <recent change, summarized> (src: git / log)
## Children (auto)
- [<child store>/hot.md](child/hot.md) — one-line summary (updated: X, fresh|stale)
<!-- AUTO:END -->
```

A stale marker (see 1.4) is inserted right after the frontmatter and before the body, never inside the frontmatter (that would break the YAML parse).

### 1.3 Zone permissions (the markers are the permission boundary)

| Zone | Who may write | How |
|---|---|---|
| curated body (outside the markers) | humans + a tidy pass only | free editing |
| `AUTO-ADDED` | a maintenance lane (append) / a tidy pass (reorganize, delete) | append-only for the lane; deletion only in tidy mode |
| `AUTO` | a maintenance lane only | full regeneration (Children / Recent activity) |

A script rejects any diff that changes bytes outside the zone it is allowed to touch. The append-only property of `AUTO-ADDED` is checked mechanically: the old entry set must be a subset of the new one, and a diff that removes entries is rejected unless it runs in tidy mode.

### 1.4 Bootstrap and error handling

- Adding zones to an existing `hot.md` is a deterministic migration that changes not one byte of curated content.
- If the file is malformed or has duplicate markers, refresh is **fail-closed** (skip and report), never a best-effort rewrite.
- Size anchor: **<= 200 lines / 25 KB.** One entry is roughly 50 to 100 tokens.
- Every new knowledge file gets a one-line `summary:` (or `description:`) in its frontmatter — it is the input to the generated index.
- The sweep inserts and removes the stale marker just after the frontmatter, idempotently:
  ```markdown
  > STALE since 2026-01-01
  ```
  The premise is that a visible stale marker is better than a silently stale index.

---

## 2. `store-state/v1` — per-store machine state

**Location:** a central state directory, `<atlas>/state/<store-id>.json`. Keeping state central means a store's own git status stays clean; you do not scatter state files into every store.

```json
{
  "schema": "store-state/v1",
  "store": "<store-id>",
  "hot_updated_epoch": 1767225600,
  "newest_content": { "path": "...", "mtime_epoch": 1767225600 },
  "last_sweep_epoch": 0,
  "last_refresh_epoch": 0,
  "activity_cursor": { "inode": 0, "offset": 0 },
  "stale": false,
  "stale_reason": null,
  "counters": { "md_files": 0, "hot_entries": 0 }
}
```

- Times are **epoch seconds**, to avoid the portability traps of date/ISO comparison across platforms. Comparison is integer math on file mtimes.
- `activity_cursor` is a read position into an append-only activity log (if you keep one). Hold it as **inode + offset** so a rotated or truncated log is detected and the cursor reset. A missed line is harmless because the sweep's mtime scan is the authority.
- A store with no state file gets one created on first sweep.

---

## 3. `ledger/v1` — store membership (the SSOT)

**Location:** `<atlas>/ledger.json`, version-controlled and curated by hand. This replaces the fragile habit of hard-coding a list of store paths in prose or globbing the filesystem, which is how registration gaps happen.

```json
{
  "schema": "ledger/v1",
  "stores": [
    {
      "id": "bundle-example",
      "kind": "bundle",
      "path": "<vault>/example-bundle",
      "owner": "personal",
      "entry": "hot.md",
      "status": "active",
      "repo_key": null
    },
    {
      "id": "proj-example",
      "kind": "project",
      "path": "<vault>/../projects/example-project",
      "owner": "team",
      "entry": "hot.md",
      "status": "active",
      "writable": true,
      "repo_key": "example.com/org/example-project",
      "exclude": ["node_modules/**", "_raw/**", ".obsidian/**"]
    }
  ]
}
```

Field rules:

- `kind`: `atlas` / `bundle` / `operational` / `project` / `goals`. Pick an enum that matches your own store types; the point is that `kind` is a fixed vocabulary, not free text.
- `status`: `active` / `dormant`. A `dormant` store is an intentional freeze — the sweep skips its freshness lint so a deliberately parked store does not raise false alarms.
- `repo_key` is a **path-independent identity.** If the store has a remote, use the canonicalized remote URL with any userinfo, token, or query string stripped (host and path only — never leak a tokenized remote into a tracked file). Non-git stores use `null`. The store's durable identity is its ledger `id`; if you relocate a store, you update the `path` field and nothing else.
- `writable: false` marks a third-party clone kept for reference. Maintenance skips writing a `hot.md` or any marker into it, so you never dirty someone else's repo.
- `include` / `exclude` are per-store pathspec globs. Exclude the noise sources (`_raw/`, `node_modules/`, editor config, generated Markdown) before judging freshness.
- Enumeration by wildcard is only a **candidate proposal.** Actually admitting a store goes through git-root resolution and an explicit entry. The sweep reports ledger-versus-filesystem differences both ways.
- Do **not** put schedules or automation entries in the ledger. Cadence belongs in whatever scheduler actually runs the job. A copy in the ledger has no consumer and becomes a third place to drift.

---

## 4. Who may write where

| Actor | curated (`hot.md` body) | `AUTO-ADDED` | `AUTO` | state JSON | `ledger.json` |
|---|---|---|---|---|---|
| a working agent (normal task) | read only | no | no | no | no |
| a maintenance lane (sweep + refresh) | no | append | full regen | writes (script part) | no (reports drift only) |
| a tidy pass (periodic) | reorganize, demote, merge | delete allowed | no | no | may register / curate |
| a human | free editing | do not hand-edit | do not hand-edit | do not touch | free editing |
| a script (stamp `updated` / stale marker) | — | — | — | writes | — |

The budget guard (size) and the freshness guard (the sweep) run as mechanical backstops. A weekly tidy pass alone is too slow to catch drift, so the guards run continuously.

---

## 5. Schema versioning

A parent version (`schema_version`) governs the set; each sub-contract (`hot-md/v1`, `store-state/v1`, `ledger/v1`, `bundle/v1`, `page/v1`) is versioned on its own. A breaking change bumps that contract to `/v2`. You never slip a Port-breaking change through silently. Adding a new sub-contract is not a breaking change and does not bump the others.

Again: **this document is the source of truth.** If an implementation drifts, the schema is right and the implementation is wrong.

---

## 6. `bundle/v1` — the store layout contract

A store (bundle) is the versioned unit of knowledge: one git-tracked tree of Markdown with YAML frontmatter. This contract fixes its physical layout.

### 6.1 Version declaration and reserved files

- **The version marker lives in the frontmatter of the store root's `index.md` only.** Putting it on a child index is a lint error. Do not put it in the ledger; the page is the source and a script can read it.
- **Reserved files** have fixed roles and are exempt from the page-frontmatter contract: `index.md` (structural nav at each level), `log.md` (optional, root only, append-only change journal of `- YYYY-MM-DD: one line`), `hot.md` (the warm index, contract in section 1), `BRAIN.md` (the optional judgment layer, section 9), `README.md` / `CLAUDE.md` / `AGENTS.md` (schema for agents), `_sources/` and `_raw/` (immutable staging), `_meta/`, and any template files.
- **`hot.md` is not `index.md`.** `hot.md` is the warm entry (trigger to pointer, size-capped, zoned). `index.md` is the full structural map of that level (curated, exhaustive). Both exist and do different jobs. The ledger `entry` points at `hot.md`.

### 6.2 Nested index (child bundle) rules

- **Subdivide when** a folder reaches roughly 8 knowledge pages, or already exists as a physical subfolder holding at least 3 pages. Then that folder becomes a child bundle and gets its own `index.md`. A folder with fewer than 3 pages needs no index; the parent lists it directly.
- **Depth cap: root (L0) + child (L1) + grandchild (L2), three levels.** Anything deeper is an explicit, documented exception.
- **A flat store is not forced to restructure.** You split only when it crosses the threshold. Restructuring one folder does not reshuffle the whole store.

### 6.3 `index.md` content contract (per level)

Frontmatter:

```yaml
---
title: <store or child-bundle name>
type: index
summary: <one line: what this level answers>
updated: 2026-01-01
okf_version: "1.0"   # store root only; forbidden on a child index
---
```

Body skeleton (curated helper sections may be added):

1. **Scope** — one paragraph: what this level covers, what lives next door.
2. **`## Contents`** — a curated, **exhaustive** list of the direct children (pages and child bundles). Exhaustiveness is the contract here, unlike `hot.md`. A child bundle links to its `index.md`. Links may be `[[wikilink]]` or Markdown `[text](path)`, each as `- <link> — one line`.
3. **`## Related`** (optional) — cross-links to siblings or other stores.
4. A non-root index ends with a parent backlink, `↑ [[../index.md|<parent>]]`.

You may also add curated helper sections (a task-oriented quick index, a principles cheat-sheet). That freedom is intended — a good `index.md` is a copyable exemplar.

### 6.4 Freezing machine tokens

If your ledger uses an internal enum value for `kind` that scripts consume (for example an older token kept for compatibility), treat that token as **frozen** even if the human-facing display name changes. Renaming a machine token that scripts read by text-match risks silently breaking them for zero human benefit. The correct invariant is that the multiset of enum tokens stays constant across an edit, checkable with a sorted `jq` extraction of `kind` and `id` before and after. Mutable per-store fields (`entry`, `note`) are not frozen and may change in the same commit as a restructure.

---

## 7. `page/v1` — knowledge-page frontmatter

Every **non-reserved knowledge page** (reserved files from 6.1 and `_*` directories excluded) carries this frontmatter.

**Required** (checked by the conformance detector):

| field | contract |
|---|---|
| `title` | page name (matching the H1 is recommended) |
| `type` | structural role; must be non-empty |
| `summary` | <= 200 chars, one line stating the page's answer |
| `updated` | YYYY-MM-DD |

**Recommended** (format-checked if present, allowed to be absent):

| field | contract |
|---|---|
| `tags` | faceted `axis:value` form only, chosen from the store's `_meta/taxonomy.md`. Roughly 2 to 5 per page. |
| `created` | YYYY-MM-DD |
| `sources` | wikilinks into `_sources/` (effectively required for ingested pages) |
| `half_life` | `durable` (Port-level) or `<N>d` (14 to 90 days, Adapter-level) |
| `evidence` | claim robustness: `robust` / `mixed` / `myth` |
| `aliases` | editor alias list |

**Store-local extensions** are free: add whatever fields a store needs (role/org/links for an operational store, status/name for asset pages) as long as the four required fields are present. Do not conflate two different concepts into one field — for example, source quality and claim robustness are separate and stay separate.

### 7.1 `type` and the taxonomy

- If you migrate from an older key (`category`) to `type`, do a mechanical key rename and carry the value across unchanged. Do not redesign the vocabulary at the same time.
- There is **no global enum for `type`.** Each store's `_meta/taxonomy.md` is the source of truth for its own values, because domains differ. Freezing one global list of allowed values across every store is the wrong move.
- If a generator (the compile step) reads a store's schema doc for the frontmatter spec, update that doc in the same change, or the next ingest regenerates the old key and the migration silently regresses.

### 7.2 Tag taxonomy (per store, living)

Keep a per-store `_meta/taxonomy.md` listing the tag axes (a domain axis, a layer axis, an altitude axis, plus store-specific axes). An agent assigns tags and maintains the taxonomy as a living document: **read** it, **assign** to existing `axis:value` pairs, **reconcile** near-synonyms into one, then **write** back any genuinely new value. A detector checks that every faceted tag value exists in the taxonomy and that no axis has near-duplicates. Legacy flat tags are tolerated until a later hygiene pass makes them faceted.

### 7.3 Canonical example

```yaml
---
title: Closed-loop operations, minimal form
type: pattern
summary: Build the eval/verify loop into an automated process from day one; automation without a detector accumulates silent decay.
tags: [function:ops, involvement:closed-loop, altitude:playbook]
sources: ["[[_sources/2026-01-01-closed-loop]]"]
created: 2026-01-01
updated: 2026-01-01
half_life: durable
evidence: robust
---

# Closed-loop operations, minimal form

(body)

## Related
- [[eval-driven-adoption]] — the adoption-side counterpart
- [[orchestration-layers]] — the implementation options
```

---

## 8. Cross-references between pages

Cross-references use `[[wikilink]]` syntax and are **bidirectional** by convention: if A links to B, B links back to A. A one-directional link is something the linter flags. In an editor with a native link graph, this keeps the graph honest and traversable at zero maintenance cost.

---

## 9. `brain/v1` — the optional judgment-axis layer

Some stores hold not just facts but *judgment*: which knowledge applies in which situation, where it backfires, and how strongly it should weigh. This optional layer captures that.

The thesis is that a capable model already holds general knowledge, so the value a store adds is the **applicability layer** — the conditions, and especially the negative knowledge (where a piece of advice fails). Every line is conditional ("when X, do Y, unless Z").

- **`BRAIN.md`** at the store root (a reserved file, <= 300 lines) with a fixed structure: a handful of judgment axes marked hard or soft with evidence tiers on any threshold; a situation-to-playbook mapping where each apply-line points at a page with a role and each avoid-line points at a page with a short anchored paraphrase; conflict rules for genuinely conflicting pairs; and a manifest of pages deliberately excluded as generic.
- A **`brain:` block** in a page's frontmatter: `applies_when` (anchored to the page's own text), `fails_when` (harm/backfire only, anchor required), a `weight`, and the `axes` it belongs to. An unsupported hypothesis is marked so a loader excludes it from the "avoid" set.
- Two audit files under `_meta/`: a table mapping page to predicate to anchor, and a digest file of body hashes so a detector can catch a page whose body changed out from under its judgment metadata.

The stamping rule matters: a `verification` status on a `BRAIN.md` may be set only by a separate reviewing pass, never self-stamped by the author. This layer is optional; a store without judgment content simply omits it.
