---
name: commit
description: Run the repository audit and /commit workflow. Use when asked to audit Git state, inspect repository files and tools, or commit staged changes with the progression changelog workflow.
argument-hint: "[optional commit message]"
user-invocable: true
---

# Commit Progression Changelog Builder

Portable project-template skill for the `/commit` audit and two-commit Git progression workflow:
1. **Audit & baseline check**: Verifies required template files, repository structure, development tools, agent configuration, and Git status before asking for confirmation.
2. **Primary commit (`<new_commit>`)**: Commits the user's staged changes with their chosen commit message.
3. **Automatic changelog commit (`<new_changelog_commit>`)**: Prepends a 3–4 line Progression Summary and a 3–4 line Keylogger Report to `CHANGELOG.md` and commits it separately.
4. **Push to remote**: Pushes both commits to the configured Git remote (`origin`).

Commit chain across runs:
`<old_commit_a> --> <old_changelog_commit_a> --> <new_commit> --> <new_changelog_commit>`

---

## Safety Rules

- **Never** automatically stage (`git add`) or commit (`git commit`) files without explicit user confirmation.
- **Never** modify files during the audit. The audit is read-only.
- **Never** execute destructive Git commands (for example, `git push --force`, `git reset --hard`, or `git clean -fd`).
- **Never** expose API keys, credentials, tokens, or secrets (never commit secrets or `android/local.properties`).
- **Always** report missing files, missing tools, and command errors accurately without fabricating output.
- **Always** wait for explicit user confirmation before performing any commit or push.

---

## Step-by-Step Workflow

### Step 0: Audit the Repository

Run read-only checks. Do not modify, stage, or commit files in this step.

1. **Print repository files** inside `Source-Code/`, `apk/`, `assets/`, and `setup/`, with files only:
   ```powershell
   Get-ChildItem -Recurse -File Source-Code, apk, assets, setup |
     Where-Object {
       $_.FullName -notmatch '[\\/](\.dart_tool|build|\.idea)([\\/]|$)' -and
       $_.Name -notlike '*.iml' -and
       $_.FullName -notmatch '[\\/]android[\\/]local\.properties$'
     } |
     Sort-Object FullName |
     ForEach-Object { $_.FullName.Substring((Get-Location).Path.Length + 1) }
   ```
   - If a requested directory does not exist, report it as `MISSING`.
   - Do not print contents of files or expose credentials or secrets.

2. **Check development tools** and report `PASS` or `MISSING`:
   ```powershell
   flutter --version
   git --version
   python --version
   adb devices
   opencode --version
   ```
   - Report the real command output and version/status.
   - For OpenCode, also verify `opencode.json` configuration and report installation and configuration separately.

3. **Verify required template and wiring files**:
   - `.github/skills/commit/SKILL.md`
   - `.github/skills/commit/scripts/update_changelog.py`
   - `setup/AGENTS.md`
   - `setup/COMMIT_COMMAND.md`
   - `opencode.json`
   - `setup/keylogger/Windows/logs/.gitkeep`
   - Report each as `PASS` or `MISSING`.

4. **Check agent configuration**:
   - OpenCode wiring (`opencode.json` -> `.github/skills`, `setup/AGENTS.md`, `setup/COMMIT_COMMAND.md`).
   - Antigravity discovery (`.agents/skills.json` -> `.github/skills`, or global `~/.gemini/config/skills/`).
   - Report `PASS` or `MISSING` without assuming a configuration exists.

