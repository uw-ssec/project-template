---
type: Decision
title: Enforce the AI attribution policy with a commit-msg hook
description: "A local commit-msg hook rejects AI-named Co-Authored-By/Signed-off-by trailers and validates Assisted-by shape, with an allowlist for name collisions."
tags: [pre-commit, ai-policy, git-hooks]
generated: { by: "copilot-cli:claude-opus-5-5", at: "2026-12-04T22:52:58Z" }
status: stable
governance: constraint
code_refs: [".pre-commit-hooks/**", .pre-commit-config.yaml, AI_POLICY.md, .github/workflows/pre-commit-hooks-tests.yml]
sources: ["https://github.com/uw-ssec/project-template/issues/48", "https://github.com/uw-ssec/project-template/pull/49"]
---

## Decision

`.pre-commit-hooks/check-ai-trailers.py` runs at the `commit-msg` stage and
enforces `AI_POLICY.md`: only humans may be co-authors or sign off, and AI
assistance is credited with `Assisted-by: <harness>:<model>`.

`default_install_hook_types: [pre-commit, commit-msg]` in
`.pre-commit-config.yaml` makes `pre-commit install` wire up both stages.

## Why these trade-offs

- **Heuristic name list, not exhaustive detection.** `AI_PATTERNS` is a short
  substring list that is meant to be extended. Detecting "is this an AI" is
  undecidable; catching the defaults that coding agents actually emit is not.
- **An allowlist, not `--no-verify`.** "Claude" is also a human given name, so
  the heuristic has real false positives. `.pre-commit-hooks/ai-trailer-allowlist.txt`
  exempts a specific trailer value, which keeps the hook on for everything else.
  Teaching contributors to reach for `--no-verify` would disable every hook.
- **`Assisted-by` is validated but never required.** An unassisted commit has
  nothing to disclose, so requiring the trailer would punish human-only work.

## Non-obvious: the hook cannot be tested by `pre-commit-all`

`pre-commit run --all-files` only runs `pre-commit`-stage hooks, so the
`commit-msg` hook never executes there and `pixi run pre-commit-all` would
report green over a completely broken script. The stdlib `unittest` suite runs
in CI instead, via `.github/workflows/pre-commit-hooks-tests.yml`, whenever
`.pre-commit-hooks/` changes.

When writing tests for the pattern list, make each fixture depend on exactly one
pattern. An early fixture used `Claude <noreply@anthropic.com>`, which matches
both `claude` and `anthropic`; removing `claude` from `AI_PATTERNS` left the
suite green. Mutating one pattern at a time is how that gap was found.

## Superseded

The tests first ran as a second local pre-commit hook
(`check-ai-trailers-tests`, `language: system`, `python3`) so that
`pixi run pre-commit-all` covered them. Review on #49 moved them to CI: test
execution does not belong in every contributor's commit hook, and the
`language: system` hook assumed a Python 3 on `PATH`.
