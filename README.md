[![Six Pillars: Anti-Entropy Template for AI Coding Agents](https://akatzmann.github.io/six-pillars/social-preview.png)](https://akatzmann.github.io/six-pillars/)

# Six Pillars

**Stop vibe-coding Jenga towers. An anti-entropy GitHub template for AI coding agents.**

> **Interactive Walkthrough:** [Launch the 6-Act Visual Deck](https://akatzmann.github.io/six-pillars/) | **Launch Article:** [Read the Architecture Deep Dive](https://www.linkedin.com/pulse/stop-vibe-coding-jenga-towers-how-make-coding-agents-get-katzmann-m2btf/) | **Field Discussion:** [Practitioner Thread](https://www.linkedin.com/feed/update/urn:li:ugcPost:7536212647504060418/)

Modern coding agents are fast at writing code and equally fast at accumulating architectural drift, forgotten constraints, and context rot across sessions. **Six Pillars** separates your repository into a durable **Control Plane** (specs, task dependency graphs, and institutional memory) and an isolated **Execution Sandbox** (git worktrees + TDD), gated by a 7-step anti-bloat decision ladder.

### Battle-Tested in Production

- **24 repositories / 207 archived OpenSpec changes** shipped end-to-end with this exact scaffold.
- **Built for multi-month repos, not one-shot demos:** sustained `75+` archived changes at a `~1.5x` test-to-code ratio on long-lived systems while keeping diffs reviewable (`<= 300` LOC per subtask) and architecture coherent across sessions.
- **Zero extra IC ceremony:** if you already use OpenSpec, you keep the exact same five commands (`/opsx-explore` through `/opsx-archive`) while worktree isolation, TDD, Beads tracking, and OpenWiki sync run underneath.

---

## Architecture at a Glance

```mermaid
flowchart LR
  subgraph CP["Control Plane (Main Branch)"]
    direction TB
    OS["A) OpenSpec<br/>Macro Specs &amp; Proposals<br/>openspec/"]
    BD["B) Beads (bd)<br/>Epic &gt; Topic &gt; Subtask Graph<br/>.beads/"]
    OW["F) OpenWiki<br/>Project Encyclopedia &amp; ADRs<br/>openwiki/ + wiki_scout.py"]
    OS --> BD
    OW -. "Read First / Sync Last" .-> OS
  end

  subgraph SB["Execution Sandbox (.worktrees/)"]
    direction TB
    SP["C) Superpowers<br/>Worktree &gt; Micro-Plan &gt; TDD &gt; Review"]
    GC["E) Git-Commit<br/>Clustered Diffs + PII/Secret Gate"]
    SP --> GC
  end

  PT["D) Ponytail 7-Step Decision Ladder (Cross-Cutting Gate)"]

  BD -- "Dispatch Ready Topic" --> SP
  GC -- "Merge Back &amp; Close Bead" --> BD
  PT -. "Governs Design &amp; Code" .-> CP
  PT -. "Governs Design &amp; Code" .-> SB
```

| Pillar | Role | Plane | Directory / Tool |
| :--- | :--- | :--- | :--- |
| **A) OpenSpec** | Macro lifecycle (`explore -> propose -> apply -> verify -> archive`) & delta specs | Control Plane | `openspec/` (`openspec` CLI) |
| **B) Beads** | Git-backed dependency graph (`epic -> feature -> task`) replacing fragile markdown checkboxes | Control Plane | `.beads/` (`bd` CLI) |
| **C) Superpowers** | Isolated git-worktree execution: micro-plan, strict Red-Green-Refactor TDD, two-stage review, clean merge | Execution Sandbox | `.worktrees/` + `.agents/skills/superpowers-*` |
| **D) Ponytail** | 7-step minimalism ladder (*YAGNI -> Reuse -> Stdlib -> Native -> Installed -> One-liner -> Minimal code*) | Cross-Cutting | [`AGENTS.md`](AGENTS.md) |
| **E) Git-Commit** | Diff clustering, conventional `[AI]` commit messages, `Verified:` trailers, and PII/secret/absolute-path gate | Cross-Cutting | [`.agents/skills/git-commit/SKILL.md`](.agents/skills/git-commit/SKILL.md) |
| **F) OpenWiki** | General project encyclopedia (domain knowledge, architecture, ADRs, caveats, runbooks) with OKF v0.2 provenance | Control Plane | `openwiki/` (`openwiki` CLI + [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py)) |

<details>
<summary><strong>What one real cycle looks like (concrete artifact trace)</strong></summary>

