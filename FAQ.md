# FAQ

Common questions about the Universal AI Skills Library.

---

### What is this, in one sentence?
A **router-first skill system**: one shared corpus of 1,795 skills, one `skill-router` CLI, and compact per-client wrappers — so any AI agent can search, route, and load skills on demand without copying the corpus. See [Home](Home).

### Why not just paste the skills into my agent?
That's the model UASL deliberately avoids. Copying the corpus into every client bloats context and causes drift between copies. UASL keeps one canonical corpus. A simple request can use a single skill. For multi-part work the agent loads relevant sections and full bundles one stage at a time. See [Architecture](Architecture).

### How does the router decide which skill to use?
A deterministic [preflight](Architecture#stage-2--route--preflight-deterministic-decision) scores the prompt against the [manifest](Manifest-and-Registry) and returns `route`, `ambiguous`, or `no_route` — **with no extra LLM call**. For a single requirement, the host confirms the candidate. For multiple requirements it searches the section index, plans contributions and reviews the resulting evidence. [Workflow planning](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md). See [Skill Router CLI](Skill-Router-CLI#the-preflight-contract).

### Does routing call out to the network?
No. Preflight routing is **hermetic** — it makes its decision with no network calls, which is why it's fast and reproducible. See [Performance](Performance-and-Benchmarks).

### How many skills are there?
1,795 per `manifest.json` `v2.5.0` (18 core + 1,777 library). The manifest is the authority for the live count. See [Skills Corpus](Skills-Corpus).

### Which AI agents are supported?
30+, across three layers (skill-root wrapper, repo-instruction, hosted/MCP) — Claude Code, Codex, Cursor, Hermes, Paperclip, OpenCode, Gemini CLI, Kiro, Continue, Windsurf, Cline, Aider, OpenHands, Copilot, and more. Run `skill-router sync matrix` for your machine. See [Agent Support Matrix](Agent-Support-Matrix).

### Do I have to copy 1,795 skills onto disk per agent?
No — the default is a **wrapper install** (a tiny skill that calls the router). Selected-skill and full-copy modes exist but are opt-in. See [Installation & Setup](Installation-and-Setup#install-modes).

### What language is the router written in?
Go. The project declares Go 1.26.0 and a Go 1.27.4 toolchain. It's a single binary (`skill-router`) built with Cobra. It also speaks [MCP](MCP-Server). See [Skill Router CLI](Skill-Router-CLI).

### Why is there both Node and Go code in `scripts/registry/`?
The registry generator is mid-migration from Node to Go. Go is now authoritative; the Node generator remains as a **byte-parity oracle** until it's removed. See [Node → Go Migration](Node-to-Go-Migration).

### How do I add my own skill?
Create `skills/<id>/SKILL.md` with valid frontmatter, run `skill-router skills validate-manifest`, test with `skill-router preflight`, and open a PR. See [Contributing](Contributing#adding-a-skill).

### Is it safe to clone publicly? Where do my secrets go?
Yes — the repo is public-safe by design. Real secrets are written only to `%USERPROFILE%\.universal-ai-stack\secrets\.env` (machine-local, never committed), and a gitleaks CI gate blocks accidental secret commits. See [Security](Security).

### How do I run it as an MCP server?
`skill-router serve` (stdio, JSON-RPC 2.0). Its nine tools include direct routing and bundle access, plus `workflow_search`, `workflow_plan`, `workflow_load` and `workflow_review`. See [MCP Server](MCP-Server).

### What license is it under?
MIT. See [`LICENSE`](https://github.com/onfire7777/universal-ai-skills-library/blob/main/LICENSE).

---

Didn't find your answer? Check the [Glossary](Glossary), the in-repo [`docs/`](https://github.com/onfire7777/universal-ai-skills-library/tree/main/docs), or open an issue.
