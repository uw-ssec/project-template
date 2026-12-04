# Pre-commit & Quality Standards

**Load when:** you are about to commit, open a PR, or claim that checks pass.

## Pre-commit Checks (MANDATORY BEFORE PRs)

**Always run pre-commit checks before creating a pull request.** The PR template
requires this, and PRs will fail if checks don't pass.

```bash
# Install pre-commit hooks (run once per clone)
pixi run pre-commit-install
# ✓ Installs .git/hooks/pre-commit and .git/hooks/commit-msg
# ✓ Hooks will automatically run on every commit

# Run pre-commit on staged files only
pixi run pre-commit
# ✓ Fast, only checks staged changes
# ✓ Will auto-fix many issues (trailing whitespace, end-of-file, formatting)
# ⚠️ If fixes are made, files are modified; you must re-stage them

# Run pre-commit on ALL files (required before PR submission)
pixi run pre-commit-all
# ✓ Takes 1-3 minutes on first run (installs hook environments)
# ✓ Subsequent runs are fast (environments are cached)
# ✓ Auto-fixes issues where possible
```

To check a specific file, pass it through the task:
`pixi run pre-commit --files <path>`.

**Pre-commit Hooks Configured:**

- check-added-large-files, check-case-conflict, check-merge-conflict
- check-yaml, check-symlinks
- fix-end-of-files, trim-trailing-whitespace, mixed-line-ending
- prettier (formats YAML, Markdown, HTML, CSS, JavaScript, JSON)
- codespell (spell checking)
- Disallow improper capitalization (e.g., incorrect → correct)
- Validate Dependabot config and GitHub workflows
- detect-secrets (blocks new secrets against `.secrets.baseline`)
- Enforce the AI attribution policy on the commit message (`commit-msg` stage;
  see below)

**Files Excluded from Pre-commit:** `pixi.lock`, `onboarded.md`,
`.secrets.baseline`

## Commit-Message Hook: AI Attribution

`.pre-commit-hooks/check-ai-trailers.py` runs at the `commit-msg` stage and
enforces [`AI_POLICY.md`](../../AI_POLICY.md). It rejects a commit when:

- a `Co-Authored-By:` or `Signed-off-by:` trailer names what looks like an AI
  tool or model (`Claude`, `Copilot`, `noreply@anthropic.com`, …) — only humans
  may be co-authors or sign off; or
- an `Assisted-by:` trailer is present but is not in `<harness>:<model>` form
  (lowercase hyphenated harness slug, colon, model id, optional analysis tools).

The hook does not require an `Assisted-by:` trailer — an unassisted commit has
nothing to disclose.

AI name matching is a heuristic, so a human whose name or address collides with
it is blocked too. Add that person's full trailer value to
`.pre-commit-hooks/ai-trailer-allowlist.txt`, one per line, rather than skipping
the hook.

`pre-commit run --all-files` only runs `pre-commit`-stage hooks, so it never
exercises this hook. Its unit tests run in CI instead
(`.github/workflows/pre-commit-hooks-tests.yml`) whenever `.pre-commit-hooks/`
changes. Run them locally with:

```bash
pixi run python -m unittest discover -s .pre-commit-hooks/tests
```

## Making Changes: Validated Workflow

1. **Setup (first time):**

   ```bash
   pixi install
   pixi run pre-commit-install
   ```

2. **Make your changes** to files — surgically, per
   [working-agreement.md](working-agreement.md).

3. **Test changes:**

   ```bash
   # Stage your changes
   git add <files>

   # Run pre-commit checks
   pixi run pre-commit

   # If checks fail and auto-fix issues, re-add the fixed files
   git add <files>
   ```

4. **Before creating a PR:**

   ```bash
   # Run all checks on all files
   pixi run pre-commit-all

   # Verify all checks pass (should show all "Passed" or "Skipped")
   ```

5. **Create PR:** work through the checklist in
   [contribution-discipline.md](contribution-discipline.md) before submitting.
   - PR template requires confirming `pre-commit run --all-files` was run
   - Follow Conventional Commits for PR titles
   - Link related issues using "Resolves #<issue-number>"

## Documentation Standards

- Follow Conventional Commits for commit messages and PR titles
- Use Markdown with proper formatting (enforced by prettier)
- Spell check enabled (codespell)
- No trailing whitespace
- Files must end with newline
- Consistent line endings
