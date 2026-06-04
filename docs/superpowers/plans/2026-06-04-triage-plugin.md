# Triage Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Package the user-global `/triage` skill as a standalone, cross-platform (`node`-only) Claude Code plugin that also discovers MCP servers.

**Architecture:** Single-skill plugin mirroring `config-doctor`'s repo layout. The three POSIX `.sh` helper scripts are ported to Node `.mjs` (eliminating `sh`/`jq`/`awk`/`sed`/`tr`/`python3`); `discover-skills.mjs` drops its `yq` spawn (using its existing inline parser) and gains an MCP-server discovery source. Each ported script preserves its predecessor's exact stdout contract, verified by golden-output parity tests.

**Tech Stack:** Node ≥ 18 (ESM `.mjs`), `node:test` + `node:assert` (no test-framework dependency), `${CLAUDE_PLUGIN_ROOT}` for in-plugin paths.

---

## Source references (read before starting)

The originals being ported live in the author's user-global skill dir. Treat them as read-only reference:

- `~/.claude/skills/triage/scripts/resolve-triage-path.sh`
- `~/.claude/skills/triage/scripts/find-open-specs.sh`
- `~/.claude/skills/triage/scripts/triage-recall.sh`
- `~/.claude/skills/triage/scripts/discover-skills.mjs`
- `~/.claude/skills/triage/SKILL.md`
- `~/.claude/skills/triage/references/triage-schema.md`
- `~/.claude/skills/_conventions/offload-scripts.md`

Design spec: `docs/superpowers/specs/2026-06-04-triage-plugin-design.md`.

## File Structure

```
claude-triage/                          # repo root (github.com/mpiccinnonode/claude-triage)
  .claude-plugin/
    plugin.json                         # plugin manifest (name, version, repo)
    marketplace.json                    # standalone marketplace, owner mpiccinnonode
  skills/triage/
    SKILL.md                            # paths -> ${CLAUDE_PLUGIN_ROOT}; +MCP 2nd-pass row
    scripts/
      discover-skills.mjs               # MODIFIED: drop yq spawn; + MCP discovery
      resolve-triage-path.mjs           # PORTED from .sh (+ --path-only)
      triage-recall.mjs                 # PORTED from .sh
      find-open-specs.mjs               # PORTED from .sh
    references/
      triage-schema.md                  # copied verbatim
      offload-scripts.md                # vendored copy
  test/
    fixtures/                           # input trees + JSON fixtures for tests
    golden/                             # captured legacy stdout for parity
    resolve-triage-path.test.mjs
    find-open-specs.test.mjs
    triage-recall.test.mjs
    discover-skills.test.mjs
  package.json                          # { "test": "node --test test/" }
  .markdownlint.yaml
  CLAUDE.md
  README.md
  .gitignore
```

Responsibilities: each `scripts/*.mjs` is one self-contained CLI with a fixed argv signature and a stdout JSON/text contract. Each `test/*.test.mjs` verifies exactly one script. `discover-skills.mjs` is the only script with new behavior (MCP); the other three are contract-preserving ports.

---

### Task 0: Scaffold repo, manifests, and copied assets

**Files:**
- Create: `~/Projects/GitHub/claude-triage/.gitignore`
- Create: `~/Projects/GitHub/claude-triage/package.json`
- Create: `~/Projects/GitHub/claude-triage/.claude-plugin/plugin.json`
- Create: `~/Projects/GitHub/claude-triage/.claude-plugin/marketplace.json`
- Create: `~/Projects/GitHub/claude-triage/.markdownlint.yaml`
- Create: `~/Projects/GitHub/claude-triage/README.md`
- Create: `~/Projects/GitHub/claude-triage/CLAUDE.md`
- Create: `~/Projects/GitHub/claude-triage/skills/triage/references/triage-schema.md` (copied)
- Create: `~/Projects/GitHub/claude-triage/skills/triage/references/offload-scripts.md` (vendored copy)

- [ ] **Step 1: Initialize git and directory tree**

```bash
cd ~/Projects/GitHub/claude-triage
git init
mkdir -p .claude-plugin skills/triage/scripts skills/triage/references test/fixtures test/golden
```

- [ ] **Step 2: Write `.gitignore`**

```
node_modules/
.DS_Store
```

- [ ] **Step 3: Write `package.json`**

```json
{
  "name": "triage-plugin",
  "version": "1.0.0",
  "description": "Advisory task classifier that routes natural-language tasks to the right installed skill, agent, or MCP server.",
  "private": true,
  "type": "module",
  "engines": { "node": ">=18" },
  "scripts": {
    "test": "node --test test/"
  }
}
```

- [ ] **Step 4: Write `.claude-plugin/plugin.json`**

```json
{
  "name": "triage",
  "version": "1.0.0",
  "description": "Advisory task classifier — reads your installed skills, agents, and MCP servers, classifies a task into a workflow shape, and maps each phase to the best available invocation. Never dispatches agents or edits code.",
  "author": { "name": "mpiccinnonode" },
  "repository": "https://github.com/mpiccinnonode/claude-triage",
  "license": "MIT",
  "keywords": ["triage", "routing", "skills", "workflow", "onboarding", "mcp"]
}
```

- [ ] **Step 5: Write `.claude-plugin/marketplace.json`**

```json
{
  "name": "mpiccinnonode",
  "owner": { "name": "mpiccinnonode" },
  "metadata": {
    "description": "Claude Code plugins by mpiccinnonode",
    "homepage": "https://github.com/mpiccinnonode/claude-triage"
  },
  "plugins": [
    {
      "name": "triage",
      "version": "1.0.0",
      "source": "./",
      "description": "Advisory task classifier that routes tasks to the best available skill, agent, or MCP server."
    }
  ]
}
```

