<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action/v2.26.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action/v2.26.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: script in two steps. 'Install Python dependencies' has `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. 'Find workflows' has `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_QUERY"`. The value is pasted into the script text before the shell runs, and it is not quoted. Fix: use the quoted env var "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/find-workflows/action.yml:29`
- `misc/action/find-workflows/action.yml:40`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: script in two steps. 'Install Python dependencies' has `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. 'Get download info' has `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"`. Fix: use the quoted env var "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/package-downloads/action.yml:35`
- `misc/action/package-downloads/action.yml:46`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In misc/action/find-workflows/action.yml and misc/action/package-downloads/action.yml, replaced inline ${{ github.action_path }} in run: scripts (pip install -r and python script.py) with quoted "$GITHUB_ACTION_PATH/..." (runner-provided env var, bash shell).

