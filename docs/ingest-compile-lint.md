# Ingest, compile, lint

How new material enters a store, becomes proper pages, and stays healthy. This is the pipeline that keeps the knowledge base growing without decaying.

The engine that runs it is a single tool, parameterized by store. The same engine ingests, queries, and lints every store; each store's own schema file tells the engine how that store is laid out. Swapping a store's schema or adding a new store never means rewriting the engine — it reads each store's schema at run time. In the terms of this design, the engine is a stable Port and the store schemas are Adapters.

A generic invocation looks like:

```
kb <mode> <store> [args]
```

where `<mode>` is `ingest` | `query` | `lint` | `status`, and `<store>` is a name that resolves to a store path via the ledger. (`kb` is a placeholder for whatever you name the engine.)

## The two-step ingest pipeline

Material never lands as a page directly. It goes through two steps, with an immutable staging boundary between them:

```
source (PDF / DOCX / a web page / a transcript / an image)
    |  step 1: convert to clean Markdown
    v
_sources/<category>/foo.md      (immutable staging — never rewritten)
    |  step 2: compile into pages
    v
pages + index.md + log.md
```

### Step 1 — anything to Markdown

Convert the source into clean Markdown and drop it under the store's `_sources/` (or `_raw/`) staging folder. Different source types use different converters:

| Source type | Converter |
|---|---|
| PDF / DOCX / PPTX / spreadsheet / image / audio | a document-to-Markdown converter |
| a web URL (article, blog, docs) | an HTML-to-Markdown extractor (a reader-mode cleaner, or a scraper when the page needs interaction) |
| a video with captions | a transcript extractor |
| already-clean Markdown | drop it straight into `_sources/`, skip step 1 |

The key property: **`_sources/` is immutable staging.** The compile step reads from it and writes pages beside it, but never rewrites the staged source. The raw capture stays as the record of what came in.

### Step 2 — compile into pages

The compile step reads the staged sources plus the store's schema plus the relevant existing pages, then writes or updates pages:

1. **Read** the staged source(s), the store schema, and any existing pages the new material touches.
2. **Extract** into the store's structure (concepts, entities, decisions, references, or whatever the store's schema defines), writing or updating pages in the right place. Every page gets its required frontmatter (`title`, `type`, `summary`, `updated`, and any store-specific fields). Cross-links use `[[wikilink]]` and are bidirectional.
3. **If the store has a judgment layer** (`BRAIN.md`), give each new content page its judgment metadata in the same commit, or record it as generic in the exclusion manifest. Do not touch the judgment axes themselves unless the judgment structure actually changed.
4. **Update the index and log.** Append one line to the store's `index.md` (or the appropriate nested index) and one timestamped line to `log.md`. Both are append-style, self-attributed, and staged by explicit path — never a blanket `git add -A` in a shared tree.
5. **Decide whether to rebuild a graph** (see the relational mode below).
6. **Commit**, staging only the files written, with a timestamped message.

## Query

Answer a question across a store's pages, preferring the cheapest mode that works:

- If the store has a relational graph, use it for relationship questions (a graph beats grep for "what connects to what").
- Otherwise grep and glob over the store's Markdown (excluding staging), then read the top hits.
- Return the answer plus the page paths used, so the caller can open them.

Query never writes and never triggers a rebuild; it only reads.

## Lint — the health check

The lint mode is what turns "keep it tidy" into a mechanical check. It looks for:

- **broken `[[wikilinks]]`** (a link to a page that does not exist),
- **one-directional links** (A links to B without B linking back),
- **missing or malformed frontmatter** (a page failing the `page/v1` required set),
- **orphan pages** (no inbound link from anywhere),
- **stale `updated`** (frontmatter timestamp older than the file's mtime),
- **ledger drift** (a store on disk but not in the ledger, or vice versa).

Lint reports; it does not auto-fix unless asked. The output is a short report: counts plus the worst offenders. If you keep a tested lint tool, prefer it; only hand-roll a checker as a fallback, and sanity-check a hand-rolled one on a couple of known-good and known-bad cases first, because a checker that silently passes everything is worse than no checker.

## Freshness and drift, detected on a schedule

Lint catches structural problems on demand. Two background mechanisms catch decay over time:

- **A scheduled sweep** walks every store in the ledger and checks a fixed set of conditions: is the hot index older than the store's newest content; has the store passed its `half_life`; does the ledger match the filesystem; do the hot index's pointers still resolve. It writes a timestamped report, inserts stale markers where needed, and can chain into a refresh that regenerates the machine-owned zones. Per-store locking keeps concurrent runs safe.
- **A session-boundary check** is the same logic scoped to the current store, run when a working session ends, for immediacy rather than coverage.

Both are deterministic where they can be. Regenerating the "recent activity" and "child stores" zones of a hot index is done from git history and log tails directly, no model call. A model is only involved when consolidating prose, and even then the update is a minimal ADD/UPDATE/DELETE/NONE diff, backed up per run and reversible, with a redaction gate before anything sensitive reaches a prompt.

## The relational graph is opportunistic, not per-ingest

Rebuilding a relational graph is token-costly, so it is neither manual-only nor every-ingest. The engine picks a good moment and rebuilds without being asked, when any of these hold:

- a new cluster was created, or a cluster crossed a size threshold this ingest,
- the store has enough pages and no graph yet,
- the existing graph is well past its staleness window *and* this ingest added material,
- a promotion happened that restructured the store.

Otherwise it skips — a routine one-page append does not warrant a rebuild. Either way, it logs what it built or skipped, so the decision is auditable. Query mode just reads whatever graph exists; it never triggers a build.

## Smoke test before declaring done

An ingest is not done until the result is verified to exist. After compiling, check that the page was actually written and is non-empty, and that the index and log got their lines:

```bash
[ -s "$STORE/<written-page>.md" ] && echo "page OK" || echo "MISSING"
grep -q "$(date +%Y-%m-%d)" "$STORE/log.md" && echo "log OK" || echo "log MISSING"
```

The point of the smoke test is not to check the source material; it is to catch the engine drifting — a compile step that silently wrote nothing, an index update that did not land. A green smoke test is the completion signal.

## Routing: which store does this belong in?

When material arrives without a named target ("save this"), classify it against the store registry and route it to the best-fit store. If the content plausibly fits two stores, ask one clarifying line rather than guessing across a domain boundary. If nothing fits, surface that and offer to create a new store, rather than dumping it into the nearest one. A silent wrong-store dump is expensive to undo later, so a one-line question up front is cheaper than a misfile.
