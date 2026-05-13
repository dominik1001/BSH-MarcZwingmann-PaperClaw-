# 🌴 PaperClaw — Agentic Engineering Vibe Check

## 🪩 TL;DR
- **Score:** 0 / 100 — *"Cancel your weekend plans. We have work to do."*
- **Biggest win:** `DESIGN.md` — a sharp, decision-first M1 design doc with named trade-offs (D1–D8). That's the only artifact here, but it's a good one.
- **Biggest miss:** Nothing exists yet beyond the design doc — no code, no manifest, no `AGENTS.md`, no scripts, no hooks. The agent has a brief but no workshop.
- **Do this now:** Create `AGENTS.md` at the repo root, then bootstrap the Python project per DESIGN.md D1: `uv init paperclaw && uv add --dev ruff mypy pre-commit` and commit a `Justfile` with `dev` / `test` / `check` targets.
- **Earned bonuses:** none

## 🌴 Stack detected
- **Language:** None checked in yet. Intended: **Python 3.12+** (per `DESIGN.md` D1).
- **Package manager:** Intended: `uv` (per D1). Not yet present.
- **Toolchain notes:** Repo currently contains only `DESIGN.md` and the bundled vibe-check skill under `.claude/skills/`. No `pyproject.toml`, no `uv.lock`, no source tree, no tests, no CI, no hooks.

## Vibe Check Report Card

┌─────┬─────────────────────────────────────────────┬──────┬───────────────────────────────────────────────────────────────────────────────────┐
│  #  │ Item                                        │ Vibe │ Evidence                                                                          │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  1  │ AGENTS.md / CLAUDE.md                       │ 💀   │ `ls` at repo root shows only `DESIGN.md` and `.claude/`. Neither file exists.     │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  2  │ Strict types / compiler settings            │ 💀   │ No `pyproject.toml`, no `mypy`/`pyright` config. Nothing to typecheck.            │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  3  │ Strict linter / formatter config            │ 💀   │ No `ruff.toml`, no `.pre-commit-config.yaml`, no formatter wired up.              │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  4  │ Schema validation at boundaries             │ ➖   │ N/A — no API surface yet. DESIGN.md §1 explicitly scopes v1 to local CLI + MCP.   │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  5  │ Business logic separated from I/O           │ 💀   │ No code exists. DESIGN.md §3 sketches a `Document` model but no module exists.    │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  6  │ One-command bring-up                        │ 💀   │ No `README.md`, no `Justfile`/`Makefile`, no `pyproject.toml` scripts.            │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  7  │ Pre-commit feedback loop                    │ 💀   │ No `lefthook.yml`, no `.pre-commit-config.yaml`, no `.husky/`. `.git/hooks/` empty. │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  8  │ Dead-code guardrail                         │ 💀   │ No `vulture`, no `ruff` rules (F401/F841), no CI step.                            │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│  9  │ Logs reachable from the terminal            │ 💀   │ No app, no logging convention documented anywhere.                                │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│ 10  │ Docs stay in sync with code                 │ ➖   │ N/A — `DESIGN.md` is the only artifact; there is no code to drift from yet.       │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│ 11  │ Agent can self-test E2E                     │ 💀   │ No CLI entrypoint, no MCP server, no harness. Agent has no way to run anything.   │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│ 12  │ Agentic review panel                        │ 💀   │ No `REVIEW.md`, no `/review` slash command, no panel script or CI workflow.       │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│ 13  │ Friction proportional to blast radius       │ 💀   │ No `CODEOWNERS`, no pre-push hook, no danger-zone gating. No bypass envs.         │
├─────┼─────────────────────────────────────────────┼──────┼───────────────────────────────────────────────────────────────────────────────────┤
│ 14  │ Tooling tuned for the agent                 │ 💀   │ No hooks/CI exist, so no remediation messages to evaluate. Nothing to tune yet.   │
└─────┴─────────────────────────────────────────────┴──────┴───────────────────────────────────────────────────────────────────────────────────┘

## Category sub-scores

| Category | Items | Sub-score | Badge |
|---|---|---|---|
| 🧱 Foundations | 2, 3, 4, 5 | 0 / 30 (one N/A) | 🔒 locked |
| ⚡ Feedback Loops | 6, 7, 8, 9, 14 | 0 / 50 | 🔒 locked |
| 🤖 Agent Enablement | 1, 10, 11, 12 | 0 / 30 (one N/A) | 🔒 locked |
| 🚨 Blast-Radius Safety | 13 | 0 / 10 | 🔒 locked |

## 🎁 Bonus finds
- None spotted. The repo is currently a single design document; there are no clever agent-facing setups to surprise us with yet. The closest thing is `DESIGN.md` itself, which is well-structured (locked decisions table with alternatives, explicit non-goals, an "M1 reviewer can challenge in 30 minutes" framing) — but that's a design artifact, not an agent-enablement setup, so it doesn't count.

## 🎯 Vibe Score: 0 / 100

Breakdown: 12 scored items × 💀 (0 pts) = 0 / 120 points awarded. Items 4 and 10 are N/A and excluded from the denominator.

## 💊 Top 3 hangover preventions
1. **Bootstrap the project per your own D1.** `uv init paperclaw`, commit `pyproject.toml` + `uv.lock`, add a `src/paperclaw/` package and a `tests/` folder so the agent has somewhere to land. Without a manifest, every item 2–14 is unanswerable.
2. **Write `AGENTS.md` next to `DESIGN.md`.** A 30-line file pointing at DESIGN.md for *what*, plus the project structure, the one-command bring-up (`just check`), and the self-test path (`uv run paperclaw classify ~/inbox` against a fixtures folder). This is the single highest-leverage move before any feature code lands.
3. **Wire `pre-commit` with `ruff format`, `ruff check`, `mypy --strict`, and `gitleaks` before the first feature commit.** Cheap now, expensive later — and matches the spirit of DESIGN.md §2's "fixing them is cheap *now* and expensive in M2."

## 🪩 Verdict
*"Cancel your weekend plans. We have work to do."*

The design doc is genuinely good — sharp decisions, named alternatives, honest non-goals. But a vibe check scores the **runway**, not the **flight plan**, and the runway is a single markdown file. Land the project skeleton (manifest, `AGENTS.md`, `Justfile`, pre-commit) before M2, and most of these 💀s flip to 👍 in a single afternoon.
