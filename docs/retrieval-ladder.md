# The retrieval ladder

This is the core doctrine of the whole design: **how an agent finds the right small fragment while reading almost nothing on the way.** Everything else (the atlas, the hot indexes, the schemas) exists to make this ladder work.

## Why a ladder

A naive agent answers a question by loading candidate files and reading them. Over a large knowledge base that either overflows the context window or, when the agent tries to be frugal, misses the file that held the answer. Neither behavior improves as the base grows.

The fix is to arrange retrieval as a sequence of rungs, cheapest first, where each rung is small and each points at the next. The agent descends only as far as it must and stops at the first rung that answers. The cost of a lookup then scales with the difficulty of the question, not with the size of the base.

## The ladder

```
atlas          (the covering map — cheapest)
  -> route to a store (by store name / a trigger in the atlas)
    -> the store's hot.md / index      (the warm entry)
      -> the store's retrieval primitives
           (index + frontmatter grep -> a page's summary: -> grep a section -> full read)
        -> the page                    (the cold body)
          -> a graph / semantic hop     (only when cheaper rungs can't answer)
```

Read it as a recursion. The atlas is an index of stores; a store's `hot.md` is an index of that store; a page is the leaf. Each level is the same shape one scale down. The per-store ladder (hot index, then primitives, then page) is the original move; the atlas re-applies it one level up, across stores.

### Rung 1 — the atlas

A fresh session starts here. The atlas is one small file that names every store and gives the cheapest way into each (usually that store's `hot.md`). The agent reads it to answer a single question: which store is this about? It does not read store contents at this rung.

### Rung 2 — the store's warm entry

Having picked a store, the agent reads that store's `hot.md`. The warm index is trigger-to-pointer entries: "when you need X, go to page Y." Often this rung answers directly (the pointer is the answer) or names the exact page to open. If it does, the descent stops here.

### Rung 3 — retrieval primitives

If the warm index only narrows things down, the agent uses cheap primitives inside the store before reading any page in full:

- grep the store's `index.md` and the pages' frontmatter for the term,
- read a candidate page's one-line `summary:` field,
- grep a specific section of a page,
- and only then read the page top to bottom.

Each of these is cheaper than a full read, and they compose.

### Rung 4 — the page

The cold body. Read it when the primitives have pointed at it. This is where the actual knowledge lives, and by the time the agent reads a full page it has good reason to believe this is the right one.

### Rung 5 — a graph or semantic hop

Reserved for questions the cheaper rungs cannot answer: "what connects these two ideas," or "where did I write something about this, I don't remember the words." These modes are more expensive and carry maintenance cost, so they are the last resort, not the default.

## The one rule

**Escalate only when the cheaper layer cannot answer.** The agent never bulk-loads the base and never skips ahead to the expensive rungs out of impatience. It takes the cheapest path to the right fragment. This single rule is what keeps the context window small no matter how large the base gets.

## The three retrieval modes

The ladder's rungs draw on three distinct ways of finding things. They are not interchangeable; each has a different cost and freshness profile, and most stores only ever need the first.

### 1. Symbolic / navigational

Following explicit links and structure: `[[wikilinks]]`, the retrieval-primitives ladder, and an editor's native link graph. This is the foundation. It is always fresh and needs no rebuild, because a native link graph follows links live. It is the default for "what links to what" and any structural traversal, and it is free.

### 2. Semantic

Vector or embedding search, for pulling pages by *meaning* when you do not know the link or the exact words. It is graph-free and its index refreshes on a cadence (re-embed on a schedule), not on every edit. Use it when symbolic navigation fails because you cannot name the target. Membership of what is indexed should have a single source of truth (a config the index reads), so the doctrine does not hand-maintain a list that drifts.

### 3. Relational

A programmatic graph for hub, shortest-path, and community queries over a store. It is the most powerful for genuine relationship questions and the most expensive: it costs tokens to query and carries a rebuild cadence. Treat it as **opt-in per store**, promoted only when a store is large enough and relationship-heavy enough to earn it. Everyday structural following is already free through mode 1, so most stores never need mode 3.

| Mode | Good for | Cost | Freshness |
|---|---|---|---|
| symbolic | structure, "what links to what", the default | free | live, no rebuild |
| semantic | meaning, "where did I write about this" | moderate | cadence (re-embed) |
| relational | hubs, paths, communities | high | cadence (rebuild) |

## Walk-up: warm context by location

The ladder describes how to answer a question. There is a companion move for *where the agent starts*. When a session opens, resolve warm context by walking up from the current working directory:

- Open at the top level, and the agent reads the **atlas** as its warm context (the whole-base map).
- Open inside a particular store or project, and the agent reads that location's nearest `hot.md` first (the local warm context), climbing to the parent or the atlas only when cross-store context is actually needed.

Each level carries its own `hot.md`, so this is recursive too. The bootstrap is: resolve schema and policy through the precedence chain first, then walk up from the working directory to the nearest `hot.md` for local warm content, with the atlas root always reachable when you need to go cross-store. This is a content layer that runs after schema resolution; it does not replace it.

## What this buys you

- **Bounded context per lookup.** The agent pulls in only the rungs it descends, so a lookup in a huge base costs about the same as a lookup in a small one.
- **Graceful growth.** Adding stores adds atlas lines, not retrieval cost. Adding pages to a store adds index lines, not warm-index cost (the warm index is capped and curated).
- **A cheap default and an expensive escape hatch.** The free symbolic mode handles the common case; semantic and relational modes are there for the questions that genuinely need them, and only then.
