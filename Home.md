# Universal AI Skills Library

**One shared skill corpus. One router. Every AI agent.**

The Universal AI Skills Library (UASL) is a **router-first skill system** that lets Codex, Claude, Cursor, Hermes, Paperclip, OpenCode, and many other AI agents **search, preflight-route, and load 1,796 skills on demand** from a single shared corpus — without copying the skills into every client.

The full corpus lives once in [`skills/`](Skills-Corpus). Each AI client gets only a compact instruction file or a tiny wrapper that calls the `skill-router` CLI when — and only when — a real user prompt needs a matching skill. No corpus duplication, no context bloat.

> [!NOTE]
> This wiki documents the repository at its current state on `main`. The skill catalog is generated from [`manifest.json`](Manifest-and-Registry) (catalog version `v2.5.1`). Counts and numbers throughout cite that manifest and the in-repo docs.

---

## Why router-first?

| Problem | How UASL solves it |
|---|---|
| Every AI client wants skills in a different directory. | Compact per-client adapters all point back to one canonical router + corpus. |
| Large skill libraries bloat the model's context window. | Use preflight for a single requirement and load one planned stage at a time for multi-part work. |
| Local AI stacks drift across Hermes, Paperclip, Codex, Claude, IDE tools. | Portable model/memory/routing/adapter config lives in repo-owned templates. |
| Public repos can leak machine state or secrets. | Public-safe defaults, ignored local state, validation scripts, release audit. |

The design intent, in the project's own words: this is **"not a bundle to paste; a router-first skill system."**

---

## How it works (30-second tour)

1. The host checks the current user prompt. For one requirement, it can load a clearly matching skill with `skill-router skill <name>`.
2. For multiple deliverables, constraints or checks, the host calls `workflow_plan` and identifies each requirement separately. Several skills can contribute to the same stage.
3. `workflow_load` supplies a stage’s full skill instructions and supporting files. The host applies them and records what it observed.
4. `workflow_review` reports which elements have supporting evidence and which requirements still need work.

For example, a dashboard refresh can use project brand rules, an interface-editing workflow and a keyboard-focus test. The host runs the test and records its result. [Workflow planning](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md).

---

## Quick links

- **New here?** → [Quick Start](Quick-Start)
- **Installing?** → [Installation & Setup](Installation-and-Setup) · [Agent Support Matrix](Agent-Support-Matrix)
- **Understanding the design?** → [Architecture](Architecture) · [Skills Corpus](Skills-Corpus)
- **Using the CLI?** → [Skill Router CLI](Skill-Router-CLI) · [MCP Server](MCP-Server)
- **Contributing?** → [Contributing](Contributing) · [Testing & CI](Testing-and-CI)
- **Where's the project headed?** → [Roadmap & Phases](Roadmap-and-Phases) · [Node → Go Migration](Node-to-Go-Migration)

---

## At a glance

| | |
|---|---|
| **Skills** | 1,796 (18 core + 1,778 library) |
| **Canonical bundle files** | 8,135 entrypoints, references, scripts, templates and other assets |
| **Router** | `skill-router` — a single Go CLI (also speaks MCP) |
| **Contract surface** | [`manifest.json`](Manifest-and-Registry) (`v2.5.1`) |
| **Architecture** | Router-first, three decoupled layers: Router · Corpus · Registry |
| **Supported clients** | 30+ AI agents & IDE tools — [see the matrix](Agent-Support-Matrix) |
| **Install** | `bash install.sh` (macOS/Linux/WSL) · `.\install.ps1` (Windows) |
| **License** | MIT |
| **Repo** | [onfire7777/universal-ai-skills-library](https://github.com/onfire7777/universal-ai-skills-library) |

---

## The three layers

UASL keeps three concerns strictly separated (see [Architecture](Architecture)):

1. **Router** — the `skill-router` Go CLI. Owns *no* skill content. Uses the manifest for preflight and the local section index for workflow planning.
2. **Corpus** — [`skills/`](Skills-Corpus). Knows nothing about the router; it is just normalized skill directories.
3. **Registry** — [`manifest.json`](Manifest-and-Registry). Identifies canonical bundles and aliases. Workflow planning indexes the files in those bundles.

This decoupling is what makes the same corpus usable from any client and what enables the in-progress [Node → Go migration](Node-to-Go-Migration) to swap the router implementation with byte-for-byte identical output.

---

*Looking for the source docs? The repo's [`docs/`](https://github.com/onfire7777/universal-ai-skills-library/tree/main/docs) folder is the upstream source for everything in this wiki.*
