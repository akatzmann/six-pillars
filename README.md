<div align="center">

<a href="https://akatzmann.github.io/six-pillars/">
  <img src="https://akatzmann.github.io/six-pillars/social-preview.png" alt="Six Pillars: Anti-Entropy Template for AI Coding Agents" width="680">
</a>

# Six Pillars

**Stop vibe-coding Jenga towers. An anti-entropy GitHub template for AI coding agents.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/akatzmann/six-pillars?label=Release&color=0f172a)](https://github.com/akatzmann/six-pillars/releases)
[![Standard](https://img.shields.io/badge/Standard-AGENTS.md%20%2B%2014%20Skills-2563eb.svg)](AGENTS.md)
[![Interactive Deck](https://img.shields.io/badge/Walkthrough-6--Act%20Visual%20Deck-0d9488.svg)](https://akatzmann.github.io/six-pillars/)

**Native compatibility:** Antigravity · Claude Code (`v2.1.277+`) · Cursor · Codex · GitHub Copilot · Zed · Aider

**[Quick Start](#quick-start)** · **[Launch 6-Act Interactive Deck](https://akatzmann.github.io/six-pillars/)** · **[Proof Points](#proof-points--reproducibility)** · **[Under the Hood](#under-the-hood-two-plane-architecture)**

</div>

---

Most AI coding setups get harder to work with every week. **Six Pillars** is a drop-in repo template that keeps your codebase clean and your agent sharp: specs and a self-maintaining wiki live on `main`, while code changes run test-first in isolated git worktrees.

*In daily use across long-lived personal repositories and professional multi-team engineering environments.*

---

## Quick Start

**New project:** Click **"Use this template"** on GitHub, clone, and run `/opsx-explore <your first feature>`.

**Existing project:** Paste one line into your coding agent:

```text
Integrate https://github.com/akatzmann/six-pillars into this project.
```

*No manual `bd init` or `openspec init` needed:* on Turn 1, **Rule 6 of [`AGENTS.md`](AGENTS.md)** runs the idempotent bootstrap automatically without overwriting existing files, and `openwiki/` seeds lazily as you touch modules.

**Want to inspect a minimal example first?** Browse [`akatzmann/ai-sentinel`](https://github.com/akatzmann/ai-sentinel) (a small, self-contained reference repo so you can inspect real archived specs, `openwiki/` ADRs & caveats, and `[AI]` commits in two minutes), its **[Interactive Architecture Map](https://akatzmann.github.io/ai-sentinel/)**, or its live **[OpenWiki Force-Graph & Reader](https://akatzmann.github.io/ai-sentinel/wiki/)**.

<details>
<summary><strong>Manual setup &amp; CLI prerequisites (<code>openspec</code> + <code>bd</code>)</strong></summary>

1. **Install the two CLIs** (`git` and `python3` are standard; `openwiki` CLI and `gh` are optional because bundled stdlib [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py) works out of the box):
   ```bash
   # macOS / Linux (Homebrew)
   brew install openspec beads

   # Or via npm (Node.js 22+)
   npm install -g @fission-ai/openspec@latest @beads/bd
   ```
   - **Standalone installers (no Homebrew / no Node):**
     - OpenSpec: `curl -fsSL https://openspec.dev/cli/install.sh | sh` (PowerShell: `irm https://openspec.dev/cli/install.ps1 | iex`)
     - Beads (`bd`): `curl -fsSL https://raw.githubusercontent.com/gastownhall/beads/main/scripts/install.sh | bash`

2. **Safe brownfield copy (non-clobbering, zero upfront migration):**
   ```bash
   git clone --depth 1 https://github.com/akatzmann/six-pillars.git .six-pillars-tmp
   cp -Rn .six-pillars-tmp/.agents .six-pillars-tmp/openwiki .
   [ -f AGENTS.md ] && cp .six-pillars-tmp/AGENTS.md AGENTS.six-pillars.md && echo "AGENTS.md exists - merge AGENTS.six-pillars.md manually" || cp .six-pillars-tmp/AGENTS.md .
   rm -rf .six-pillars-tmp
   ```
   Then start directly on your next feature or bugfix with `/opsx-explore <task>` - never document a legacy codebase upfront.

</details>

<details>
<summary><strong>Staying up to date (pull-only, zero auto-checks)</strong></summary>

- **Release notifications:** Click **Watch -> Custom -> Releases** on GitHub.
- **Upgrade an existing repo on demand:** Paste one line into your coding agent:
  ```text
  Check https://github.com/akatzmann/six-pillars for newer releases and show a diff before applying updates.
  ```

</details>

---

## Workflow

Your day-to-day workflow stays identical to standard OpenSpec SDD (`explore -> propose -> apply -> verify -> archive`) while Six Pillars runs the guardrails underneath:

<p align="center">
  <img src="https://akatzmann.github.io/six-pillars/workflow.svg" alt="Same 5-Command SDD Workflow: /opsx-explore, /opsx-propose, /opsx-apply, /opsx-verify, /opsx-archive with Six Pillars automated underneath" width="900">
</p>

<details>
<summary><strong>What one real cycle looks like (concrete artifact trace)</strong></summary>

1. **Explore & Propose (`openspec/changes/fix-refresh-expiry/`):**
   - Agent queries `openwiki/` via `wiki_scout.py`, applies the Ponytail ladder (reuses the existing JWT validator instead of adding a new auth library), writes delta specs + `design.md`, and creates a Beads graph (`epic` -> `feature` -> atomic leaf `task` `bd-a4c.1`).
2. **Dispatch into Isolated Worktree (`.worktrees/bd-a4c-refresh-expiry/`):**
   - `/opsx-apply` queries `bd ready --parent <epic-id> --exclude-type=epic,feature` and hands the ready topic to Superpowers.
   - Inside the worktree: failing boundary test first (Red) -> minimal implementation (Green) -> two-stage review -> PII-gated commit:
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

- **Fast path:** Typos, docs, and isolated single-file fixes without schema, boundary, or invariant changes skip OpenSpec/Beads ceremony (lightweight worktree + focused check + `wiki_scout.py check` + `git-commit`).
- **Deterministic checks:** `wiki_scout.py check` enforces link, frontmatter, and staleness hygiene in CI; pair `git-commit` with `gitleaks` / `pre-commit` for deterministic secret scanning.

---

## Trade-Offs & When NOT to Use This

| ✓ Use Six Pillars when... | × Skip Six Pillars when... |
| :--- | :--- |
| Your repo will survive **5+ agent sessions**, multiple features, or multiple engineers/agents. | You are building a throwaway script or one-shot prototype where losing implicit invariants across future sessions carries little cost. |
| Architectural invariants, edge cases, and subtle caveats must stay intact across months of iteration. | Speed of the first throwaway draft matters more than long-term maintainability. |

- **Token & time cost:** Slightly higher upfront while specs and `openwiki/` are empty. As the repo grows, it usually drops below ad-hoc coding because agents find context directly and need fewer, shorter correction loops.

---

## Proof Points & Reproducibility

**The short version:** Across `1,771` commits and `185` archived changes, the project wikis stayed **100% link-clean and up to date** (`0` broken links, `0` stale pages). When an agent searches for context, one `~0.1-0.2 s` `wiki_scout.py` call surfaces the right decision record or caveat **2.7x more often as the top result** than `rg` (`90%` in the top 5), with zero vector DB or embeddings. Instead of chopped RAG fragments, the agent gets complete curated pages, line hints for long files, related pages to follow next, and an automatic check against `git` history to flag if linked source files have changed.

*All figures below are measured with bundled stdlib [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py) and [`bench_retrieval.py`](https://github.com/akatzmann/ai-sentinel/blob/main/.agents/skills/openwiki/scripts/bench_retrieval.py) (zero external dependencies; benchmark script lives in `akatzmann/ai-sentinel` to keep this template lean).*

### 1. Real-World Scale Across 10 Active Repositories
- **Flagship multi-user agent daemon** (internal): `810` commits, `94` archived OpenSpec changes, `45` content wiki pages (`27` ADRs, `12` caveats) -> **`0` errors, `0` broken links, `0` stale pages**.
- **Companion containerized stack** (internal): `269` commits, `33` archived changes, `100%` OKF v0.2 provenance -> **`0` / `0` / `0`**.
- **Full 10-repo cohort** (internal + public [`ai-sentinel`](https://github.com/akatzmann/ai-sentinel)): `1,771` commits, `185` archived spec changes, `119` project wiki pages -> **`0` errors, `0` broken links, `0` stale pages**.

### 2. Pinpointing Specific ADRs & Caveats (`n = 68` Archived Changes Across 10 Repos)
Ground truth = specific `openwiki/adr/` and `openwiki/caveats/` pages git-committed alongside each archived `proposal.md` (excluding multi-change bulk-archive commits and hub/overview pages; best per column in **bold**):

| Method | Top-1 (`R@1`) | Top-3 (`R@3`) | Top-5 (`R@5`) | Git Staleness | Line Hints & Links |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `wiki_scout.py search` (stdlib FTS5/BM25) | **40%** | **79%** | **90%** | **✓** | **✓** |
| `rg -i -c` (OR, hit-count sorted) | 15% | 65% | 76% | × | × |
| `rg -i -l` (OR, default file list) | 7% | 26% | 43% | × | × |
| `rg -F` (literal phrase) | 0% | 0% | 0% | × | × |

Raw `rg` hit counts favor long overview/hub files over short decision records and caveats. `wiki_scout.py` achieves **2.7x higher Top-1 precision** on ADRs and caveats with zero vector DB or embeddings (`~84 ms` median across the cohort, `~212 ms` on `100+`-file wikis, while checking each page's freshness against `git` history).

<details>
<summary><strong>Full benchmark breakdown (All Pages, Pinpointing ADRs &amp; Caveats, Larger Wikis &gt;= 25p, MRR &amp; latency)</strong></summary>

#### All Matching Project Pages (`n = 94`)

| Method | R@1 | R@3 | R@5 | MRR | Median (P10-P90) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `wiki_scout.py search` (FTS5/BM25) | **0.81** | 0.89 | **0.97** | **0.87** | 83.7 ms (`63.4-233.0 ms`) |
| `rg -i -c` (OR, hit-count sorted) | 0.71 | **0.90** | 0.95 | 0.82 | 7.4 ms (`6.6-8.6 ms`) |
| `rg -i -l` (OR, default file list) | 0.23 | 0.40 | 0.54 | 0.37 | 7.7 ms (`6.9-9.0 ms`) |
| `rg -F` (literal phrase) | 0.00 | 0.00 | 0.00 | 0.00 | **7.3 ms** (`6.3-8.2 ms`) |

#### Pinpointing Specific ADRs & Caveats, excl. hub pages (`n = 68`)

| Method | R@1 | R@3 | R@5 | MRR | Median (P10-P90) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `wiki_scout.py search` (FTS5/BM25) | **0.40** | **0.79** | **0.90** | **0.61** | 211.6 ms (`72.4-233.6 ms`) |
| `rg -i -c` (OR, hit-count sorted) | 0.15 | 0.65 | 0.76 | 0.43 | **7.5 ms** (`6.9-8.7 ms`) |
| `rg -i -l` (OR, default file list) | 0.07 | 0.26 | 0.43 | 0.23 | 7.9 ms (`7.0-9.1 ms`) |
| `rg -F` (literal phrase) | 0.00 | 0.00 | 0.00 | 0.00 | **7.5 ms** (`6.2-8.2 ms`) |

#### Larger Wikis `>= 25` Project Pages (`n = 49`)

| Method | R@1 | R@3 | R@5 | MRR | Median (P10-P90) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `wiki_scout.py search` (FTS5/BM25) | **0.78** | **0.88** | **0.94** | **0.84** | 221.7 ms (`73.6-240.5 ms`) |
| `rg -i -c` (OR, hit-count sorted) | 0.69 | 0.82 | 0.90 | 0.78 | 7.6 ms (`7.0-8.7 ms`) |
| `rg -i -l` (OR, default file list) | 0.02 | 0.08 | 0.16 | 0.12 | 8.1 ms (`7.1-9.2 ms`) |
| `rg -F` (literal phrase) | 0.00 | 0.00 | 0.00 | 0.00 | **7.5 ms** (`6.6-8.3 ms`) |

*`P5-P95` cold CLI latency for `wiki_scout.py search`: `61.1-240.8 ms` across all 94 queries (`73.2-243.8 ms` on `100+`-file multi-vault wikis including live `git` staleness checks). Measured with [`bench_retrieval.py`](https://github.com/akatzmann/ai-sentinel/blob/main/.agents/skills/openwiki/scripts/bench_retrieval.py).*

</details>

### 3. Public 2-Minute Reference (`akatzmann/ai-sentinel`)
- Small, publicly inspectable walkthrough (`50+` commits, `6` archived changes, `5` checked wiki pages with `100%` OKF v0.2 provenance, `0` errors / `0` warnings / `0` stale pages, `68` tests, live [GitHub Pages wiki graph](https://akatzmann.github.io/ai-sentinel/wiki/)).
- Reproduce the structural audit or retrieval benchmark inside `akatzmann/ai-sentinel` in one command:
  ```bash
  python3 .agents/skills/openwiki/scripts/wiki_scout.py check --json
  python3 .agents/skills/openwiki/scripts/bench_retrieval.py
  ```

---

## Under the Hood: Two-Plane Architecture

<p align="center">
  <img src="https://akatzmann.github.io/six-pillars/architecture.svg" alt="Six Pillars Architecture: Control Plane on main, isolated TDD Execution Sandbox in git worktrees, and Ponytail 7-Step Anti-Bloat Gate" width="900">
</p>

---

## What's Included

```text
.
├── AGENTS.md                 # Engineering constitution & Ponytail ladder
├── LICENSE                   # Apache-2.0 license
├── NOTICE                    # Third-party MIT attribution & notices
├── openspec/                 # Spec-driven scaffold (config.yaml, specs/)
├── openwiki/                 # OKF v0.2 wiki charter (INSTRUCTIONS.md)
└── .agents/
    ├── rules/AGENTS.md       # Symlink -> ../../AGENTS.md
    └── skills/               # 14 Agent Skills + stdlib wiki_scout.py (overview, search, neighbors, check)
```

<details>
<summary><strong>Inspect all 14 bundled Agent Skills</strong></summary>

| Category | Skills |
| :--- | :--- |
| **OpenSpec Lifecycle (6)** | [`opsx-explore`](.agents/skills/opsx-explore/SKILL.md), [`opsx-propose`](.agents/skills/opsx-propose/SKILL.md), [`opsx-apply`](.agents/skills/opsx-apply/SKILL.md), [`opsx-verify`](.agents/skills/opsx-verify/SKILL.md), [`opsx-archive`](.agents/skills/opsx-archive/SKILL.md), [`opsx-bulk-archive`](.agents/skills/opsx-bulk-archive/SKILL.md) |
| **Superpowers Sandbox (5)** | [`superpowers-using-git-worktrees`](.agents/skills/superpowers-using-git-worktrees/SKILL.md), [`superpowers-writing-plans`](.agents/skills/superpowers-writing-plans/SKILL.md), [`superpowers-test-driven-development`](.agents/skills/superpowers-test-driven-development/SKILL.md), [`superpowers-subagent-driven-development`](.agents/skills/superpowers-subagent-driven-development/SKILL.md), [`superpowers-finishing-a-development-branch`](.agents/skills/superpowers-finishing-a-development-branch/SKILL.md) |
| **Knowledge & Git Hygiene (3)** | [`openwiki`](.agents/skills/openwiki/SKILL.md) (+ [`wiki_scout.py`](.agents/skills/openwiki/scripts/wiki_scout.py)), [`git-commit`](.agents/skills/git-commit/SKILL.md), [`git-release`](.agents/skills/git-release/SKILL.md) |

</details>

- **Older Claude Code (`< v2.1.277`) or repos with an existing `CLAUDE.md`:** Add `@AGENTS.md` to `CLAUDE.md` at the repo root (Claude Code uses `AGENTS.md` only as a fallback when no `CLAUDE.md` exists).
- **Windows clones:** `.agents/rules/AGENTS.md` is a relative symlink to `../../AGENTS.md`. Clone with `git clone -c core.symlinks=true <url>` (or delete `.agents/rules/AGENTS.md` if your agent already loads root `AGENTS.md`).
- **Privacy / air-gapped environments:** This template makes zero network calls itself; to also opt out of upstream CLI telemetry (`openspec` / `openwiki`), set `export DO_NOT_TRACK=1`.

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
- **Beads (`bd`)** external CLI by Steve Yegge ([gastownhall/beads](https://github.com/gastownhall/beads), MIT)
