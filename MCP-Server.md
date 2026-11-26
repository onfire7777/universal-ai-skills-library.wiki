# MCP Server

`skill-router` can run as a **Model Context Protocol** server so that hosted clients (and any MCP-capable agent) reach the exact same routing engine as the CLI.

Source: [`skill-router-cli/`](https://github.com/onfire7777/universal-ai-skills-library/tree/main/skill-router-cli) (`cmd/serve`)

---

## Starting the server

```bash
skill-router serve
```

- **Protocol:** JSON-RPC 2.0 with stateless MCP `2026-07-28` discovery and legacy initialization support.
- **Transport:** stdio (stdin/stdout). It is hand-rolled — no external MCP SDK dependency.
- **Engine:** the same `skillservice` engine the CLI uses. There is no separate routing path, so MCP and CLI behavior are identical by construction (see [Architecture](Architecture#cli-and-mcp-are-two-faces-of-one-engine)).

---

## Exposed tools

The server exposes nine tools.

| Tool | Purpose |
|---|---|
| `route` | Return the single best-match skill for a prompt (with the route / ambiguous / no_route decision). |
| `search_skills` | Search skill names and descriptions for ranked candidates. |
| `load_skill` | Fetch the full `SKILL.md` or a UTF-8 asset by relative path. |
| `skill_bundle` | List files and source links for a skill. |
| `compose` | Assemble a working set. With `pipeline:true`, multi-part requests include a requirement plan alongside the original steps and edges. |
| `workflow_search` | Find applicable sections for one requirement, with source locations and digests. |
| `workflow_plan` | Assign contributions to requirements and show dependencies and gaps. |
| `workflow_load` | Read a stage or one contribution. Manifest mode returns verified file paths, sizes and digests for large loads. |
| `workflow_review` | Reconcile load receipts, host-reported outcomes and outstanding requirements. |

The host performs the work and supplies the test observations. A load receipt identifies delivered files. See [Workflow planning](https://github.com/onfire7777/universal-ai-skills-library/blob/main/docs/WORKFLOW_PLANNING.md) for request shapes and CLI equivalents.

---

## Registering the server with a client

Point any MCP client at the `skill-router serve` command over stdio. A typical MCP client config entry:

```json
{
  "mcpServers": {
    "skill-router": {
      "command": "skill-router",
      "args": ["serve"]
    }
  }
}
```

For Codex, `skill-router sync codex` registers the native executable and checkout when the Codex CLI is available and preserves existing custom registrations. Use `codex mcp get universal-ai-skills` to inspect the resulting configuration. For Claude, use the MCP server block in the client’s config. The [Installation & Setup](Installation-and-Setup#per-client-wiring) page lists per-client config locations.

---

## Windows managed bridge

On Windows there is an additional command group that runs and supervises the bridge as a managed process:

```bash
skill-router mcp status
skill-router mcp start
skill-router mcp stop
skill-router mcp restart
skill-router mcp logs
skill-router mcp watchdog
skill-router mcp setup
```

The bridge config directory is resolved via the `MCP_DIR` environment variable. `skill-router mcp status` is a safe, read-only health check.

---

## When to use MCP vs. the CLI

| Use the **CLI** when | Use **MCP** when |
|---|---|
| You drive the router from a hook/script (`preflight`, `skill`). | The client speaks MCP natively and you want tool-call integration. |
| You want one-shot commands in a terminal. | The client is hosted (no local skill directory) — see the [hosted layer](Agent-Support-Matrix#hosted-layer-api--mcp-only). |

Both reach the same engine, so the routing decisions are the same either way.
