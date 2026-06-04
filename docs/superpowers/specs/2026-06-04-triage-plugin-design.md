---
slug: triage-plugin-design
spec-type: design
date: 2026-06-04
status: draft
author: mpiccinnonode
target-repo: github.com/mpiccinnonode/claude-triage
---

# Triage Plugin — Design

## Intent

Package the existing user-global `/triage` advisory classifier as a standalone, cross-platform Claude Code plugin so it can be installed on any machine — the author's other machines and the team's — from the `mpiccinnonode` marketplace.

The port is deliberately scoped to a **single skill**. `/triage` is the only candidate that backports cleanly: its architecture (dynamic classification over hardcoded skill names) means it discovers whatever skills/agents are installed on the target machine at runtime and routes to them, rather than importing opinionated workflow skills that would compete with tools already present (e.g. `code-review-graph`).

v1.0 is a small feature build, not a pure repackage: it consolidates the skill's helper scripts to a single cross-platform runtime (Node) and adds MCP-server discovery.

## Goals

- Installable plugin (own GitHub repo) mirroring the `config-doctor` layout.
- Runs on **Windows, macOS, and Linux** with a single runtime dependency: `node`.
- Discovers MCP servers (in addition to skills and agents) and surfaces them as supporting tools in triage's recommendation output.
- No behavioral change to triage's classification, abstract-flow derivation, or phase-mapping logic.

## Non-Goals (YAGNI)

- The code-quality suite (`/code-review`, `/dry`, `/review-then-dry`) — explicitly out. Triage delegates the Review phase to whatever review tool the target machine has.
- Agents, hooks, or MCP servers shipped *by* this plugin.
- Changes to triage's classification taxonomy or output format beyond the MCP supporting-tools addition.

## Background — why these decisions

- **Triage is the only clean backport candidate.** `/review-then-dry` is an orchestrator with hard dependencies on `/code-review` + `/dry`, and those carry author-specific conventions (spec paths, phase structure). Shipping them would import review skills blind to graph-based tools on the target machine — the opposite of the goal.
- **Scripts are path-clean.** The four helper scripts take `$HOME` / `$(pwd)` as explicit arguments (a deliberate "no-env" contract). They hardcode no `~/.claude` paths internally — only the *invocations inside SKILL.md* carry the `~/.claude/skills/triage/` prefix. So the packaging change is confined to SKILL.md.
- **`${CLAUDE_PLUGIN_ROOT}` is the correct base.** Confirmed in use by installed plugins (security-guidance, warp) to reference their own bundled scripts.
- **Windows needs one runtime.** Three of the four scripts are `#!/bin/sh` and Phase 1a uses `python3`. Neither is guaranteed on Windows. `node` is already required and is genuinely cross-platform, so consolidating everything to Node removes the `sh` + `python3` dependencies and makes the plugin Windows-native.

## Architecture

Standalone repo, own per-repo `marketplace.json` (mirrors `config-doctor`).

```
claude-triage/
  .claude-plugin/
    plugin.json            # name "triage", version 1.0.0, repo, MIT, keywords
    marketplace.json       # standalone, owner mpiccinnonode
  skills/
    triage/
      SKILL.md             # invocation paths -> ${CLAUDE_PLUGIN_ROOT}; +MCP row in 2nd pass
      scripts/             # ALL Node (.mjs), cross-platform
        discover-skills.mjs      # + MCP-server source
        resolve-triage-path.mjs  # ported from .sh
        triage-recall.mjs        # ported from .sh
        find-open-specs.mjs      # ported from .sh
      references/
        triage-schema.md         # copied verbatim
        offload-scripts.md       # vendored copy (script-contract doc)
  CLAUDE.md                # what the plugin is + dev notes
  README.md                # install + usage + runtime requirement (node)
  .husky/                  # mirror config-doctor pre-commit tooling
  .markdownlint.yaml
```

Single runtime dependency after the port: **node** (author is on v22; scripts target a conservative baseline — see Open Questions).

