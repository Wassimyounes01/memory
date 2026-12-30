<!-- Memory — white-label. No personal or company identifiers in this file by design. -->

<p align="center">
  <img src="assets/hero.svg" alt="Memory" width="100%">
</p>

<h1 align="center">🧠 Memory</h1>

Give a chat assistant a short set of current notes and a searchable local history. This keeps a standing preference available while letting you look up details from earlier work on demand.

## How can a chat remember an old decision?

The example saves three notes about a launch, a retrospective and billing. Ask “When did the launch ship?” and the first match says the release shipped on the 14th. The billing update stays available for a later question.

- **Keep preferences current** — Update the preferred answer length in the core notes. The next time your app builds the prompt, it can include that preference.
- **Recover project history** — Save dated milestones as they happen, then search for the launch or review you need when preparing a handoff.

> [!TIP]
> Run `node examples/demo.cjs` in a fresh copy. Compare the standing notes under `memoryPrompt()` with the archive entry under `top hit`.

The demo writes sample notes under `data/` by default and can replace an existing core entry. Keep a separate data folder for real conversations.

## Keep a writing preference while looking up a one-time exception

Pasting last month’s newsletter into every conversation repeats a lot of material and may make a one-time exception look like the permanent house style.

**Worked example** — Store “Use short paragraphs” in the core notes. Archive a separate entry stating that the winter issue included a puzzle insert. Build the next prompt with `memoryPrompt()` and check that the style rule appears without the archived exception. When the editor asks about the insert, call `recall` with “winter puzzle insert” and inspect the matching note.

**What you gain** — The assistant can receive a stable writing rule on each request while the editor retrieves past exceptions only when relevant.

**When to keep it simple** — A saved instruction is enough for a single preference. Your app must supply the notes and decide which search results are trustworthy.

[Compare related tools](../../../genesis-suite/blob/codex/initial-release/TOOLS.md) · [Test against your current workflow](../../../genesis-suite/blob/codex/initial-release/WORKFLOWS.md)

<details>
<summary><strong>Technical overview</strong></summary>

<p align="center">
  <b>A tiny, dependency-free memory layer for LLM agents — self-editing core blocks + an append-only archive, with pluggable smart recall.</b><br>
  <sub>Give your agent a memory that survives every session without a vector database, an embedder, or a server. Memory keeps two things on disk: self-editing core blocks that are always in context (persona, the human, working notes), and an append-only archival log you can recall from. Recall runs a fast keyword/recency prefilter and — if you plug one in — hands the candidates to any LLM to rerank and answer. No reranker? It degrades to keyword recall and never throws. Node and Python twins share the exact same files.</sub>
</p>

</details>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-7C6CF5" alt="MIT">
<img src="https://img.shields.io/badge/node-%3E%3D18-7C6CF5" alt="node >= 18">
<img src="https://img.shields.io/badge/self--hosted-%240%20to%20run-7C6CF5" alt="$0 to run">
</p>

<p align="center">
<code>agent-memory</code> · <code>letta-style</code> · <code>zero-deps</code> · <code>self-editing</code> · <code>pluggable-recall</code> · <code>node-python</code>
</p>

---

## Why Memory

Most agents forget everything the moment the context window rolls. Memory fixes that with the smallest thing that works: plain files. Core blocks stay in context and edit themselves as the agent learns; the archive is an append-only JSONL you can grep, back up, or diff. Recall is a keyword/recency prefilter that's useful on its own and gets smart the instant you point MEMORY_RERANKER at an LLM — it reranks the candidates and answers the query. No embeddings to compute, no database to run, no lock-in. Bring your own model, or use none.

---

## What it does

| Module | What it does | Signal |
|---|---|---|
| **core blocks** | Self-editing always-in-context memory (persona / human / notes), atomic writes | always in context |
| **archival log** | Append-only JSONL long-term store with keyword/recency recall | grep-able, $0 |
| **pluggable recall** | Optional MEMORY_RERANKER hands candidates to any LLM to rerank + answer | bring your own model |

---

## Architecture

```mermaid
flowchart LR
    A["agent"] -->|coreSet / coreAppend| C[("core-memory.json\nalways in context")]
    A -->|remember| AR[("archival.jsonl\nappend-only")]
    A -->|recall query| KW["keyword + recency\nprefilter"]
    AR --> KW
    KW -->|candidates| RR{"MEMORY_RERANKER?"}
    RR -->|set| LLM["your LLM\nrerank + answer"]
    RR -->|unset| KO["keyword hits"]
    LLM --> OUT["answer + hits"]
    KO --> OUT
    classDef acc fill:#2b2560,stroke:#7C6CF5,color:#fff;
    class RR acc;
    class LLM acc;
```

---

## Quickstart

```bash
# 1. no install needed — pure Node builtins (Python twin is stdlib-only)
node lib/memory.cjs health

# 2. write some memory, then recall it
node lib/memory.cjs remember "the launch shipped on the 14th, all green"
node lib/memory.cjs remember "the retro is next Tuesday"
node lib/memory.cjs recall "when did we launch"

# 3. edit the always-in-context core blocks
node lib/memory.cjs core-set human "Ada — founder, ships fast"
node lib/memory.cjs prompt          # renders the blocks for your system prompt

# 4. (optional) smart recall — point at any LLM adapter
MEMORY_RERANKER=./examples/reranker-echo.cjs node lib/memory.cjs recall "when did we launch"
```

> State persists to ./data (core-memory.json + append-only archival.jsonl), created on first write and gitignored. The Node and Python twins share those exact files, so you can write from one and read from the other. Everything is $0 and dependency-free; recall never throws.

---

## See it run

<p align="center">
  <img src="assets/product.svg" alt="Memory — product shot" width="100%">
</p>

---

## Repository layout

```
memory/
├── lib/
│   └── memory.cjs             ← the memory layer (coreSet / remember / recall)  [Node]
├── python/
│   └── memory.py             ← the stdlib-only twin, shares the same ./data files  [Python]
├── examples/
│   ├── demo.cjs             ← write a few memories, watch recall rank them
│   └── reranker-echo.cjs    ← a zero-dep example MEMORY_RERANKER (swap for a real LLM)
└── data/                    ← core-memory.json + archival.jsonl (gitignored, auto-created)
```

---

## Concepts

| Concept | Meaning |
|---|---|
| **Core blocks** | Self-editing, always-in-context memory (persona / human / notes) the agent itself rewrites — with atomic writes. |
| **Archival log** | An append-only JSONL long-term store; nothing is ever overwritten or lost. |
| **memoryPrompt()** | Renders the core blocks into the system-prompt section that rides along on every model call. |
| **Recall** | Keyword + recency search over the archive by default — deterministic and dependency-free. |
| **Pluggable reranker** | MEMORY_RERANKER points at any module that reranks candidates with an LLM; unset, recall degrades gracefully instead of throwing. |
| **Twin implementations** | A Node lib and a stdlib-only Python lib share the same ./data store — either side reads the other's writes. |

---

## Design principles

1. **The smallest thing that works.** Plain files — no vector DB, no embedder, no server. Robust, offline, $0, and trivial to back up or inspect.
2. **Smart is optional, never required.** Recall is useful as keyword/recency out of the box, and gets an LLM rerank the instant you plug one in. No model, no problem.
3. **One source of truth.** The Node and Python twins read and write the same ./data files, byte-for-byte — write from either, recall from either.
4. **Never throws.** Atomic writes, fail-open reads — safe to call inline in any agent loop.

---

<p align="center"><sub>Memory · remember · recall · never forget · MIT</sub></p>
