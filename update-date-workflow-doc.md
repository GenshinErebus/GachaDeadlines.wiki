Technical Walkthrough: update-date.yml
This page documents the GitHub Actions CI/CD workflow automation, automated timestamp updates, and cache-busting version injection logic line by line for the Gacha Deadlines Tracker.

🏷️ Workflow Metadata & Permissions (Lines 1–4)
Defines workflow name and repository access permissions.

Line 1 (name: Auto Update Timestamp): Human-readable workflow identifier displayed in GitHub Actions UI.
Lines 3–4 (permissions: contents: write): Grants workflow permission to modify repository files, required for committing changes back to the repo. Without this, pushes would fail with authorization errors.
🎯 Trigger Conditions (Lines 6–9)
Specifies when the workflow executes automatically.

Lines 6–9:
    on:
      push:
        paths:
          - 'script.js'
    ```
    - **`on: push:`**: Triggers on every `git push` event to the repository.
    - **`paths: - 'script.js'`**: Filter condition—workflow ONLY runs if `script.js` file changes. Pushes modifying other files (CSS, HTML, configs) skip this workflow entirely.
    - **Purpose:** Ensures timestamp/version updates occur only when JavaScript data is modified, preventing unnecessary commits.

---

## ⚙️ Job Configuration (Lines 11–12)

Declares the automation job and execution environment.

*   **Line 11 (`jobs:`):** Root-level key defining all workflow jobs.
*   **Line 12 (`update-html:`):** Unique job identifier used internally for references and logging.
*   **Line 13 (`runs-on: ubuntu-latest`):** Executes workflow on GitHub-hosted Ubuntu virtual machine (latest LTS version). Provides clean, reproducible environment with pre-installed Git, Bash, Node.js.

---

## 📋 Step 1: Repository Checkout (Lines 14–20)

Clones repository code into runner workspace and configures authentication.

*   **Lines 14–20:**
    ```yaml
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          token: ${{ secrets.BYPASS_TOKEN }}
          persist-credentials: true
    ```
    - **`actions/checkout@v4`:** Official GitHub Action for cloning repository into runner filesystem.
    - **`token: ${{ secrets.BYPASS_TOKEN }}`**: Custom secret override—uses `BYPASS_TOKEN` instead of default `GITHUB_TOKEN`. Required if branch protection rules or custom auth is needed for push operations.
    - **`persist-credentials: true`**: Retains git authentication credentials for subsequent `git push` commands in later steps. Without this, pushes would fail due to missing authentication.

---

## 📅 Step 2: Date Injection & Version Update (Lines 22–31)

Executes shell commands to insert timestamp and update cache-busting version parameters.

### Environment Variable Initialization (Lines 23–26)

bash CURRENT_DATE="Updated $(date -u '+%d %B %Y')" COMMIT_HASH="${{ github.sha }}" SHORT_HASH=${COMMIT_HASH:0:7}


*   **Line 23 (`CURRENT_DATE="Updated $(date -u '+%d %B %Y')"`):** Generates UTC-formatted date string using Unix `date` command. Output example: `Updated 10 August 2026`. Uses `-u` flag for UTC timezone (matches server-side timestamps in `script.js`).
*   **Line 24 (`COMMIT_HASH="${{ github.sha }}"`):** Extracts full 40-character SHA hash of current commit using GitHub Actions context variable `${{ github.sha }}`.
*   **Line 25 (`SHORT_HASH=${COMMIT_HASH:0:7}`):** Slices first 7 characters from commit hash for brevity (standard Git short-hash format). Example: `f637c67`. Used for cache-busting query parameters (`?v=f637c67`).

### SED String Replacement Commands (Lines 27–30)

bash sed -i "s|.LAST_UPDATE_HERE.|<p id="update-status"><!-- LAST_UPDATE_HERE -->${CURRENT_DATE}<!-- END_UPDATE --></p>|g" index.html sed -i "s|.SCRIPT_VERSION.|<!-- SCRIPT_VERSION --><script src="script.js?v=${SHORT_HASH}"></script><!-- END_SCRIPT -->|g" index.html sed -i "s|.STYLE_VERSION.|<!-- STYLE_VERSION --><link rel="stylesheet" href="style.css?v=${SHORT_HASH}"><!-- END_STYLE -->|g" index.html


*   **`sed -i`**: Stream editor command with in-place file modification (Linux/Mac syntax). Edits `index.html` directly without temporary files.
*   **`s|pattern|replacement|g`**: Substitution syntax using pipe (`|`) as delimiter (avoids escaping forward slashes in HTML). `g` flag replaces ALL occurrences per line.
*   **Line 27 (Timestamp Update):** Finds line containing `LAST_UPDATE_HERE` comment marker, replaces entire line with full `<p id="update-status">` block including generated `${CURRENT_DATE}`. Escapes double quotes (`\"`) within HTML attributes.
*   **Line 28 (Script Version):** Finds `SCRIPT_VERSION` comment marker, replaces with `<script>` tag including `${SHORT_HASH}` in query parameter (`script.js?v=f637c67`).
*   **Line 29 (Style Version):** Finds `STYLE_VERSION` comment marker, replaces with `<link>` tag including `${SHORT_HASH}` in query parameter (`style.css?v=f637c67`).

---

## 📤 Step 3: Commit & Push Changes (Lines 31–43)

Configures Git identity and pushes modified `index.html` back to repository.

### Environment Variable Setup (Lines 32–35)

yaml env: BYPASS_TOKEN: ${{ secrets.BYPASH_TOKEN }} REPO_PATH: ${{ github.repository }}