- [ ] **Step 6: Write `.markdownlint.yaml`** (copy config-doctor's; if unavailable use this minimal baseline)

```yaml
default: true
MD013: false
MD033: false
MD041: false
```

- [ ] **Step 7: Copy reference docs verbatim**

```bash
cd ~/Projects/GitHub/claude-triage
cp ~/.claude/skills/triage/references/triage-schema.md skills/triage/references/triage-schema.md
cp ~/.claude/skills/_conventions/offload-scripts.md skills/triage/references/offload-scripts.md
```

- [ ] **Step 8: Write `README.md`**

```markdown
# triage

Advisory task classifier for Claude Code. Describe a task in natural language and `/triage` classifies it into a workflow shape, then maps each phase to the best-matching skill, agent, or MCP server you actually have installed — or emits a copy-pasteable prompt when nothing matches.

## Requirements

- **Node ≥ 18** (the only runtime dependency; all helper scripts are Node — no shell, jq, python, or yq needed).

## Install

```
/plugin marketplace add mpiccinnonode/claude-triage
/plugin install triage@mpiccinnonode
```

## Usage

```
/triage <task description>
```

Triage never dispatches agents or edits code — it recommends and records a triage decision at `.claude/triage/<slug>.yaml` in your project.
```

- [ ] **Step 9: Write `CLAUDE.md`** (project-dev notes)

```markdown
# triage plugin — dev notes

Single-skill plugin packaging the `/triage` classifier.

- Skill body: `skills/triage/SKILL.md`. In-plugin paths use `${CLAUDE_PLUGIN_ROOT}`.
- Helper scripts: `skills/triage/scripts/*.mjs` — Node only, no shell/jq/python/yq.
- Each script has a fixed argv signature + stdout contract documented in its header. Three were ported 1:1 from POSIX `.sh`; parity is locked by golden-output tests in `test/`.
- `discover-skills.mjs` additionally discovers MCP servers (project `.mcp.json`, `~/.claude.json` per-project entry, and plugin `.mcp.json`).
- Run tests: `npm test` (uses node:test, no deps).
```

- [ ] **Step 10: Commit**

```bash
cd ~/Projects/GitHub/claude-triage
git add -A
git commit -m "chore: scaffold triage plugin (manifests, tooling, copied references)"
```

---

### Task 1: Port `resolve-triage-path.sh` → `resolve-triage-path.mjs`

Adds a `--path-only` flag so the skill no longer pipes through `python3` to extract `.path`.

**Files:**
- Create: `~/Projects/GitHub/claude-triage/skills/triage/scripts/resolve-triage-path.mjs`
- Create: `~/Projects/GitHub/claude-triage/test/resolve-triage-path.test.mjs`

- [ ] **Step 1: Write the failing parity test**

```js
// test/resolve-triage-path.test.mjs
import { test } from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { mkdtempSync, mkdirSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const SCRIPT = fileURLToPath(new URL("../skills/triage/scripts/resolve-triage-path.mjs", import.meta.url));
const run = (args) => execFileSync("node", [SCRIPT, ...args], { encoding: "utf8" });
const runFail = (args) => {
  try { execFileSync("node", [SCRIPT, ...args], { encoding: "utf8", stdio: ["pipe", "pipe", "pipe"] }); return null; }
  catch (e) { return { status: e.status, stderr: e.stderr }; }
};

test("project triage dir present -> scope project", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  mkdirSync(join(root, ".claude", "triage"), { recursive: true });
  const out = JSON.parse(run(["--root", root, "--home", "/home/x"]));
  assert.deepEqual(out, { path: join(root, ".claude", "triage"), scope: "project" });
});

test(".claude present but no triage dir -> scope project, path still triage", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  mkdirSync(join(root, ".claude"), { recursive: true });
  const out = JSON.parse(run(["--root", root, "--home", "/home/x"]));
  assert.deepEqual(out, { path: join(root, ".claude", "triage"), scope: "project" });
});

test("no .claude, existing user-global triage -> scope user", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  const home = mkdtempSync(join(tmpdir(), "home-"));
  const slug = root.replaceAll("/", "-");
  mkdirSync(join(home, ".claude", "projects", slug, "triage"), { recursive: true });
  const out = JSON.parse(run(["--root", root, "--home", home]));
  assert.deepEqual(out, { path: join(home, ".claude", "projects", slug, "triage"), scope: "user" });
});

test("nothing configured -> null/null", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  const home = mkdtempSync(join(tmpdir(), "home-"));
  const out = JSON.parse(run(["--root", root, "--home", home]));
  assert.deepEqual(out, { path: null, scope: null });
});

test("--path-only emits bare path", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  mkdirSync(join(root, ".claude", "triage"), { recursive: true });
  const out = run(["--root", root, "--home", "/home/x", "--path-only"]).trim();
  assert.equal(out, join(root, ".claude", "triage"));
});

test("--path-only on null emits empty line", () => {
  const root = mkdtempSync(join(tmpdir(), "tr-"));
  const home = mkdtempSync(join(tmpdir(), "home-"));
  const out = run(["--root", root, "--home", home, "--path-only"]);
  assert.equal(out, "\n");
});

test("relative --root exits 2", () => {
  const r = runFail(["--root", "rel/path", "--home", "/home/x"]);
  assert.equal(r.status, 2);
  assert.match(r.stderr, /must be absolute/);
});

test("missing --home exits 2", () => {
  const r = runFail(["--root", "/abs"]);
  assert.equal(r.status, 2);
  assert.match(r.stderr, /--home is required/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd ~/Projects/GitHub/claude-triage && node --test test/resolve-triage-path.test.mjs`
Expected: FAIL — `Cannot find module .../resolve-triage-path.mjs`.

- [ ] **Step 3: Write `resolve-triage-path.mjs`**

```js
#!/usr/bin/env node
// Serves: triage SKILL.md — storage path detection (Phase 6, Phase 1a active check).
// Inputs (argv): --root <abs> --home <abs> [--path-only]
// stdout (default): {"path":"<abs>","scope":"project"|"user"} | {"path":null,"scope":null}
// stdout (--path-only): the resolved path, or an empty line if null (replaces the old python3 pluck).
// Precedence: <root>/.claude/triage/  >  <root>/.claude/ exists  >  <home>/.claude/projects/<slug>/triage/  >  null.
// slug = <root> with '/' -> '-'. Exit 0 on success; exit 2 + stderr on bad argv.
import { statSync } from "node:fs";
import { isAbsolute, join } from "node:path";

function die(msg) { process.stderr.write(`resolve-triage-path: ${msg}\n`); process.exit(2); }
function isDir(p) { try { return statSync(p).isDirectory(); } catch { return false; } }

const argv = process.argv.slice(2);
let root = "", home = "", pathOnly = false;
for (let i = 0; i < argv.length; i++) {
  const a = argv[i];
  if (a === "--root") { if (i + 1 >= argv.length) die("--root requires a value"); root = argv[++i]; }
  else if (a === "--home") { if (i + 1 >= argv.length) die("--home requires a value"); home = argv[++i]; }
  else if (a === "--path-only") { pathOnly = true; }
  else die(`unknown arg: ${a}`);
}
if (!root) die("--root is required");
if (!home) die("--home is required");
if (!isAbsolute(root)) die(`--root must be absolute: ${root}`);
if (!isAbsolute(home)) die(`--home must be absolute: ${home}`);

const projectTriage = join(root, ".claude", "triage");
let result;
if (isDir(projectTriage)) result = { path: projectTriage, scope: "project" };
else if (isDir(join(root, ".claude"))) result = { path: projectTriage, scope: "project" };
else {
  const slug = root.replaceAll("/", "-");
  const userTriage = join(home, ".claude", "projects", slug, "triage");
  result = isDir(userTriage) ? { path: userTriage, scope: "user" } : { path: null, scope: null };
}

process.stdout.write(pathOnly ? `${result.path ?? ""}\n` : `${JSON.stringify(result)}\n`);
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd ~/Projects/GitHub/claude-triage && node --test test/resolve-triage-path.test.mjs`
Expected: PASS — all 8 subtests ok.

- [ ] **Step 5: Commit**

```bash
git add skills/triage/scripts/resolve-triage-path.mjs test/resolve-triage-path.test.mjs
git commit -m "feat: port resolve-triage-path to node with --path-only"
```

---

### Task 2: Port `find-open-specs.sh` → `find-open-specs.mjs`

**Files:**
- Create: `~/Projects/GitHub/claude-triage/skills/triage/scripts/find-open-specs.mjs`
- Create: `~/Projects/GitHub/claude-triage/test/find-open-specs.test.mjs`

- [ ] **Step 1: Write the failing test**

```js
// test/find-open-specs.test.mjs
import { test } from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { mkdtempSync, mkdirSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const SCRIPT = fileURLToPath(new URL("../skills/triage/scripts/find-open-specs.mjs", import.meta.url));
const run = (args) => execFileSync("node", [SCRIPT, ...args], { encoding: "utf8" });
const runFail = (args) => {
  try { execFileSync("node", [SCRIPT, ...args], { encoding: "utf8", stdio: ["pipe", "pipe", "pipe"] }); return null; }
  catch (e) { return { status: e.status, stderr: e.stderr }; }
};

test("no specs dir -> empty array", () => {
  const root = mkdtempSync(join(tmpdir(), "fos-"));
  assert.deepEqual(JSON.parse(run(["--root", root])), []);
});

test("finds .md recursively, sorted by path, slug is basename minus .md", () => {
  const root = mkdtempSync(join(tmpdir(), "fos-"));
  mkdirSync(join(root, "specs", "sub"), { recursive: true });
  writeFileSync(join(root, "specs", "b-feature.md"), "x");
  writeFileSync(join(root, "specs", "a-feature.md"), "x");
  writeFileSync(join(root, "specs", "sub", "c-feature.md"), "x");
  writeFileSync(join(root, "specs", "ignore.txt"), "x");
  const out = JSON.parse(run(["--root", root]));
  assert.deepEqual(out, [
    { slug: "a-feature", path: join(root, "specs", "a-feature.md") },
    { slug: "b-feature", path: join(root, "specs", "b-feature.md") },
    { slug: "c-feature", path: join(root, "specs", "sub", "c-feature.md") },
  ]);
});

test("relative root exits 2", () => {
  const r = runFail(["--root", "rel"]);
  assert.equal(r.status, 2);
  assert.match(r.stderr, /must be absolute/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test test/find-open-specs.test.mjs`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `find-open-specs.mjs`**

```js
#!/usr/bin/env node
// Serves: triage SKILL.md — open-specs scan (Phase 1c).
// Inputs (argv): --root <abs>
// stdout: JSON array of { "slug": "<basename-minus-md>", "path": "<abs>" }, recursive under <root>/specs, sorted by path.
// Missing specs/ -> []. Exit 2 + stderr on missing/relative/non-dir --root.
import { statSync, readdirSync } from "node:fs";
import { isAbsolute, join, basename } from "node:path";

function die(msg) { process.stderr.write(`find-open-specs: ${msg}\n`); process.exit(2); }
function isDir(p) { try { return statSync(p).isDirectory(); } catch { return false; } }

const argv = process.argv.slice(2);
let root = "";
for (let i = 0; i < argv.length; i++) {
  const a = argv[i];
  if (a === "--root") { if (i + 1 >= argv.length) die("--root requires a value"); root = argv[++i]; }
  else die(`unknown arg: ${a}`);
}
if (!root) die("--root is required");
if (!isAbsolute(root)) die(`--root must be absolute: ${root}`);
if (!isDir(root)) die(`root is not a directory: ${root}`);

const specsDir = join(root, "specs");
if (!isDir(specsDir)) { process.stdout.write("[]\n"); process.exit(0); }

const files = [];
(function walk(dir) {
  for (const e of readdirSync(dir, { withFileTypes: true })) {
    const full = join(dir, e.name);
    if (e.isDirectory()) walk(full);
    else if (e.isFile() && e.name.endsWith(".md")) files.push(full);
  }
})(specsDir);

files.sort();
const out = files.map((f) => ({ slug: basename(f).replace(/\.md$/, ""), path: f }));
process.stdout.write(`${JSON.stringify(out)}\n`);
```

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test test/find-open-specs.test.mjs`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add skills/triage/scripts/find-open-specs.mjs test/find-open-specs.test.mjs
git commit -m "feat: port find-open-specs to node (drops jq/find dependency)"
```

---

### Task 3: Port `triage-recall.sh` → `triage-recall.mjs`

**Files:**
- Create: `~/Projects/GitHub/claude-triage/skills/triage/scripts/triage-recall.mjs`
- Create: `~/Projects/GitHub/claude-triage/test/triage-recall.test.mjs`

- [ ] **Step 1: Write the failing test**

```js
// test/triage-recall.test.mjs
import { test } from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { mkdtempSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const SCRIPT = fileURLToPath(new URL("../skills/triage/scripts/triage-recall.mjs", import.meta.url));
const run = (args) => execFileSync("node", [SCRIPT, ...args], { encoding: "utf8" });
const runFail = (args) => {
  try { execFileSync("node", [SCRIPT, ...args], { encoding: "utf8", stdio: ["pipe", "pipe", "pipe"] }); return null; }
  catch (e) { return { status: e.status, stderr: e.stderr }; }
};

function seed() {
  const dir = mkdtempSync(join(tmpdir(), "tri-"));
  writeFileSync(join(dir, "add-auth.yaml"),
    'task: "Add SSO login"\nstatus: in_progress\ncreated: 2026-06-01\nclassification: Logic Feature\n');
  writeFileSync(join(dir, "fix-bug.draft.yaml"),
    "task: Fix flaky test\nstatus: draft\ncreated: 2026-06-02\nclassification: Bug Fix\n");
  writeFileSync(join(dir, "done-thing.yaml"),
    "task: Old thing\nstatus: resolved\ncreated: 2026-05-01\nclassification: Refactor\n");
  return dir;
}

test("--active --json lists draft + in_progress, sorted by filename", () => {
  const dir = seed();
  const out = JSON.parse(run(["--dir", dir, "--active", "--json"]));
  assert.deepEqual(out.map((r) => r.slug), ["add-auth", "fix-bug"]);
  assert.equal(out[0].status, "in_progress");
  assert.equal(out[0].task, "Add SSO login");      // double-quotes stripped
  assert.equal(out[1].slug, "fix-bug");             // .draft suffix stripped
  assert.equal(out[1].status, "draft");
});

test("--find is case-insensitive substring on task", () => {
  const dir = seed();
  const out = JSON.parse(run(["--dir", dir, "--find", "SSO", "--json"]));
  assert.deepEqual(out.map((r) => r.slug), ["add-auth"]);
});

test("--show emits full YAML body with leading # path", () => {
  const dir = seed();
  const out = run(["--dir", dir, "--show", "add-auth"]);
  assert.match(out, new RegExp(`^# ${dir.replaceAll("\\\\", "\\\\\\\\")}.*add-auth\\.yaml\\n`));
  assert.match(out, /task: "Add SSO login"/);
});

test("--show falls back to .draft.yaml", () => {
  const dir = seed();
  const out = run(["--dir", dir, "--show", "fix-bug"]);
  assert.match(out, /status: draft/);
});

test("missing dir -> empty json array, exit 0", () => {
  const out = run(["--dir", "/no/such/dir/here", "--active", "--json"]);
  assert.equal(out, "[]\n");
});

test("no matches -> empty json array", () => {
  const dir = seed();
  const out = run(["--dir", dir, "--find", "zzz-nomatch", "--json"]);
  assert.equal(out, "[]\n");
});

test("no mode -> exit 2", () => {
  const dir = seed();
  const r = runFail(["--dir", dir]);
  assert.equal(r.status, 2);
  assert.match(r.stderr, /one of --active\|--find\|--show/);
});

test("relative --dir -> exit 2", () => {
  const r = runFail(["--dir", "rel", "--active"]);
  assert.equal(r.status, 2);
  assert.match(r.stderr, /must be absolute/);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `node --test test/triage-recall.test.mjs`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `triage-recall.mjs`**

```js
#!/usr/bin/env node
// Serves: triage SKILL.md — cross-session retrieval of triage records.
// The single read path for <dir>/*.yaml (SKILL.md forbids inline globbing).
// Inputs (argv):
//   --dir <abs>       required — triage dir (from resolve-triage-path).
//   --active          list records with status in {draft, in_progress}.
//   --find <query>    case-insensitive substring match on the task field.
//   --show <slug>     emit one record (slug = filename minus .yaml / .draft.yaml).
//   --json            machine-readable JSON (default: human-readable).
// Exactly one of --active|--find|--show. Exit 0 even when empty; exit 2 + stderr on bad argv.
import { statSync, readdirSync, readFileSync, existsSync } from "node:fs";
import { isAbsolute, join, basename } from "node:path";

function die(msg) { process.stderr.write(`triage-recall: ${msg}\n`); process.exit(2); }
function isDir(p) { try { return statSync(p).isDirectory(); } catch { return false; } }
function isFile(p) { try { return statSync(p).isFile(); } catch { return false; } }

const argv = process.argv.slice(2);
let dir = "", mode = "", query = "", slug = "", json = false;
for (let i = 0; i < argv.length; i++) {
  const a = argv[i];
  if (a === "--dir") { if (i + 1 >= argv.length) die("--dir requires value"); dir = argv[++i]; }
  else if (a === "--active") { mode = "active"; }
  else if (a === "--find") { mode = "find"; if (i + 1 >= argv.length) die("--find requires query"); query = argv[++i]; }
  else if (a === "--show") { mode = "show"; if (i + 1 >= argv.length) die("--show requires slug"); slug = argv[++i]; }
  else if (a === "--json") { json = true; }
  else die(`unknown arg: ${a}`);
}
if (!dir) die("--dir is required");
if (!mode) die("one of --active|--find|--show is required");
if (!isAbsolute(dir)) die(`--dir must be absolute: ${dir}`);

if (!isDir(dir)) { process.stdout.write(json ? "[]\n" : "(no triage records)\n"); process.exit(0); }

// Extract a single top-level scalar `^field: value`; strip a leading and a trailing quote
// independently (mirrors the original awk gsub behavior). Returns "" when absent.
function yamlField(content, field) {
  const esc = field.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
  const m = content.match(new RegExp(`^${esc}:[ \\t]*(.*)$`, "m"));
  if (!m) return "";
  return m[1].replace(/^["']/, "").replace(/["']$/, "");
}

function baseSlug(file) {
  return basename(file).replace(/\.yaml$/, "").replace(/\.draft$/, "");
}

function listYaml() {
  return readdirSync(dir, { withFileTypes: true })
    .filter((e) => e.isFile() && e.name.endsWith(".yaml"))
    .map((e) => join(dir, e.name))
    .sort();
}

function record(file) {
  const c = readFileSync(file, "utf8");
  return {
    slug: baseSlug(file),
    status: yamlField(c, "status"),
    task: yamlField(c, "task"),
    created: yamlField(c, "created"),
    classification: yamlField(c, "classification"),
    path: file,
  };
}

let matches = [];
if (mode === "active") {
  matches = listYaml().filter((f) => {
    const s = yamlField(readFileSync(f, "utf8"), "status");
    return s === "draft" || s === "in_progress";
  });
} else if (mode === "find") {
  const needle = query.toLowerCase();
  matches = listYaml().filter((f) => yamlField(readFileSync(f, "utf8"), "task").toLowerCase().includes(needle));
} else if (mode === "show") {
  for (const cand of [join(dir, `${slug}.yaml`), join(dir, `${slug}.draft.yaml`)]) {
    if (isFile(cand)) matches.push(cand);
  }
}

if (matches.length === 0) {
  process.stdout.write(json ? "[]\n" : "(no matching triage records)\n");
  process.exit(0);
}

if (json) {
  process.stdout.write(`${JSON.stringify(matches.map(record))}\n`);
} else if (mode === "show") {
  const f = matches[0];
  process.stdout.write(`# ${f}\n${readFileSync(f, "utf8")}`);
} else {
  let out = "";
  for (const f of matches) {
    const r = record(f);
    out += `${r.slug}  [${r.status}]  ${r.task}\n`;
    if (r.created) out += `  created: ${r.created}\n`;
    if (r.classification) out += `  classification: ${r.classification}\n`;
    out += `  path: ${f}\n\n`;
  }
  process.stdout.write(out);
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `node --test test/triage-recall.test.mjs`
Expected: PASS — all 8 subtests ok.

- [ ] **Step 5: Optional cross-check against the legacy script (dev machine only)**

On a POSIX machine where the original is available, confirm the JSON outputs match semantically:

```bash
LEGACY=~/.claude/skills/triage/scripts/triage-recall.sh
NEW=~/Projects/GitHub/claude-triage/skills/triage/scripts/triage-recall.mjs
# seed a temp dir as in the test, then:
diff <(sh "$LEGACY" --dir "$D" --active --json | node -e 'process.stdout.write(JSON.stringify(JSON.parse(require("fs").readFileSync(0))))') \
     <(node "$NEW" --dir "$D" --active --json | node -e 'process.stdout.write(JSON.stringify(JSON.parse(require("fs").readFileSync(0))))')
```
Expected: no diff. (Informational — the node:test suite is the gate.)

- [ ] **Step 6: Commit**

```bash
git add skills/triage/scripts/triage-recall.mjs test/triage-recall.test.mjs
git commit -m "feat: port triage-recall to node (drops awk/sed/tr/mktemp dependency)"
```

---

### Task 4: Modify `discover-skills.mjs` — drop `yq`, add MCP discovery

Two changes: (a) remove the `yq` spawn so the script is pure Node (the existing inline parser already covers `name`/`description`); (b) add an MCP-server source emitting `kind: "mcp-server"` records.

**Files:**
- Create then modify: `~/Projects/GitHub/claude-triage/skills/triage/scripts/discover-skills.mjs`
- Create: `~/Projects/GitHub/claude-triage/test/discover-skills.test.mjs`

- [ ] **Step 1: Seed the script from the original, minus the `yq` spawn**

Copy the original, then remove the `yq` dependency. Concretely:

```bash
cp ~/.claude/skills/triage/scripts/discover-skills.mjs \
   ~/Projects/GitHub/claude-triage/skills/triage/scripts/discover-skills.mjs
```

Then edit the copy:
1. Delete the line `import { spawnSync } from "node:child_process";`.
2. Replace the entire `parseYaml(block, path)` function with a direct call to the inline parser:

```js
// yq removed for cross-platform portability: triage only needs the top-level
// `name` and `description` scalars, which parseYamlFallback handles for plain,
// quoted, and block-scalar forms. No external YAML tool is required.
function parseYaml(block /*, path */) {
  return parseYamlFallback(block);
}
```

3. In the header comment, change the `Dependencies:` line to: `// Dependencies: node >= 18. No external tools.`