## Workstreams

### 1. Package
- Scaffold repo + `.claude-plugin/{plugin.json, marketplace.json}` mirroring `config-doctor`.
- Rewrite the ~5 script-invocation paths in `SKILL.md`: `~/.claude/skills/triage/scripts/X` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/X` (Phases 1a, 1b, 1c, 6).
- Repoint the two `offload-scripts.md` references (SKILL.md + the discover script comment) to `${CLAUDE_PLUGIN_ROOT}/skills/triage/references/offload-scripts.md`.
- Copy `triage-schema.md` verbatim; vendor `offload-scripts.md` into `references/`.
- Add `CLAUDE.md`, `README.md`, husky + markdownlint tooling.

### 2. Node consolidation (Windows portability)
- Port `resolve-triage-path.sh`, `triage-recall.sh`, `find-open-specs.sh` → `.mjs`, preserving each script's existing stdout JSON contract, exit codes, and argument signature exactly (so SKILL.md prose describing them stays accurate).
- Replace the Phase 1a `python3 -c` JSON-pluck (extracting `.path`) with a Node equivalent or a flag on `resolve-triage-path.mjs`.
- Net runtime dependency: `node` only. No `sh`, no `python3`.

### 3. MCP discovery
- `discover-skills.mjs` gains an MCP-server source. Read server declarations from the three locations:
  - user-level `~/.claude.json` (`mcpServers`),
  - project-level `.mcp.json`,
  - plugin manifests that declare `mcpServers`.
- Emit MCP servers into the candidate list as a new `kind` (e.g. `mcp-server`) carrying `{ name, description, scope }`.
- SKILL.md's tool-shaped **second pass** (Phase 4) gains an **MCP** row mapping discovered servers to supporting-tool shapes (library-docs, memory-recall, code-understanding, code-review). Servers surface in the **Supporting Skills** block, not as phase invocations. Concrete motivating case: the target machine's `code-review-graph` plugin ships an MCP server — triage discovers it here automatically, with no plugin-specific knowledge baked into the skill.
- **Documented limitation:** discovery is server-level, not tool-level. A disk scan sees the server (name + description where present), not its individual tool schemas, which are runtime-only. Triage states the server is available; it does not reason about individual MCP tools.

## Behavior preservation

The classification table, abstract-flow derivation, tie-breaking, generic-prompt fallback, persistence model (`.claude/triage/<slug>.yaml` in the *target* project), and confidence calibration are all unchanged. The only output-surface change is the MCP row in the supporting-tools second pass.

## Testing

- **Script parity:** for each ported `.mjs`, assert identical stdout JSON, exit codes, and behavior versus the original `.sh` across the cases in `references/triage-schema.md` and the existing `evals/` (e.g. resolve-path with/without project `.claude/`, recall hit/miss, open-specs empty/non-empty).
- **Cross-platform smoke:** run the four scripts under Node on macOS and on Windows (or a Windows CI runner) to confirm no POSIX assumptions leaked into the ports (path separators, line endings).
- **MCP discovery:** unit-test the new source against fixture `~/.claude.json` / `.mcp.json` / plugin-manifest inputs, including the zero-MCP case (must not error; omits the MCP row).
- **End-to-end:** install the built plugin locally, run `/triage` on a sample task in a repo that has a configured MCP server, and confirm the server appears in Supporting Skills.

## Distribution

- Tag `v1.0.0`; publish via the `mpiccinnonode` marketplace.
- README documents the single prerequisite (`node`) and the install command.

## Open Questions

1. **Node baseline** — author is on v22. Pick a conservative minimum (e.g. Node 18 LTS) for the team and avoid newer-only APIs in the ports.
2. **Marketplace shape** — standalone per-repo `marketplace.json` (matches `config-doctor`) vs. a shared `mpiccinnonode` marketplace aggregating both plugins. Defaulting to standalone for consistency.
</content>