- **`BYPASS_TOKEN`**: Secret value passed from GitHub Secrets store, used for git authentication during push.
- **`REPO_PATH`**: Current repository path (e.g., `GenshinErebus/GachaDeadlines`) from `${{ github.repository }}` context.

### Git Configuration (Lines 37–40)

bash git config --global user.name "github-actions[bot]" git config --global user.email "41898282+github-actions[bot]@users.noreply.github.com"


*   **Lines 37–38:** Sets global Git user identity to official GitHub bot account. Required because runner environment has no default identity configured.
*   **Email format:** Follows GitHub's `username+botID@users.noreply.github.com` convention for bot accounts. Commits will show as authored by `github-actions[bot]`.

### Staging & Conditional Push (Lines 41–43)

bash git add index.html

- **Stage modified file:** Prepends changes to staging area for next commit operation. Only `index.html` staged (no CSS/JS modifications in this workflow).

### Commit Decision Logic (Lines 44–51)

bash if ! git diff-index --quiet HEAD; then git commit -m "pushing timestamp updates [skip ci]" git push origin HEAD:main else echo "No changes detected in index.html" fi


*   **Line 44 (`if ! git diff-index --quiet HEAD; then`):** Checks if staging area differs from HEAD commit. `--quiet` suppresses output; `!` inverts exit code (true = differences exist).
*   **Line 45 (`git commit -m "pushing timestamp updates [skip ci]"`):** Creates commit with descriptive message. **`[skip ci]`** keyword tells GitHub to NOT trigger workflows recursively—prevents infinite loop (this workflow wouldn't re-trigger on its own commits).
*   **Line 46 (`git push origin HEAD:main`):** Pushes current branch (`HEAD`) to `main` branch on remote `origin`. Overwrites remote with local changes.
*   **Lines 48–49 (`else echo "No changes detected..."`):** Fallback branch—prints diagnostic message if sed replacements produced no actual content differences (edge case where date/hash already matches).

---

## 🔐 Security & Authentication Flow

| Component | Purpose | Risk Mitigation |
|-----------|---------|-----------------|
| **`secrets.BYPASS_TOKEN`** | Custom PAT for authenticated pushes | Scoped permissions limit blast radius if compromised |
| **`persist-credentials: true`** | Retain auth across steps | Avoids plaintext token exposure in later scripts |
| **`github-actions[bot]` identity** | Non-human commit attribution | Clear audit trail distinguishing bot vs human activity |
| **`[skip ci]` commit message** | Prevent workflow recursion | Stops infinite loop where workflow triggers itself endlessly |

---

## 📊 Automation Architecture Diagram

push to script.js ↓ GitHub Actions triggered (on: push, paths: script.js) ↓ ubuntu-latest runner provisioned ↓

Checkout code (actions/checkout@v4) ↓
Generate timestamp + commit hash (bash commands) ↓
Inject via sed (replace markers in index.html) ↓
Configure git identity (github-actions[bot]) ↓
Stage + commit + push (conditional check) ↓ index.html updated in repo → Deployment refresh

---

## ⚠️ Edge Case Handling

| Scenario | Behavior | Outcome |
|----------|----------|---------|
| **No changes to script.js** | Workflow skipped entirely | No CI cost wasted, no unnecessary commits |
| **Timestamp already current** | `git diff-index` returns false | Else branch prints "No changes detected" |
| **Network failure on push** | Exit code ≠ 0 | Workflow fails, GitHub notifies maintainer |
| **Secret not configured** | Token lookup returns empty | checkout action fails, workflow aborts |
| **Branch protection enabled** | Push rejected without permissions | Requires `contents: write` permission granted |

---

> ### ⚠️ Critical Implementation Notes
>
> - **Recursive trigger prevention:** `[skip ci]` in commit message essential to avoid infinite loop (workflow would re-trigger on its own commits)
> - **Timezone consistency:** `date -u` ensures UTC alignment with `script.js` timestamp storage format
> - **Atomic updates:** Single-file modification (`index.html` only) reduces merge conflict risk
> - **Token scoping:** `BYPASS_TOKEN` should have minimal permissions (repo scope, write access to contents only)
> - **Error tolerance:** Conditional push (`if diff-index`) prevents failing workflow on no-op scenarios

---

## 🔧 Maintenance Recommendations

| Task | Frequency | Command/Action |
|------|-----------|----------------|
| **Rotate BYPASS_TOKEN** | Every 90 days | Regenerate in Repo Settings → Secrets |
| **Verify action version** | Quarterly | Check `actions/checkout@v4` latest release notes |
| **Audit commit history** | Monthly | Review `index.html` changes in GitHub UI |
| **Test manual trigger** | After updates | Run workflow manually via Actions tab |

---

<details>
<summary><strong>🔍 Expand: Full Workflow Execution Timeline</strong></summary>

T+0s: Developer pushes script.js with new event data T+1s: GitHub detects push, evaluates 'paths' filter T+2s: Match found (script.js changed), workflow queued T+5s: Ubuntu runner allocated, environment initialized T+10s: Repository cloned (actions/checkout@v4) T+15s: Timestamp + hash variables computed (date + sha) T+20s: sed replacements executed (3 x index.html edits) T+25s: git config identity set T+30s: git add index.html staged T+35s: git diff-index checks for actual content changes T+40s: If changes exist → git commit + git push T+45s: Remote repository updated, workflow completes T+50s: Deployment system detects index.html change, rebuilds site T+60s: Visitors see updated timestamp + cache-busted assets


Total pipeline duration: **~60 seconds** from push to live update.

</details>