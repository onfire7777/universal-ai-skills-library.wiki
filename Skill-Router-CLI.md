# Skill Router CLI

`skill-router` is the single Go binary at the heart of UASL. It scores prompts against the [registry](Manifest-and-Registry), makes the deterministic [preflight](Architecture#stage-2--route--preflight-deterministic-decision) decision, loads skills, regenerates the manifest, and can run as an [MCP server](MCP-Server). Every client talks to the corpus *through* this binary.

Source: [`skill-router-cli/`](https://github.com/onfire7777/universal-ai-skills-library/tree/main/skill-router-cli)

---

## Identity

| | |
|---|---|
| **Binary** | `skill-router` |
| **Module** | `github.com/onfire7777/universal-ai-skills-library/skill-router-cli` |
| **Language** | Go (`go 1.26.0`, toolchain `go1.27.4`) |
| **Version** | `2.5.1` (matches the catalog) |
| **Dependencies** | [`spf13/cobra`](https://github.com/spf13/cobra) (command framework) · [`fatih/color`](https://github.com/fatih/color) (terminal output) — intentionally minimal |
| **Build** | `make build` / `go build ./...` |

---

## Core routing commands

These are the commands you'll use day to day.

| Command | Purpose |
|---|---|
| `skill-router skill search <query>` | Rank skills against a free-text query. |
| `skill-router skill <name>` | Load (hydrate) one skill — prints its `SKILL.md`. (`skill` is an alias of `skills`.) |
| `skill-router skills source <name>` | Display current source links for the upstream and reviewed library copy. |
| `skill-router skills bundle <name>` | List files and source links for a skill. |
| `skill-router skills list` | List all skills in the corpus. |
| `skill-router skills validate-manifest` | Validate that the manifest matches the corpus. |
| `skill-router route "<prompt>"` | Decide the single best skill for a prompt. |
| `skill-router route --explain "<prompt>"` | Same, but show the scoring rationale. |
| `skill-router preflight --json "<prompt>"` | Deterministic route / ambiguous / no_route decision as JSON. |
| `skill-router preflight --hook-event UserPromptSubmit --json "<prompt>"` | Preflight wired for a user-prompt hook. |
| `skill-router skills compose "<goal>"` | Build a working set / multi-step plan of skills. |
| `skill-router skills compose --pipeline "<goal>"` | Return legacy steps and edges plus a requirement plan for multi-part requests. |
| `skill-router skills workflow index --inventory` | Inspect corpus counts, file paths and SHA-256 digests. |
| `skill-router skills workflow plan -- "<prompt>"` | Plan and order contributions for the task. |
| `skill-router skills workflow search --request search.json` | Find indexed sections for a requirement. |
| `skill-router skills workflow load --request load.json` | Load a stage or contribution, or request a compact manifest. |
| `skill-router skills workflow review --request review.json` | Check host-recorded evidence and outstanding work. |

### The preflight contract

`preflight` returns one of three decisions, and that decision is computed — **there is no secondary LLM call**:

| Decision | Meaning | Host action |
|---|---|---|
| `route` | One confident match | Load it with `skill-router skill <name>` |
| `ambiguous` | Several candidates | Host AI picks from the list |
| `no_route` | Nothing relevant | Continue normally |

For multi-part tasks, the host identifies each requirement and uses `skills workflow plan` even if preflight suggests one skill or returns no match. See [Workflow planning](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md) for exact request shapes.

---

## Registry commands

The manifest is generated, never hand-edited. `registry build` is the generator (see [Manifest & Registry](Manifest-and-Registry)).

| Command | Purpose |
|---|---|
| `skill-router registry build --write` | Regenerate `manifest.json` + `docs/build_manifest.json`. |
| `skill-router registry build --check` | Verify the committed artifacts are in sync (CI gate). |
| `skill-router registry build --print` | Print the generated manifest without writing. |
| `skill-router registry build --only <ids>` | Rebuild a subset. |

Notable flags include `--faithful`, `--optimize`, and `--repo` for pointing at an alternate checkout.

---

## MCP server mode

```bash
skill-router serve
```

Runs `skill-router` as a **Model Context Protocol** server over stdio (JSON-RPC 2.0). It supports the current stateless MCP protocol and legacy handshakes. Its nine tools cover routing, search, full bundle access, composition, and the four workflow operations. Full details and client wiring on the [MCP Server](MCP-Server) page.

On Windows there is an additional `skill-router mcp` command group (`status`, `start`, `stop`, `restart`, `logs`, `watchdog`, `setup`) that manages the bridge as a managed process.

---

## Setup, sync & system commands

| Command | Purpose |
|---|---|
| `skill-router sync matrix` | Show the [agent support matrix](Agent-Support-Matrix) (read-only, safe). |
| `skill-router sync installed` | Install/update the compact wrapper into every detected client root. |
| `skill-router sync codex` / `claude` / `paperclip` | Sync the wrapper for a specific client. |
| `skill-router doctor` / `doctor --json` | Diagnose the installation and environment. |
| `skill-router config` | Inspect/modify router configuration. |
| `skill-router update` | Update the router. |
| `skill-router --version` | Print the version. |

> [!TIP]
> `sync matrix` and `doctor` are the safest first commands after install — neither mutates client roots. See [Installation & Setup](Installation-and-Setup).

There are additional research and productivity subcommand groups (e.g. `find`, `web`, `hf`, `gstack`, `gbrain`, `files`, `schedule`, `oracle`, `models`, `audit`) that wrap optional [source integrations](Sources-and-Integrations). Run `skill-router --help` for the complete, version-accurate list.

---

## Internal package layout

The CLI is ~50 Go files across ten internal packages. The key one is `skillservice` — the single engine both the CLI and MCP server call.

| Package | Purpose |
|---|---|
| `skillservice/` | Core engine: routing, scoring, semantic embedding, reranking, composition |
| `registry/` | Manifest builder, frontmatter parser, artifact generation |
| `reranker/` | Feedback-driven re-ranking model |
| `eval/` | Routing-quality metrics (P@1, MRR, Recall@5) |
| `telemetry/` | Decision records, analytics, version tracking |
| `skillsync/` | Wrapper propagation into client roots |
| `platform/` | Path resolution, environment detection, asset discovery |
| `runner/` | Subprocess execution (Python, PowerShell) |
| `mcpcli/` | MCP bridge management helpers |

See [Architecture](Architecture#cli-and-mcp-are-two-faces-of-one-engine) for why everything funnels through one engine.

---

## How the CLI finds the corpus

The router resolves the manifest and skills directory through configuration and environment variables rather than hard-coded paths — this is the [decoupling](Architecture#decoupling-what-was-separated-from-what) that lets one binary serve a dev checkout, an installed stack, or a packaged corpus.

| Variable | Meaning |
|---|---|
| `SKILL_ROUTER_SKILLS` | Path to the canonical `skills/` directory. |
| `SKILL_ROUTER_SEMANTIC` | Enable semantic routing. |
| `SKILL_ROUTER_VECTORS` | Path to the int8 vector store (semantic mode). |
| `SKILL_ROUTER_HOOK_EVENT` | Hook event name passed through to routing. |
| `MCP_DIR` | Windows MCP bridge config directory. |

If unset, the router falls back to the repo-local `skills/` and `manifest.json`.

---

## Router intelligence

Beyond lexical matching, the engine includes:

- **Semantic routing** — optional offline int8 embeddings (Ollama-backed or built-in), enabled via `SKILL_ROUTER_SEMANTIC`.
- **Reranker** — a feedback-trained model that improves ranking over time; it plugs into the single engine seam rather than forking a second routing path.
- **Telemetry & eval** — decision records feed the routing-eval harness (P@1 / MRR / Recall@5). See [Testing & CI](Testing-and-CI).
- **Compose / DAG** — `skills compose --pipeline` retains the original capability steps and adds the section-level requirement plan for multi-part work.

---

## Build, install & test

```bash
make build           # go build ./...
make vet             # go vet ./...
make test            # go test ./...
make install-local   # install to ~/.local/bin/skill-router
make baseline        # record a routing baseline
make eval            # compute P@1 / MRR / Recall@5
make eval-check      # regression gate — fail if metrics decline
make registry-check  # verify manifest matches committed artifacts
make parity          # prove byte-identical output vs the legacy Node generator
```

`make parity` is the safety net for the [Node → Go migration](Node-to-Go-Migration): it proves the Go generator emits byte-for-byte identical artifacts.

---

## Related pages

- [MCP Server](MCP-Server) — tool schemas and client registration
- [Manifest & Registry](Manifest-and-Registry) — the contract the CLI reads/writes
- [Installation & Setup](Installation-and-Setup) — getting the binary on your PATH
- [Testing & CI](Testing-and-CI) — eval harness and parity gate

## Specific workflow requirements

A requirement can name its target object, action, platform, format and required verification method. The planner gives the source line that supports each matched detail. An agent can also list the outcomes it will demonstrate. During review, each named outcome receives its own status and observed evidence. The same request and review work through the CLI and MCP. [Workflow planning guide](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md)

The [workflow breadth suite](https://github.com/onfire7777/universal-ai-skills-library/tree/main/tests/workflow-eval/breadth) evaluates plain-language, structured and detailed requests across 24 scenarios. [Execution fixtures](https://github.com/onfire7777/universal-ai-skills-library/tree/main/tests/workflow-eval/execution) run actual document, data and software checks.

### Version 2.5.1 coverage results

| Input | Source-backed operations | Workflow families | Complete original deep workflows | Grounded contributions |
| --- | ---: | ---: | ---: | ---: |
| Plain-language request | 55/55 | 18/18 | 4/4 | 66/86 |
| Separate requirements | 54/55 | 18/18 | 4/4 | 65/77 |
| Requirements with named facets | 55/55 | 18/18 | 4/4 | 63/75 |

All three modes recognized both catalog gaps. The four additional customer-facing prompts passed. On nine further plain-language workflows, the router selected source-backed methods for all 37 operations and connected all 28 required dependencies. Each case supplied only the user’s ordinary request. Codex independently replayed the cases through the installed MCP server. [Release validation](https://github.com/onfire7777/universal-ai-skills-library/actions/runs/46708106678) · [Coverage fixtures](https://github.com/onfire7777/universal-ai-skills-library/tree/v2.5.1/tests/workflow-eval/breadth)

### Version 2.5.0 coverage results

| Input | Requirements supported by a source | Families with a supported operation | Four-step workflows fully covered | Selected contributions supported by a benchmark criterion |
| --- | --- | --- | --- | --- |
| Plain-language request | 47/55 | 17/18 | 2/4 | 55/100 |
| Separate requirements | 48/55 | 17/18 | 3/4 | 61/89 |
| Requirements with object, action, format or other details | 50/55 | 18/18 | 2/4 | 58/81 |

All three modes correctly handled both catalog gaps. The frozen reference build covered 26 of 55 requirements from plain language and 36 of 55 from separate requirements. The release also passed independent execution tests for CSV reconciliation into a Word report, a software regression and keyboard navigation. [Release validation](https://github.com/onfire7777/universal-ai-skills-library/actions/runs/45736495357)