- [ ] **Step 2: Write the failing MCP test**

```js
// test/discover-skills.test.mjs
import { test } from "node:test";
import assert from "node:assert/strict";
import { execFileSync } from "node:child_process";
import { mkdtempSync, mkdirSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const SCRIPT = fileURLToPath(new URL("../skills/triage/scripts/discover-skills.mjs", import.meta.url));
const run = (root, home) => JSON.parse(execFileSync("node", [SCRIPT, root, home], { encoding: "utf8" }));

function mkSkill(dir, name, desc) {
  mkdirSync(dir, { recursive: true });
  writeFileSync(join(dir, "SKILL.md"), `---\nname: ${name}\ndescription: ${desc}\n---\n# ${name}\n`);
}

test("still discovers skills with yq absent (inline parser)", () => {
  const root = mkdtempSync(join(tmpdir(), "ds-root-"));
  const home = mkdtempSync(join(tmpdir(), "ds-home-"));
  mkSkill(join(root, ".claude", "skills", "foo"), "foo", "does foo things");
  const out = run(root, home);
  const foo = out.find((r) => r.name === "foo");
  assert.ok(foo, "foo skill discovered");
  assert.equal(foo.kind, "skill");
  assert.equal(foo.scope, "project-local");
});

test("discovers MCP servers from project .mcp.json (wrapped form)", () => {
  const root = mkdtempSync(join(tmpdir(), "ds-root-"));
  const home = mkdtempSync(join(tmpdir(), "ds-home-"));
  writeFileSync(join(root, ".mcp.json"),
    JSON.stringify({ mcpServers: { serena: { command: "serena", description: "semantic code tools" } } }));
  const out = run(root, home);
  const m = out.find((r) => r.kind === "mcp-server" && r.name === "serena");
  assert.ok(m, "serena MCP discovered");
  assert.equal(m.scope, "project-local");
  assert.equal(m.description, "semantic code tools");
});

