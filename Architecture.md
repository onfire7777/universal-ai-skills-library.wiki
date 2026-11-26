# Architecture

UASL is built on one organizing idea: **the router, the corpus, and the registry are three layers. The manifest identifies the canonical bundles whose contents are indexed for workflow planning.** This page explains the V2 router-first model, the decoupling that makes it work, and the runtime data flow.

Source docs: [`docs/ARCHITECTURE_V2.md`](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/ARCHITECTURE_V2.md) · [`docs/ARCHITECTURE-decoupling.md`](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/ARCHITECTURE-decoupling.md) · [`docs/DESIGN_AND_MESSAGING.md`](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/DESIGN_AND_MESSAGING.md)

---

## The three layers

```
┌──────────────────────────────────────────────────────────────┐
│  AI CLIENTS  (Codex · Claude · Cursor · Hermes · Paperclip …) │
│  each holds only a compact wrapper / instruction file         │
└───────────────────────────┬──────────────────────────────────┘
                            │ calls
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  ROUTER  —  skill-router (Go CLI + MCP server)                │
│  owns NO skill content; resolves prompts → skills             │
└───────────────────────────┬──────────────────────────────────┘
                            │ reads catalog and section index
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  REGISTRY  —  manifest.json   (generated, deterministic)     │
└───────────────────────────┬──────────────────────────────────┘
                            │ indexes
                            ▼
┌──────────────────────────────────────────────────────────────┐
│  CORPUS  —  skills/<kebab-name>/SKILL.md (+ optional files)  │
│  knows nothing about the router                              │
└──────────────────────────────────────────────────────────────┘
```

| Layer | Lives in | Responsibility | Knows about |
|---|---|---|---|
| **Router** | `skill-router-cli/` | Score prompts, preflight, load skills, serve MCP | Manifest and canonical bundle files |
| **Registry** | `manifest.json` (+ `docs/build_manifest.json`) | Machine-readable index of every skill | Nothing — it is data |
| **Corpus** | `skills/` | Hold the actual skill content | Nothing |

The registry and local section index are derived from the corpus. You can regenerate the registry without touching skills, swap the router implementation (see [Node → Go](Node-to-Go-Migration)) without touching the corpus, and point any client at the same canonical corpus instead of duplicating it.

---

## The router-first pipeline: search → route → load

The CLI and MCP server call the same internal engine (`skillservice`). The MCP server exposes nine tools.

| Verb | What it does |
|---|---|
| **`route`** | Given a prompt, decide whether a skill is needed and which one (`route` / `ambiguous` / `no_route`). |
| **`search_skills`** | Rank skills against a query using manifest metadata (names, descriptions, aliases, tags). |
| **`load_skill`** | Read the full `SKILL.md` or a named UTF-8 bundle file. |
| **`compose`** | Assemble a working set or return a requirement plan alongside the original pipeline steps. |
| **`skill_bundle`** | List a named bundle’s files and current source links. |
| **`workflow_search`** | Search indexed sections for a requirement in its task context. |
| **`workflow_plan`** | Choose contributions for each stage, honoring explicit skills and dependencies. |
| **`workflow_load`** | Read full skills and relevant assets for a stage or one contribution. |
| **`workflow_review`** | Evaluate reported evidence and identify outstanding work. |

### Stage 1 — Search (metadata only)
Simple routing scores the compact manifest. The workflow path indexes canonical bundle files and searches distinct source sections for each requirement. It validates revisions and reuses cached index data for unchanged bundles. This is what keeps routing fast (see [Performance](Performance-and-Benchmarks)).

### Stage 2 — Route / preflight (deterministic decision)
`preflight` makes a **deterministic decision with no secondary LLM call**. It returns one of:
- **`route`** — a single confident match; the host loads it.
- **`ambiguous`** — several candidates; the host AI picks.
- **`no_route`** — nothing relevant; continue normally.

The host AI provides the final sanity check, but the *decision* is computed, not delegated to another model. That determinism is the core of the "preflight-route" promise.

### Stage 3 — Load (hydration)
On a simple route, `load_skill` reads the selected entrypoint or named file. For multi-part work `workflow_load` reads full skill bodies and checked supporting assets for the selected stage. The host records actual decisions, artifacts and test outcomes, then calls `workflow_review`. [Workflow planning](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md).

---

## Decoupling: what was separated from what

The decoupling work (`ARCHITECTURE-decoupling.md`) made each layer resolvable independently:

- **Corpus location is configurable.** The router discovers the manifest and `skills/` through an environment-variable / config-driven resolution hierarchy rather than hard-coded paths — so the same binary works against a dev checkout, an installed stack, or a packaged corpus.
- **The registry identifies canonical bundles.** Workflow indexing reads their source files and caches the derived sections locally. The generator in `scripts/registry/` emits both `manifest.json` and the slim `docs/build_manifest.json` **in lockstep**, and CI enforces they stay in sync with a `--check` mode.
- **Adapters are compact and uniform.** Every client receives the *same* policy contract (preflight → direct skill load or staged workflow plan → evidence review), differing only in file location and format.

---

## CLI and MCP are two faces of one engine

Both the command-line surface and the [MCP server](MCP-Server) call the **same `skillservice` engine**. There is no parallel routing path — a request to `skill-router route "..."` and the equivalent MCP tool call run identical code. This is deliberate: it guarantees the router behaves the same no matter how an agent reaches it, and it's why the router-intelligence features (reranker, telemetry, compose) only need to be wired into one seam.

---

## Adapter model: from copy-propagation to one canonical engine

The **old** model physically copied skills into each downstream agent's directory — every client carried its own drifting copy of the corpus. The **new** model ships a single canonical engine accessed via the CLI or MCP; clients hold only a wrapper. See [Adapter deprecation](Roadmap-and-Phases#adapter-deprecation) for the migration path and what replaced the old adapters.

---

## Design principles (from `DESIGN_AND_MESSAGING.md`)

- **Positioning:** "Not a bundle to paste; a router-first skill system."
- **GitHub About line:** *"Router-first AI skill system … search, preflight-route, and load skills on demand."*
- **Visual identity:** modern, minimal, technical, calm, trustworthy — dark base with cyan / blue / green accents (the README badges and hero image follow this).
- **Public-safe by default:** machine state and secrets are git-ignored; a release audit script gates anything that could leak.

---

## Related pages

- [Skills Corpus](Skills-Corpus) — how a skill is structured and normalized
- [Manifest & Registry](Manifest-and-Registry) — the contract format and generator
- [Skill Router CLI](Skill-Router-CLI) — every command and flag
- [Node → Go Migration](Node-to-Go-Migration) — swapping the router with byte-parity
- [Roadmap & Phases](Roadmap-and-Phases) — where each capability sits
