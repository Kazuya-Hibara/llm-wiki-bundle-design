# LLM-Navigable Knowledge Base — Design

A design for a personal knowledge base that an LLM agent can navigate cheaply, built on plain Markdown files (Obsidian is the reference editor, but nothing here depends on it).

This repository publishes the **design only**: the schemas, the doctrine, and a set of templates. It contains no notes, no captured content, and no data. If you keep your own notes in Markdown and want an agent to answer questions over them without reading everything, this is the shape that makes it work.

## The problem

Retrieval-augmented generation over your own notes usually fails in one of two ways. Either the agent loads far too much (whole folders, whole files) and burns its context window before it starts reasoning, or it loads too little and misses the page that actually held the answer. As the note collection grows, both failure modes get worse: more files to scan, more tokens to read, more chances to grab the wrong thing.

The context window is the scarce resource. A knowledge base for an agent has to be structured so the agent can find the right small fragment while reading almost nothing along the way. That is a context-engineering problem, not a storage problem, and it is what this design addresses.

## The idea in one paragraph

Split the knowledge base into **stores** (self-contained Markdown trees, called *bundles* here). Put one small **index-of-indexes** on top — an *atlas* — that lists the stores and how to reach each one. Give every store a tiny, always-loaded **hot index** (`hot.md`) and a larger **cold body** that is read only on demand. When the agent needs something, it walks a **cheapest-first ladder**: read the atlas, pick a store, read that store's hot index, and only then open a page. Each rung is small; the agent stops as soon as it can answer. Machine-checkable schemas (a membership ledger, per-store state, and page frontmatter) let a linter catch staleness and structural drift before they mislead the agent.

## Architecture

```
atlas  (index of indexes — one small file that maps the whole base)
  |
  |-- store A  (a bundle)
  |     |-- hot.md      always-loaded warm index (<= 200 lines / 25 KB)
  |     |-- index.md    the store's full curated map (progressive disclosure)
  |     |-- page.md     cold body: one topic per page, read on demand
  |     +-- ...
  |
  |-- store B  (a bundle)
  +-- ...

ledger.json  (membership SSOT — which stores exist, where, and their status)
```

Four moving parts:

- **Atlas** — the covering map. In a fresh session the agent reads this first. It names each store and gives the cheapest way in (usually that store's `hot.md`). It is itself just another Markdown index, so there is no new database to run.
- **Store (bundle)** — one versioned Markdown tree for one domain. It declares a schema version, carries a `hot.md` warm index and an `index.md` full map, and holds its knowledge as individual pages with structured frontmatter.
- **Hot index (`hot.md`)** — a short warm-start file, read at the top of every session that touches the store. It holds trigger-to-pointer entries ("when you need X, go to page Y"), not a summary of everything. Strict size budget so it is cheap to keep loaded.
- **Cold body** — the actual pages, plus deeper nested indexes. Read only when the ladder points at them.

## The retrieval ladder

The agent descends this ladder and stops at the first rung that answers the question:

1. **Atlas** — which store is this about?
2. **Store hot index** — does the warm index already point at the page, or answer directly?
3. **Store retrieval primitives** — grep the index and frontmatter, read a page's `summary:` line, grep a section, then read the page in full.
4. **The page** — read the cold body.
5. **Graph or semantic hop** — only when the cheaper rungs cannot answer.

The rule is one line: **escalate only when the cheaper layer cannot answer.** The agent never bulk-loads. It takes the cheapest path to the right fragment. Full doctrine, including the three retrieval modes (symbolic, semantic, relational), is in [docs/retrieval-ladder.md](docs/retrieval-ladder.md).

## Staged disclosure

Every layer shows a little and points to more. The atlas shows store names and entry points, not their contents. The hot index shows triggers and pointers, not the pages. The page's frontmatter shows a one-line `summary:` before its body. An agent reads down only as far as the question requires, so the amount pulled into context scales with the question, not with the size of the base. Admission rules (what earns a place in an always-loaded index versus what stays in the cold body) and the size budgets that keep it honest are in [docs/hot-index-doctrine.md](docs/hot-index-doctrine.md).

## Machine-checkable structure

Three schemas turn "keep your notes tidy" into something a script can enforce:

- **`ledger.json`** — the single source of truth for which stores exist, where they live, and whether they are active. Enumeration is a suggestion; the ledger is the record.
- **Per-store state** — a small JSON file per store holding timestamps and counters, written only by scripts. It lets a sweep decide, deterministically, whether a store's hot index has gone stale relative to its newest content.
- **Page frontmatter** — a required minimum (`title`, `type`, `summary`, `updated`) on every knowledge page, with recommended extras. A linter checks it.

With these in place, a **linter** and a scheduled **sweep** can detect two things automatically: staleness (a hot index older than the content it indexes) and drift (a store on disk but not in the ledger, a broken cross-link, a page missing its frontmatter). The exact contracts, generalized, are in [docs/schema.md](docs/schema.md).

## The ingest pipeline

New material enters through a two-step pipeline. First, convert anything (a PDF, a web page, a transcript) into clean Markdown and drop it into an immutable staging folder. Second, compile that raw Markdown into proper pages with frontmatter and cross-links, update the store's index and log, and let a linter check the result. Staging is never rewritten; the compile step reads from it and writes pages beside it. The full pipeline design, including the freshness lint, is in [docs/ingest-compile-lint.md](docs/ingest-compile-lint.md).

## Why plain Markdown

Everything here is Markdown files plus a few small shell scripts. That is deliberate:

- **Tool-neutral.** Any agent that can read files and run shell commands can navigate the base and run the maintenance scripts. Nothing is coupled to one vendor's memory feature.
- **One source of record.** The notes are the database. There is no separate index to fall out of sync, only derived views a script can regenerate.
- **Diff-as-review.** Every change is a Markdown diff in version control, readable and revertible.

## Repository map

| Path | What it covers |
|---|---|
| [docs/schema.md](docs/schema.md) | The machine contracts: ledger, per-store state, hot-index zones, bundle layout, page frontmatter. |
| [docs/retrieval-ladder.md](docs/retrieval-ladder.md) | The cheapest-first retrieval doctrine and the three retrieval modes. |
| [docs/hot-index-doctrine.md](docs/hot-index-doctrine.md) | What belongs in an always-loaded index, admission criteria, size budgets, staged disclosure. |
| [docs/ingest-compile-lint.md](docs/ingest-compile-lint.md) | The ingest → compile → lint pipeline. |
| [templates/](templates/) | Generic skeletons: a bundle's warm index and full index, an example ledger, a page frontmatter template. |

A Japanese version of this overview is in [README.ja.md](README.ja.md).

## License

MIT. See [LICENSE](LICENSE).