test("discovers MCP servers from ~/.claude.json per-project entry", () => {
  const root = mkdtempSync(join(tmpdir(), "ds-root-"));
  const home = mkdtempSync(join(tmpdir(), "ds-home-"));
  writeFileSync(join(home, ".claude.json"),
    JSON.stringify({ mcpServers: {}, projects: { [root]: { mcpServers: { angular: { command: "ng-mcp" } } } } }));
  const out = run(root, home);
  const m = out.find((r) => r.kind === "mcp-server" && r.name === "angular");
  assert.ok(m, "angular MCP discovered from per-project entry");
  assert.equal(m.scope, "user-global");
  assert.equal(m.description, "");           // no description in config -> empty string
});

test("discovers MCP servers from plugin .mcp.json (bare map form)", () => {
  const root = mkdtempSync(join(tmpdir(), "ds-root-"));
  const home = mkdtempSync(join(tmpdir(), "ds-home-"));
  const pdir = join(home, ".claude", "plugins", "cache", "acme", "code-review-graph", "1.0.0");
  mkdirSync(pdir, { recursive: true });
  writeFileSync(join(pdir, ".mcp.json"),
    JSON.stringify({ "code-review-graph": { command: "crg", description: "graph-based code review" } }));
  const out = run(root, home);
  const m = out.find((r) => r.kind === "mcp-server" && r.name === "code-review-graph");
  assert.ok(m, "plugin MCP server discovered (bare map)");
  assert.equal(m.scope, "plugin-installed");
});