5. **Audit Git status**:
   ```bash
   git rev-parse --is-inside-work-tree
   git rev-parse --abbrev-ref HEAD
   git diff --cached --name-only
   git diff --name-only
   git ls-files --others --exclude-standard
   git status --short --branch
   ```
   - Check `origin` separately without printing raw credentials:
     ```powershell
     $origin = git remote get-url origin
     if ($LASTEXITCODE -eq 0) {
       $safe = $origin -replace '^(https?://)[^/@]+@', '$1***@'
       $safe = $safe -replace '([?&](?:access_token|token|key|password|passwd)=)[^&]*', '$1***'
       [PSCustomObject]@{ Remote = 'origin'; URL = $safe }
     } else {
       [PSCustomObject]@{ Remote = 'origin'; URL = 'MISSING' }
     }
     ```
   - Never print the raw remote URL. Redact embedded credentials, tokens, and query parameters.
   - Report: **current branch**, **remote `origin`**, **staged files**, **unstaged modifications**, **untracked files**, and **uncommitted changes**.
   - If the directory is not a Git repository, stop and instruct the user to initialize Git (`git init`), add `origin` (`git remote add origin <url>`), and stage files manually.
   - If no `origin` remote is configured, note it under **Issues requiring attention** (needed for the push step).

6. **Display a complete audit report** with:
   - Repository file list
   - Development tools status
   - Required file verification
   - Agent configuration status
   - Git status
   - `PASS / MISSING` summary
   - Issues requiring attention

7. Ask explicitly: `"Commit these files?"` and wait for the user's reply before proceeding.

### Step 1: Pre-Flight Gate Check (Staged Files)

Run:
```bash
git diff --cached --name-only
```

If nothing is staged, stop immediately and ask the user to stage files with `git add` first. Do not stage files automatically unless the user explicitly instructs you to do so.

### Step 2: Resolve Previous Hashes & Analyze Changes

1. Resolve `<old_commit_a>` and `<old_changelog_commit_a>` from `HEAD` (and `HEAD~1` if `HEAD` is a `docs(changelog):` commit).
2. Inspect `git diff --cached --stat` and `git diff --cached`.
3. Inspect the newest `.log` file in `setup/keylogger/Windows/logs/` (reconstructing backspaces and line breaks) and compare it against the staged changes.

### Step 3: Prompt for Commit Message (Required)

List the staged files briefly and ask:
*"What commit message would you like to use for this commit?"*

Wait for the user's reply before committing.

### Step 4: Create Primary Commit (`<new_commit>`)

1. Ensure `CHANGELOG.md` is unstaged (`git reset HEAD CHANGELOG.md`) so it stays in its own commit.
2. Commit staged files: `git commit -m "<user_commit_message>"`
3. Capture `NEW_HASH` (`git rev-parse --short=7 HEAD`) and current IST timestamp (`YYYY-MM-DD HH:MM:SS IST`).

### Step 5: Prepend Progression Section to `CHANGELOG.md`

Prepend immediately below the `---` divider under `# Changelog`:

```markdown
## [<new_commit>] - <YYYY-MM-DD HH:MM:SS IST>

- **Progression**: `<old_commit_a>` --> `<new_commit>`
- **Old Commit Hash**: `<old_commit_a>`
- **New Commit Hash**: `<new_commit>`
- **Timestamp (IST)**: `<YYYY-MM-DD HH:MM:SS IST>`
- **Commit Message**: `<user_commit_message>`

### Progression Summary
<3 to 4 simple, plain-English lines summarizing what changed.>

### Keylogger Report
<3 to 4 simple, plain-English lines comparing the latest .log file in setup/keylogger/Windows/logs/ with the commit.>

---
```

*(If a prior changelog commit `<old_changelog_commit_a>` exists, format Progression as `` `<old_commit_a>` --> `<old_changelog_commit_a>` --> `<new_commit>` ``.)*

You can also run the bundled helper script:
```bash
python .github/skills/commit/scripts/update_changelog.py \
  --changelog CHANGELOG.md \
  --from-git \
  --summary "<3-4 line summary>" \
  --keylog-comparison "<3-4 line keylogger report>" \
  --auto-commit \
  --auto-push
```

### Step 6: Create Separate Changelog Commit (`<new_changelog_commit>`)

```bash
git add CHANGELOG.md
git commit -m "docs(changelog): record progression for <new_commit>"
```

### Step 7: Push to Remote

```bash
git push -u origin HEAD
```

Report the new commit hash, changelog commit hash, push status, and added `CHANGELOG.md` section to the user.
