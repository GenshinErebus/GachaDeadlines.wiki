# Technical Walkthrough: update-date.yml

This page documents the GitHub Actions CI/CD workflow automation, automated timestamp updates, and cache-busting version injection logic line by line for the Gacha Deadlines Tracker.

---

## 🔧 Workflow Metadata and Permissions (Lines 1–4)

Defines workflow name and repository access permissions.

*   Line 1 (name: Auto Update Timestamp): Human-readable workflow identifier displayed in GitHub Actions UI.
*   Lines 3–4 (permissions: contents: write): Grants workflow permission to modify repository files, required for committing changes back to the repo.

---

## 🎯 Trigger Conditions (Lines 6–9)

Specifies when the workflow executes automatically.

*   Lines 6–7 (on: push): Triggers on every git push event to the repository.
*   Lines 8–9 (paths: script.js): Filter condition—workflow ONLY runs if script.js file changes.
*   Purpose: Ensures timestamp/version updates occur only when JavaScript data is modified.

---

## 📋 Job Configuration (Lines 11–13)

Declares the automation job and execution environment.

*   Line 11 (jobs): Root-level key defining all workflow jobs.
*   Line 12 (update-html): Unique job identifier used internally for references and logging.
*   Line 13 (runs-on: ubuntu-latest): Executes workflow on GitHub-hosted Ubuntu virtual machine.

---

## 📦 Step 1: Repository Checkout (Lines 14–20)

Clones repository code into runner workspace and configures authentication.

*   Line 15 (actions/checkout@v4): Official GitHub Action for cloning repository into runner filesystem.
*   Line 16 (token: secrets.BYPASS_TOKEN): Custom secret override for branch protection rules or custom auth.
*   Line 17 (persist-credentials: true): Retains git authentication credentials for subsequent git push commands.

---

## 🔄 Step 2: Date Injection and Version Update (Lines 22–31)

Executes shell commands to insert timestamp and update cache-busting version parameters.

### 🌍 Environment Variable Initialization (Lines 23–26)

*   Line 23 (CURRENT_DATE): Generates UTC-formatted date string using Unix date command. Output example: Updated 10 August 2026.
*   Line 24 (COMMIT_HASH): Extracts full 40-character SHA hash of current commit using GitHub Actions context variable.
*   Line 25 (SHORT_HASH): Slices first 7 characters from commit hash for brevity. Example: f637c67.

### 🔤 SED String Replacement Commands (Lines 27–30)

*   sed -i: Stream editor command with in-place file modification. Edits index.html directly without temporary files.
*   Line 27 (Timestamp Update): Finds line containing LAST_UPDATE_HERE comment marker, replaces entire line with full p tag block.
*   Line 28 (Script Version): Finds SCRIPT_VERSION comment marker, replaces with script tag including hash in query parameter.
*   Line 29 (Style Version): Finds STYLE_VERSION comment marker, replaces with link tag including hash in query parameter.

---

## 💾 Step 3: Commit and Push Changes (Lines 31–43)

Configures Git identity and pushes modified index.html back to repository.

### 🌍 Environment Variable Setup (Lines 32–35)

*   BYPASS_TOKEN: Secret value passed from GitHub Secrets store, used for git authentication during push.
*   REPO_PATH: Current repository path from context variable.

### 🌳 Git Configuration (Lines 37–40)

*   Lines 37–38: Sets global Git user identity to official GitHub bot account (github-actions[bot]).

### 📤 Staging and Conditional Push (Lines 41–51)

*   Line 41 (git add index.html): Prepends changes to staging area for next commit operation.
*   Line 43 (if git diff-index): Checks if staging area differs from HEAD commit.
*   Line 44 (git commit -m): Creates commit with descriptive message. skip ci keyword tells GitHub to NOT trigger workflows recursively.
*   Line 45 (git push origin HEAD:main): Pushes current branch to main branch on remote origin.
*   Lines 48–49 (Else fallback): Prints diagnostic message if sed replacements produced no actual content differences.

---

## 🛡️ Security Components

| Component | Purpose | Risk Mitigation |
|-----------|---------|-----------------|
| secrets.BYPASS_TOKEN | Custom PAT for authenticated pushes | Scoped permissions limit blast radius if compromised |
| persist-credentials: true | Retain auth across steps | Avoids plaintext token exposure in later scripts |
| github-actions[bot] identity | Non-human commit attribution | Clear audit trail distinguishing bot vs human activity |
| [skip ci] commit message | Prevent workflow recursion | Stops infinite loop where workflow triggers itself endlessly |

---

## 🏛️ Automation Architecture Diagram

push to script.js  
↓  
GitHub Actions triggered (on: push, paths: script.js)  
↓  
ubuntu-latest runner provisioned  
↓  
1. Checkout code (actions/checkout@v4)  
↓  
2. Generate timestamp + commit hash (bash commands)  
↓  
3. Inject via sed (replace markers in index.html)  
↓  
4. Configure git identity (github-actions[bot])  
↓  
5. Stage + commit + push (conditional check)  
↓  
index.html updated in repo → Deployment refresh

---

## ⚠️ Edge Case Handling

| Scenario | Behavior | Outcome |
|----------|----------|---------|
| No changes to script.js | Workflow skipped entirely | No CI cost wasted, no unnecessary commits |
| Timestamp already current | git diff-index returns false | Else branch prints No changes detected |
| Network failure on push | Exit code not equal 0 | Workflow fails, GitHub notifies maintainer |
| Secret not configured | Token lookup returns empty | Checkout action fails, workflow aborts |
| Branch protection enabled | Push rejected without permissions | Requires contents: write permission granted |

---

## 🔒 Critical Implementation Notes

*   Recursive trigger prevention: skip ci in commit message essential to avoid infinite loop
*   Timezone consistency: date -u ensures UTC alignment with script.js timestamp storage format
*   Atomic updates: Single-file modification (index.html only) reduces merge conflict risk
*   Token scoping: BYPASS_TOKEN should have minimal permissions (repo scope, write access to contents only)
*   Error tolerance: Conditional push prevents failing workflow on no-op scenarios

---

## 📌 Maintenance Recommendations

| Task | Frequency | Action |
|------|-----------|--------|
| Rotate BYPASS_TOKEN | Every 90 days | Regenerate in Repo Settings then Secrets |
| Verify action version | Quarterly | Check actions/checkout@v4 latest release notes |
| Audit commit history | Monthly | Review index.html changes in GitHub UI |
| Test manual trigger | After updates | Run workflow manually via Actions tab |