test("zero MCP config -> no mcp-server records, no error", () => {
  const root = mkdtempSync(join(tmpdir(), "ds-root-"));
  const home = mkdtempSync(join(tmpdir(), "ds-home-"));
  const out = run(root, home);
  assert.equal(out.filter((r) => r.kind === "mcp-server").length, 0);
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `node --test test/discover-skills.test.mjs`
Expected: FAIL — the skill test passes, but the four MCP tests fail (no `mcp-server` records yet).

- [ ] **Step 4: Add the MCP discovery code to `discover-skills.mjs`**

Add these helpers above `main()`:

```js
function readJsonSafe(file) {
  try { return JSON.parse(readFileSync(file, "utf8")); } catch { return null; }
}

// Accepts either the wrapped form ({ mcpServers: { name: cfg } }) used by
// project .mcp.json and ~/.claude.json, or the bare map ({ name: cfg }) used
// by plugin .mcp.json files. Returns the name->config object, or {}.
function serverMapOf(parsed) {
  if (!parsed || typeof parsed !== "object" || Array.isArray(parsed)) return {};
  if (parsed.mcpServers && typeof parsed.mcpServers === "object" && !Array.isArray(parsed.mcpServers)) {
    return parsed.mcpServers;
  }
  return parsed;
}

function mcpRecordsFrom(parsed, scope, path) {
  const out = [];
  for (const [name, cfg] of Object.entries(serverMapOf(parsed))) {
    if (!cfg || typeof cfg !== "object") continue;
    const description = typeof cfg.description === "string" ? cfg.description : "";
    out.push({ scope, kind: "mcp-server", name, description, path });
  }
  return out;
}

// Find plugin-shipped .mcp.json files within the plugins dir (bounded depth).
function findPluginMcpFiles(root, maxDepth = 6) {
  const found = [];
  if (!existsSync(root)) return found;
  (function recurse(dir, depth) {
    if (depth > maxDepth) return;
    let entries;
    try { entries = readdirSync(dir, { withFileTypes: true }); } catch { return; }
    for (const e of entries) {
      const full = join(dir, e.name);
      if (e.isFile() && e.name === ".mcp.json") found.push(full);
      else if (e.isDirectory()) recurse(full, depth + 1);
    }
  })(root, 0);
  return found;
}

function discoverMcp(projectRoot, homeDir) {
  const out = [];
  // 1. Project-level .mcp.json (wrapped form).
  const projMcp = join(projectRoot, ".mcp.json");
  if (existsSync(projMcp)) out.push(...mcpRecordsFrom(readJsonSafe(projMcp), "project-local", projMcp));
  // 2. User-level ~/.claude.json: global + this project's per-project entry.
  const userCfg = join(homeDir, ".claude.json");
  if (existsSync(userCfg)) {
    const j = readJsonSafe(userCfg);
    if (j) {
      if (j.mcpServers) out.push(...mcpRecordsFrom({ mcpServers: j.mcpServers }, "user-global", userCfg));
      const proj = j.projects && j.projects[projectRoot];
      if (proj && proj.mcpServers) out.push(...mcpRecordsFrom({ mcpServers: proj.mcpServers }, "user-global", userCfg));
    }
  }
  // 3. Plugin-shipped .mcp.json (bare map form).
  for (const f of findPluginMcpFiles(join(homeDir, ".claude", "plugins"))) {
    out.push(...mcpRecordsFrom(readJsonSafe(f), "plugin-installed", f));
  }
  // Dedupe by scope+name (a server can legitimately appear in more than one source).
  const seen = new Set();
  return out.filter((r) => {
    const k = `${r.scope}::${r.name}`;
    return seen.has(k) ? false : (seen.add(k), true);
  });
}
```

Then, at the end of `main()` just before the `process.stdout.write(...)` line, append the MCP records:

```js
  out.push(...discoverMcp(projectRoot, homeDir));

  process.stdout.write(JSON.stringify(out) + "\n");
```

- [ ] **Step 5: Run test to verify it passes**

Run: `node --test test/discover-skills.test.mjs`
Expected: PASS — all 5 subtests ok.

- [ ] **Step 6: Run the full suite**

Run: `cd ~/Projects/GitHub/claude-triage && npm test`
Expected: PASS — all four test files green.

- [ ] **Step 7: Commit**

```bash
git add skills/triage/scripts/discover-skills.mjs test/discover-skills.test.mjs
git commit -m "feat: discover MCP servers and drop yq dependency from discover-skills"
```

---

### Task 5: Port `SKILL.md` — plugin paths, `--path-only`, MCP second-pass row

**Files:**
- Create: `~/Projects/GitHub/claude-triage/skills/triage/SKILL.md` (start from the original copy)

- [ ] **Step 1: Copy the original SKILL.md as the starting point**

```bash
cp ~/.claude/skills/triage/SKILL.md ~/Projects/GitHub/claude-triage/skills/triage/SKILL.md
```

- [ ] **Step 2: Rewrite every script-invocation path to `${CLAUDE_PLUGIN_ROOT}`**

Replace each occurrence of `~/.claude/skills/triage/scripts/` with `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/`, and update the ported extensions `.sh` → `.mjs`. The affected invocations are:

- Phase 1a: `triage-recall.sh` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/triage-recall.mjs` (run with `node`)
- Phase 1a: `resolve-triage-path.sh` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/resolve-triage-path.mjs`
- Phase 1b: `discover-skills.mjs` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/discover-skills.mjs`
- Phase 1c: `find-open-specs.sh` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/find-open-specs.mjs`
- Phase 6: `resolve-triage-path.sh` → `${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/resolve-triage-path.mjs`

Invoke every script with an explicit `node` prefix (no reliance on the executable bit, which does not survive on Windows). Example for Phase 1b:

```
node "${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/discover-skills.mjs" "$(pwd)" "$HOME"
```

- [ ] **Step 3: Replace the Phase 1a `python3` pluck with `--path-only`**

The original Phase 1a resolves the dir like this:

```
--dir "$(~/.claude/skills/triage/scripts/resolve-triage-path.sh --root "$(pwd)" --home "$HOME" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["path"] or "")')"
```

Replace it with the `--path-only` flag (no `python3`):

```
--dir "$(node "${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/resolve-triage-path.mjs" --root "$(pwd)" --home "$HOME" --path-only)"
```

And update the full Phase 1a recall invocation to use `node` + `.mjs`:

```
node "${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/triage-recall.mjs" \
  --dir "$(node "${CLAUDE_PLUGIN_ROOT}/skills/triage/scripts/resolve-triage-path.mjs" --root "$(pwd)" --home "$HOME" --path-only)" \
  --find "<2-4 key words from the task description>" \
  --json
```

- [ ] **Step 4: Repoint the `offload-scripts.md` reference**

In the Phase 1b "On non-zero exit" paragraph, change the citation `~/.claude/skills/_conventions/offload-scripts.md §Exit codes` to `${CLAUDE_PLUGIN_ROOT}/skills/triage/references/offload-scripts.md §Exit codes`.

- [ ] **Step 5: Add the MCP row to the Phase 4 second pass**

In the "Second pass — Tool-shaped supporting skills" table, add a row so MCP servers map to supporting-tool shapes. Replace the table with:

```markdown
| Tool shape | Match on descriptions mentioning… |
|---|---|
| **Code understanding** | code structure search, AST traversal, symbol lookup, "instead of reading full files", structural code exploration, tree-sitter |
| **Library docs** | library/framework/SDK documentation, API syntax lookup, version migration, library-specific debugging, "use when user asks about <lib>" |
| **Memory recall** | persistent cross-session memory, prior-session lookup, "did we solve this before", cross-session search |
| **MCP server** | any discovered `kind: "mcp-server"` record — match the server **name** (and `description` when present) to the shape it serves: docs servers (e.g. context7) → Library docs; memory servers (e.g. claude-mem) → Memory recall; code-graph/review servers (e.g. code-review-graph) → Code understanding / Review |
```

Then, immediately after the table, add this paragraph:

```markdown
**MCP servers are discovered, not assumed.** `discover-skills.mjs` emits `kind: "mcp-server"` records from the project `.mcp.json`, the user's `~/.claude.json` (this project's entry), and any installed plugin's `.mcp.json`. A server shipped by a plugin — e.g. a `code-review-graph` plugin — is therefore surfaced automatically with no plugin-specific knowledge baked into this skill. **Limitation:** discovery is server-level. The candidate record carries the server's name and (when the config provides one) its description — not its individual tool schemas, which are only available at runtime. Surface the server in the **Supporting Skills** block by name; do not claim specific tools it may expose.
```

- [ ] **Step 6: Update the candidate-list shape note in Phase 1b**

Where Phase 1b documents the script's output (`{ scope, kind, name, description, path }` with `kind ∈ skill | agent`), update `kind` to `skill | agent | mcp-server` so the skill body knows to expect MCP records.

- [ ] **Step 7: Sanity-check the rendered skill body**

Run: `grep -n "~/.claude/skills/triage" ~/Projects/GitHub/claude-triage/skills/triage/SKILL.md`
Expected: **no matches** (every path now uses `${CLAUDE_PLUGIN_ROOT}` or the references dir).

Run: `grep -n "python3\|\.sh\b" ~/Projects/GitHub/claude-triage/skills/triage/SKILL.md`
Expected: no `python3`; no lingering `.sh` script invocations.

- [ ] **Step 8: Commit**

```bash
git add skills/triage/SKILL.md
git commit -m "feat: adapt triage SKILL.md for plugin packaging (CLAUDE_PLUGIN_ROOT, node scripts, MCP discovery)"
```

---

### Task 6: End-to-end local install verification

**Files:** none created — this is a verification task.

- [ ] **Step 1: Add the local marketplace**

In a Claude Code session:

```
/plugin marketplace add ~/Projects/GitHub/claude-triage
/plugin install triage@mpiccinnonode
```

Expected: install succeeds; `/triage` appears in the skill list.

- [ ] **Step 2: Run triage in a repo that has an MCP server configured**

Pick a project where `~/.claude.json`'s `projects[<root>].mcpServers` is non-empty (e.g. the `confcooperative-mobile-app` project with `angular`/`serena`/`sonarqube`), then:

```
/triage refactor the auth service to use signals
```

Expected: a recommendation prints with an **Abstract Flow**, per-phase invocations, and a **Supporting Skills** block that lists the discovered MCP server(s) by name.

- [ ] **Step 3: Confirm discovery directly**

Run: `node ~/Projects/GitHub/claude-triage/skills/triage/scripts/discover-skills.mjs "<that-project-root>" "$HOME" | node -e 'const a=JSON.parse(require("fs").readFileSync(0));console.log(a.filter(r=>r.kind==="mcp-server").map(r=>r.scope+":"+r.name))'`
Expected: prints the project's MCP servers (e.g. `[ 'user-global:angular', 'user-global:serena', ... ]`) plus any plugin-shipped servers.

- [ ] **Step 4: Confirm a clean (zero-config) project degrades gracefully**

Run `/triage do something` in an empty temp dir with no `.claude/`, no `specs/`, no MCP config.
Expected: an abstract flow with generic-prompt fallbacks; no script errors; Phase 6 silently skips persistence.

- [ ] **Step 5: Record the verification outcome**

No commit. If any step fails, return to the relevant task; do not proceed to release until all four pass.

---

### Task 7: Release v1.0.0

**Files:** none modified beyond tags.

- [ ] **Step 1: Final full test run**

Run: `cd ~/Projects/GitHub/claude-triage && npm test`
Expected: PASS — all suites green.

- [ ] **Step 2: Create the GitHub repo and push**

```bash
cd ~/Projects/GitHub/claude-triage
gh repo create mpiccinnonode/claude-triage --public --source=. --remote=origin --push
```

- [ ] **Step 3: Tag and release**

```bash
git tag v1.0.0
git push origin v1.0.0
gh release create v1.0.0 --title "triage v1.0.0" --notes "Initial release: cross-platform (node-only) /triage plugin with MCP-server discovery."
```

- [ ] **Step 4: Verify install from the published marketplace**

```
/plugin marketplace add mpiccinnonode/claude-triage
/plugin install triage@mpiccinnonode
```
Expected: installs from GitHub; `/triage` works as in Task 6.

---

## Self-Review

**Spec coverage:**
- Single-skill plugin, config-doctor layout → Task 0. ✓
- Cross-platform, node-only (eliminate sh/jq/awk/sed/tr/find/yq/python3) → Tasks 1–4. ✓
- `${CLAUDE_PLUGIN_ROOT}` path rewrites → Task 5 Steps 2–4. ✓
- Vendored `offload-scripts.md` + copied `triage-schema.md` → Task 0 Step 7; reference repoint Task 5 Step 4. ✓
- MCP discovery (3 sources, server-level limitation, second-pass row) → Task 4 + Task 5 Step 5. ✓
- `code-review-graph` discovered automatically (plugin .mcp.json bare-map source) → Task 4 Step 4 test + Step 4 source 3. ✓
- Behavior preservation (classification/flow/persistence unchanged) → Task 5 only touches paths + the additive MCP row. ✓
- Testing: script parity, MCP fixtures, zero-config, e2e → Tasks 1–4 + Task 6. ✓
- Distribution / node baseline (engines ≥18) → Task 0 Step 3 + Task 7. ✓

**Placeholder scan:** No TBD/TODO; every code step contains full code; every run step states the expected result.

**Type/contract consistency:** `--path-only` defined in Task 1 is consumed in Task 5 Step 3. `kind: "mcp-server"` record shape defined in Task 4 (`{ scope, kind, name, description, path }`) matches the second-pass consumer and the Phase 1b shape note (Task 5 Step 6). `serverMapOf` handles both the wrapped and bare `.mcp.json` forms grounded in Task-0 investigation.

**Open items carried from the spec:** Node baseline pinned to ≥18 (`engines`). Marketplace shape = standalone (Task 0 Step 5). Both resolved; nothing left ambiguous.
</content>
