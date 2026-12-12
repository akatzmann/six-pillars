<div align="center">

<a href="https://akatzmann.github.io/six-pillars/">
  <img src="https://akatzmann.github.io/six-pillars/social-preview.png" alt="Six Pillars: Anti-Entropy Template for AI Coding Agents" width="680">
</a>

# Six Pillars

**Stop vibe-coding Jenga towers. An anti-entropy GitHub template for AI coding agents.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/Release-v1.0.0-0f172a.svg)](https://github.com/akatzmann/six-pillars/releases)
[![Standard](https://img.shields.io/badge/Standard-AGENTS.md%20%2B%2014%20Skills-2563eb.svg)](AGENTS.md)
[![Interactive Deck](https://img.shields.io/badge/Walkthrough-6--Act%20Visual%20Deck-0d9488.svg)](https://akatzmann.github.io/six-pillars/)

**Native compatibility:** Antigravity · Claude Code (`v2.1.277+`) · Cursor · Codex · GitHub Copilot · Zed · Aider

**[2-Minute Quick Start](#quick-start)** · **[Launch 6-Act Interactive Deck](https://akatzmann.github.io/six-pillars/)** · **[Architecture](#architecture)**

</div>

---

Modern coding agents write code fast and accumulate architectural drift, forgotten constraints, and context rot just as fast. **Six Pillars** separates every repo into a durable **Control Plane** on `main` (specs, task dependency DAG, institutional memory) and an isolated **Execution Sandbox** in git worktrees (micro-plan + TDD + PII-gated commits), anchored by a 7-step anti-bloat ladder.

| **24 repos · 207 archived changes** | **75+ changes · ~1.5x test-to-code** | **0 extra workflow ceremony** |
| :---: | :---: | :---: |
| Shipped end-to-end with this exact scaffold | Long-lived repos with `<= 300` LOC reviewable diffs | Keeps standard OpenSpec `/opsx-*` commands |

---

## Quick Start

### 1. Install the two lightweight CLIs (`openspec` + `bd`)

```bash
# macOS / Linux (Homebrew)
brew install openspec beads

# Or via npm (Node.js 22+)
npm install -g @fission-ai/openspec@latest @beads/bd
```

<details>
<summary>Standalone curl installers (no Homebrew / no Node) &amp; optional tools</summary>

- **OpenSpec standalone binary:** `curl -fsSL https://openspec.dev/cli/install.sh | sh` (Windows PowerShell: `irm https://openspec.dev/cli/install.ps1 | iex`)
- **Beads (`bd`) standalone installer:** `curl -fsSL https://raw.githubusercontent.com/gastownhall/beads/main/scripts/install.sh | bash`
- **Already standard:** `git` and `python3` (powers the bundled zero-dependency [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py)).
- **Optional:** [`openwiki`](https://github.com/langchain-ai/openwiki) CLI (interactive graph visualizer; agents query `openwiki/` via `wiki_scout.py` without it) and [`gh`](https://cli.github.com/) (only needed for [`git-release`](.agents/skills/git-release/SKILL.md)).

</details>

### 2. Start in a new or existing repo (zero manual init)

> **No manual `bd init` or `openspec init` needed:** On Turn 1, **Rule 6 of [`AGENTS.md`](AGENTS.md)** automatically runs the idempotent bootstrap (`git init`, `openspec init`, `bd init`, `.gitignore` rules) without overwriting existing files and commits only the control-plane scaffold.

**Option A - New Project (Greenfield)**
1. Click **"Use this template"** on GitHub and clone your new repo.
2. Replace this `README.md` with your project's README (keep `AGENTS.md`, `.agents/`, `openspec/`, and `openwiki/`).
3. Open your coding agent and send your first prompt:
   ```text
   /opsx-explore I want to build <your first feature>. Review constraints and propose the simplest design.
   ```

**Option B - Existing Project (Brownfield, zero upfront migration)**
- **Fastest (let your coding agent install it):**
  ```text
  Fetch AGENTS.md, .agents/, and openwiki/ from https://github.com/akatzmann/six-pillars into this repo root without overwriting any existing AGENTS.md, then run the Rule 6 bootstrap.
  ```
- **Or via terminal (safe, non-clobbering):**
  ```bash
  git clone --depth 1 https://github.com/akatzmann/six-pillars.git .six-pillars-tmp
  cp -Rn .six-pillars-tmp/.agents .six-pillars-tmp/openwiki .
  [ -f AGENTS.md ] && echo "AGENTS.md exists - merge .six-pillars-tmp/AGENTS.md manually" || cp .six-pillars-tmp/AGENTS.md .
  rm -rf .six-pillars-tmp
  ```
- Open your agent directly on your **next real feature or bugfix** (`/opsx-explore We need to change <module>. Map the existing boundary first.`). Seed `openwiki/` lazily as you touch modules - never try to document a legacy codebase upfront.

### 3. Drive every feature with the same 5 commands

- `/opsx-explore` - read-only thinking partner grounded in OpenWiki + the Ponytail ladder
- `/opsx-propose` - delta specs, design doc, and Beads `epic -> feature -> task` DAG
- `/opsx-apply` - dispatches ready topics into isolated Superpowers TDD worktrees
- `/opsx-verify` - spec coverage, invariants, caveats, and Ponytail audit
- `/opsx-archive` - syncs specs, closes the Beads epic, updates OpenWiki, archives the change

---

## Architecture

<p align="center">
  <img src="https://akatzmann.github.io/six-pillars/architecture.svg" alt="Six Pillars Architecture: Control Plane on main, isolated TDD Execution Sandbox in git worktrees, and Ponytail 7-Step Anti-Bloat Gate" width="900">
</p>

<details>
<summary><strong>What one real cycle looks like (concrete artifact trace)</strong></summary>

1. **Explore & Propose (`openspec/changes/fix-refresh-expiry/`):**
   - Agent queries `openwiki/` via `wiki_scout.py`, applies the Ponytail ladder (reuses the existing JWT validator instead of adding a new auth library), writes delta specs + `design.md`, and creates a Beads graph (`epic` -> `feature` -> atomic leaf `task` `bd-a4c.1`).
2. **Dispatch into Isolated Worktree (`.worktrees/bd-a4c-refresh-expiry/`):**
   - `/opsx-apply` queries `bd ready --parent <epic-id> --exclude-type=epic,feature` and hands the ready topic to Superpowers.
   - Inside the worktree: failing boundary test first (Red) -> minimal implementation (Green) -> two-stage review -> PII-audited commit:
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

<details>
<summary><strong>Inspect all 14 bundled Agent Skills</strong></summary>

| Category | Skills |
| :--- | :--- |
| **OpenSpec Lifecycle (6)** | [`opsx-explore`](.agents/skills/opsx-explore/SKILL.md), [`opsx-propose`](.agents/skills/opsx-propose/SKILL.md), [`opsx-apply`](.agents/skills/opsx-apply/SKILL.md), [`opsx-verify`](.agents/skills/opsx-verify/SKILL.md), [`opsx-archive`](.agents/skills/opsx-archive/SKILL.md), [`opsx-bulk-archive`](.agents/skills/opsx-bulk-archive/SKILL.md) |
| **Superpowers Sandbox (5)** | [`superpowers-using-git-worktrees`](.agents/skills/superpowers-using-git-worktrees/SKILL.md), [`superpowers-writing-plans`](.agents/skills/superpowers-writing-plans/SKILL.md), [`superpowers-test-driven-development`](.agents/skills/superpowers-test-driven-development/SKILL.md), [`superpowers-subagent-driven-development`](.agents/skills/superpowers-subagent-driven-development/SKILL.md), [`superpowers-finishing-a-development-branch`](.agents/skills/superpowers-finishing-a-development-branch/SKILL.md) |
| **Knowledge & Git Hygiene (3)** | [`openwiki`](.agents/skills/openwiki/SKILL.md) (+ [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py)), [`git-commit`](.agents/skills/git-commit/SKILL.md), [`git-release`](.agents/skills/git-release/SKILL.md) |

</details>

- **Older Claude Code (`< v2.1.277`):** Add a 1-line `CLAUDE.md` at the repo root containing `@AGENTS.md`.
- **Windows clones:** `.agents/rules/AGENTS.md` is a relative symlink to `../../AGENTS.md`. Clone with `git clone -c core.symlinks=true <url>` (or delete `.agents/rules/AGENTS.md` if your agent already loads root `AGENTS.md`).

---

## Further Reading, License & Upstream Lineage

- **Interactive Walkthrough:** [6-Act Visual Deck](https://akatzmann.github.io/six-pillars/)
- **Launch Article:** [Stop Vibe-Coding Jenga Towers: How to Make Coding Agents Get Better as a Codebase Grows](https://www.linkedin.com/pulse/stop-vibe-coding-jenga-towers-how-make-coding-agents-get-katzmann-m2btf/)
- **Field Discussion:** [Practitioner Thread on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7536212647504060418/) · [GitHub Issues & Field Reports](https://github.com/akatzmann/six-pillars/issues)

Licensed under **[Apache-2.0](LICENSE)** by [@akatzmann](https://github.com/akatzmann). See [`NOTICE`](NOTICE) for full third-party acknowledgments and derivative-work notices:

- **Superpowers** by Jesse Vincent ([obra/superpowers](https://github.com/obra/superpowers), MIT)
- **OpenSpec** ([Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec), MIT)
- **Ponytail** minimalism principles by Dietrich Gebert ([dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail), MIT)
- **OpenWiki** ([langchain-ai/openwiki](https://github.com/langchain-ai/openwiki), MIT)
- **Beads (`bd`)** external CLI by Steve Yegge ([steveyegge/beads](https://github.com/steveyegge/beads))