1. **Explore & Propose (`openspec/changes/fix-refresh-expiry/`):**
   - Agent reads `openwiki/` via `wiki_scout.py`, applies the Ponytail ladder (reuses existing JWT validator instead of adding a new auth library), writes delta specs + `design.md`, and creates a Beads graph (`epic` -> `feature` -> atomic leaf `task` `bd-a4c.1`).
2. **Dispatch into Isolated Worktree (`.worktrees/bd-a4c-refresh-expiry/`):**
   - `/opsx-apply` queries `bd ready --parent <epic-id> --exclude-type=epic,feature` and hands the ready topic to Superpowers.
   - Inside the worktree: failing boundary test first (Red) -> minimal implementation (Green) -> spec & code-quality review -> PII-audited commit:
   ```text
   [AI] fix(auth): reject expired refresh tokens before rotation [bd-a4c.1]

   * auth:
     - src/auth/tokens.py: reject refresh tokens past exp with 401
   * tests:
     - tests/test_tokens.py: cover expiry boundary and 30s clock-skew leeway

   Verified: unit
   ```
3. **Verify & Archive (`/opsx-verify` -> `/opsx-archive`):**
   - Merges the worktree back to `main`, deletes the worktree, syncs the delta spec into `openspec/specs/`, closes the Beads epic, and records a dated caveat in `openwiki/caveats/auth-clock-skew.md` explaining *why* the 30s leeway exists so future agent sessions never break it during a refactor.

</details>

---

## Trade-Offs & When NOT to Use This

| Use Six Pillars when... | Skip Six Pillars when... |
| :--- | :--- |
| Your repo will survive **5+ agent sessions**, multiple features, or multiple engineers/agents. | You are building a throwaway script, one-shot prototype, or `< 500` LOC utility that fits in one context window. |
| Architectural invariants, edge cases, and subtle caveats must stay intact across months of iteration. | Speed of the first throwaway draft matters more than long-term maintainability. |

- **Honest cost:** Expect **modest extra token and latency overhead** (roughly 20-30% for exploration, spec checks, worktree TDD, and OpenWiki sync). In exchange, you get small reviewable diffs, high test coverage, and a repository that gets easier for agents to navigate as it grows instead of decaying into a Jenga tower.

---

## Prerequisites

Install the two lightweight CLIs used by the workflow skills (`git` and `python3` are standard):

```bash
# macOS / Linux (Homebrew)
brew install openspec beads

# Or via npm (Node.js 22+)
npm install -g @fission-ai/openspec@latest @beads/bd
```

