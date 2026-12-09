---
description: End-of-work routine for this repo — runs the repo gates (mirror, tests, validators, diff, commit, PR, todos), files issues in this fork, then hands off to the global `complete` skill for session review, Notion and memory. Gates, PR and fork issues are written without asking; upstream issues, Notion and memory are proposed and wait.
---

```bash
cd "$(git rev-parse --show-toplevel)"
cp skills/i-have-adhd/SKILL.md .cursor/skills/i-have-adhd/SKILL.md && cmp skills/i-have-adhd/SKILL.md .cursor/skills/i-have-adhd/SKILL.md
```

Fixed order: **A. repo gates (below) → B. the global `complete` skill**. Never start B while a gate in A is red. Run all five Phase 1 gates (the mirror `cmp` above plus items 1-4) every time, whatever the change touched: together they take about one second, same rule as `/init`. The only acceptable skip is a gate that cannot run (e.g. `bun` missing): name it and say why; never skip silently. When a gate fails and rtk's filtered output hides the cause, rerun it as `rtk proxy <cmd>`.

Mode asymmetry, state it before acting: **Phase 1-3 write without asking** (mirror, commit, push, PR). **Phase 4 files issues in this fork without asking** (standing consent, same rule as the global `complete` skill's Krok 4). **Upstream issues, Notion and memory only propose and wait.**

## A. Repo gates

### Phase 1 — tests and validators (~1s total, all four every time)

1. `python3 -m unittest discover -s tests` — guards `skills/i-have-adhd/SKILL.md`, `hooks/**`, `scripts/**`, `tests/**`, `extensions/**`, `.opencode/**`, any manifest. (0.5s; add `-v` when a failure needs case names.)
2. `python3 scripts/run_evals.py validate` — guards `evals/**` and `scripts/run_evals.py`. It reads only `evals/cases.jsonl`, **not** `SKILL.md`; do not claim it as a `SKILL.md` guard; that guard is item 1 (`tests/test_fork_deltas.py`). (0.04s)
3. `claude plugin validate .` — guards `.claude-plugin/**` only. It does **not** read `hooks/` or `skills/`; do not claim it as their guard. (0.35s)
4. `bun scripts/check_context_compat.ts` — guards `extensions/**` only. If `bun` is absent, report "not run: bun missing"; never infer a result from reading the file. (0.02s)

Report each exact command and its real output. "Should pass" is not a result.

### Phase 2 — diff hygiene and doc consequences

1. `git diff --check`, then read the full diff plus `git status --short`.
2. Reject from the diff: unrelated files, absolute personal paths, anything copied out of `~/.claude`, secrets, drive-by reformatting.
3. Rule count changed in `SKILL.md`? `README.md` and every translation in `.github/readme/` state the count of 10 rules: either the addition stays unnumbered, or all of those files change in this commit.
4. Behavior changed? Bump the version in all six versioned manifests in the same commit: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `package.json`, `gemini-extension.json`, `qwen-extension.json`, `kimi.plugin.json`. Docs-only: no bump, and say so.

### Phase 3 — commit, PR, todo state

1. Branch `feature/<desc>` or `hotfix/<issue>`; commit; push. Never commit straight to `main`.
2. `gh pr create --base main` — no `--fill`, it replaces the template body. Fill `.github/pull_request_template.md`: one authorship category with agent/model disclosed, one `Target:` label, one `Author:` label, and a Verification section listing only commands actually run.
3. Reconcile the harness todo list: every item completed, or converted into a Phase 4 issue. Nothing left `in_progress`.
4. State the live-status line every time: the fork changes nothing on this machine until the marketplace source points at it (repo merged to `main`, or the local directory) **and** the plugin is reinstalled. This routine does not make anything live.

### Phase 4 — issues and measurement (file in the fork; upstream only with consent)

1. Routing: fork deltas → file in `mateuszchrobok/i-have-adhd` without asking; upstream defects → `ayghri/i-have-adhd`, only with explicit consent given in this session (until then, draft only). Search before filing: `gh issue list --search "<keywords>" --state all`; on a match, comment there instead. Issue **content** and the duplicate rule belong to the global `complete` skill's Krok 4 — write against it, do not restate it here.
2. Measurement: for any claim someone will re-measure (injected-ruleset size, eval pass rate, hook latency), either name the CI workflow that re-checks it on every push (`plugin-load-check.yml`, `pi-load-check.yml`, `cursor-skill-sync.yml`) or schedule the recurring check and state its interval, its pass condition, and the command that removes it. "We'll see" is not a plan.

## B. Handoff to the global `complete` skill

Invoke the skill named `complete` (`~/.claude/skills/complete/SKILL.md`) via the Skill tool — not this command again. Its six steps stand unchanged; nothing here overrides them, including its rule that Notion writes are proposed and wait.

Tell it two things so it does not re-derive work:

1. Krok 4 issues are already filed (or commented on) in Phase 4 — list those links rather than deriving a second set.
2. Krok 5 (A2A contracts) does not apply to this repo; expect it to say it skipped them.

Feed it exactly three inputs: the gate results (command → real output), the PR URL, and the Phase 4 issue links (plus any upstream draft awaiting consent). Its closing summary runs five sections, exactly at rule 9's cap. Summary language: Polish, informal, no honorifics.

## Not part of this routine

1. Merging the PR — a human reviews and merges.
2. Repointing the marketplace or reinstalling the plugin.
3. Editing anything outside this repo, including global harness configuration.
4. Opening upstream issues or PRs without explicit consent in this session.