| Tool | Purpose | Required? | Upstream |
| :--- | :--- | :--- | :--- |
| **Git** | Worktree isolation and version control | Yes | [git-scm.com](https://git-scm.com/) |
| **Python 3** | Zero-dependency stdlib runner for [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py) | Yes | [python.org](https://www.python.org/) |
| **OpenSpec (`openspec`)** | Spec validation and change lifecycle | Yes | [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) |
| **Beads (`bd`)** | Dependency-tracked issue hierarchy | Yes | [steveyegge/beads](https://github.com/steveyegge/beads) |
| **OpenWiki (`openwiki`)** | Interactive graph visualizer *(agents use bundled `wiki_scout.py` directly)* | Optional | [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) |
| **GitHub CLI (`gh`)** | Automated releases via [`git-release`](.agents/skills/git-release/SKILL.md) | Optional | [cli.github.com](https://cli.github.com/) |

---

## Quick Start

> **No manual `bd init` or `openspec init` required:** On Turn 1, **Rule 6 of [`AGENTS.md`](AGENTS.md)** automatically detects a fresh workspace (missing `.beads/` or `openspec/config.yaml`), runs the idempotent bootstrap without overwriting existing files, updates `.gitignore`, and commits only the control-plane scaffold paths.

### Option A: New Project (Greenfield)

1. Click **"Use this template"** on GitHub and clone your new repository.
2. Replace this `README.md` with your project's own README (keep `AGENTS.md`, `.agents/`, `openspec/`, and `openwiki/`).
3. Open your coding agent and send your first prompt:
   ```text
   /opsx-explore I want to build <your first feature>. Review constraints and propose the simplest design.
   ```

### Option B: Existing Project (Brownfield - Zero Upfront Migration)

You do **not** need to migrate or document a legacy codebase upfront. Adopt incrementally on the very next change you ship:

1. Copy only the control-plane files into your existing repository root:
   ```bash
   git clone --depth 1 https://github.com/akatzmann/six-pillars.git .six-pillars-tmp
   cp -R .six-pillars-tmp/AGENTS.md .six-pillars-tmp/.agents .six-pillars-tmp/openwiki .
   rm -rf .six-pillars-tmp
   ```
2. Open your coding agent and start with your next real task:
   ```text
   /opsx-explore We need to change <module or behavior>. Map the existing code boundary first.
   ```
3. Let Rule 6 run the non-destructive bootstrap automatically, and **seed `openwiki/` lazily** (one module boundary, ADR, or caveat at a time as you touch that area of the codebase).

### Core Lifecycle (Same 5 Commands for Both)

- `/opsx-explore` - read-only thinking partner grounded in OpenWiki + the Ponytail ladder
- `/opsx-propose` - delta specs, design doc, and Beads `epic -> feature -> task` graph
- `/opsx-apply` - dispatches ready topics into isolated Superpowers TDD worktrees
- `/opsx-verify` - spec coverage, invariants, caveats, and Ponytail audit
- `/opsx-archive` - syncs specs, closes the Beads epic, updates OpenWiki, archives the change

---

## What's Included

```text
.
├── AGENTS.md                       # Canonical engineering constitution & Ponytail 7-step ladder
├── LICENSE                         # Apache-2.0 license
├── NOTICE                          # Third-party MIT attribution & derivative notices
├── openspec/                       # Spec-driven change scaffold (config.yaml, specs/, changes/)
├── openwiki/                       # OKF v0.2 encyclopedia charter (INSTRUCTIONS.md, index.md)
└── .agents/
    ├── rules/AGENTS.md             # Symlink -> ../../AGENTS.md for toolchains scanning .agents/rules/
    └── skills/                     # 14 portable Agent Skills + zero-dependency wiki_scout.py
```

### Bundled Skills (14)

| Category | Skills |
| :--- | :--- |
| **OpenSpec Lifecycle (6)** | [`opsx-explore`](.agents/skills/opsx-explore/SKILL.md), [`opsx-propose`](.agents/skills/opsx-propose/SKILL.md), [`opsx-apply`](.agents/skills/opsx-apply/SKILL.md), [`opsx-verify`](.agents/skills/opsx-verify/SKILL.md), [`opsx-archive`](.agents/skills/opsx-archive/SKILL.md), [`opsx-bulk-archive`](.agents/skills/opsx-bulk-archive/SKILL.md) |
| **Superpowers Sandbox (5)** | [`superpowers-using-git-worktrees`](.agents/skills/superpowers-using-git-worktrees/SKILL.md), [`superpowers-writing-plans`](.agents/skills/superpowers-writing-plans/SKILL.md), [`superpowers-test-driven-development`](.agents/skills/superpowers-test-driven-development/SKILL.md), [`superpowers-subagent-driven-development`](.agents/skills/superpowers-subagent-driven-development/SKILL.md), [`superpowers-finishing-a-development-branch`](.agents/skills/superpowers-finishing-a-development-branch/SKILL.md) |
| **Knowledge & Git Hygiene (3)** | [`openwiki`](.agents/skills/openwiki/SKILL.md) (+ [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py)), [`git-commit`](.agents/skills/git-commit/SKILL.md), [`git-release`](.agents/skills/git-release/SKILL.md) |

---

## Multi-Agent Compatibility

This template uses the open **`AGENTS.md`** + **`.agents/skills/`** standard so one file tree works across modern coding agents with zero duplicated rule files:

- **Native support:** Antigravity, Claude Code (`v2.1.277+`), GitHub Copilot (CLI & IDE), Codex, Cursor, Zed, and Aider.
- **Older Claude Code (`< v2.1.277`):** Add a 1-line `CLAUDE.md` at the repo root containing `@AGENTS.md`.
- **Windows clones:** `.agents/rules/AGENTS.md` is a relative symlink to `../../AGENTS.md`. Clone with `git clone -c core.symlinks=true <url>` (or delete `.agents/rules/AGENTS.md` if your agent already loads root `AGENTS.md`).

---

## License & Upstream Lineage

Licensed under **[Apache-2.0](LICENSE)** by [@akatzmann](https://github.com/akatzmann). Field reports, brownfield tips, and workflow improvements are welcome via [GitHub Issues](https://github.com/akatzmann/six-pillars/issues). See [`NOTICE`](NOTICE) for full third-party acknowledgments and derivative-work notices:

- **Superpowers** by Jesse Vincent ([obra/superpowers](https://github.com/obra/superpowers), MIT)
- **OpenSpec** ([Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec), MIT)
- **Ponytail** minimalism principles by Dietrich Gebert ([dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail), MIT)
- **OpenWiki** ([langchain-ai/openwiki](https://github.com/langchain-ai/openwiki), MIT)
- **Beads (`bd`)** external CLI by Steve Yegge ([steveyegge/beads](https://github.com/steveyegge/beads))
