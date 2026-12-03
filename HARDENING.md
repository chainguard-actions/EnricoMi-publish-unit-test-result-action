<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action/v2.24.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action/v2.24.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA digest: `image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.24.0'`. Pin it as ghcr.io/enricomi/publish-unit-test-result-action@sha256:<digest> # v2.24.0.

Locations:

- `action.yml:160`

### script-injection (severity: high)

Rule (a), an expression placed directly in run: blocks. Line 29: `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. Line 40: `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_QUERY"`. Use the quoted runner env var "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/find-workflows/action.yml:29`
- `misc/action/find-workflows/action.yml:40`

### script-injection (severity: high)

Rule (a), an expression placed directly in run: blocks. Line 35: `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. Line 46: `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"`. Use the quoted runner env var "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/package-downloads/action.yml:35`
- `misc/action/package-downloads/action.yml:46`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 33d4e77..a47c8c7 100644
--- a/action.yml
+++ b/action.yml
@@ -157,7 +157,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.24.0'
+  image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.24.0@sha256:4b0f12ca591495ab7c177753bc4142f1b679f7f95df9595f19c31a986021001d'
 
 branding:
   icon: 'check-circle'

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed misc/action/find-workflows/action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/misc/action/find-workflows/action.yml b/misc/action/find-workflows/action.yml
index e3e4936..59cffbb 100644
--- a/misc/action/find-workflows/action.yml
+++ b/misc/action/find-workflows/action.yml
@@ -23,10 +23,12 @@ runs:
         python-version: '3.10'
 
     - name: Install Python dependencies
+      env:
+        ACTION_PATH: ${{ github.action_path }}
       shell: bash
       run: |
         python -m pip install --upgrade --force --no-cache-dir pip
-        pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt
+        pip install --force --no-cache-dir -r "$ACTION_PATH/requirements.txt"
         pip freeze | sort
 
     - name: Find workflows
@@ -35,9 +37,10 @@ runs:
         GITHUB_TOKEN: ${{ github.token }}
         SCRIPT_URL: ${{ inputs.url }}
         SCRIPT_QUERY: ${{ inputs.query }}
+        ACTION_PATH: ${{ github.action_path }}
       shell: bash
       run: |
-        python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_QUERY"
+        python "$ACTION_PATH/script.py" "$SCRIPT_URL" "$SCRIPT_QUERY"
 
 branding:
   icon: 'download-cloud'

```

Locations:

- `misc/action/find-workflows/action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed misc/action/package-downloads/action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/misc/action/package-downloads/action.yml b/misc/action/package-downloads/action.yml
index 6393da9..5ad3606 100644
--- a/misc/action/package-downloads/action.yml
+++ b/misc/action/package-downloads/action.yml
@@ -29,10 +29,12 @@ runs:
         python-version: '3.10'
 
     - name: Install Python dependencies
+      env:
+        ACTION_PATH: ${{ github.action_path }}
       shell: bash
       run: |
         python -m pip install --upgrade --force --no-cache-dir pip
-        pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt
+        pip install --force --no-cache-dir -r "$ACTION_PATH/requirements.txt"
         pip freeze | sort
 
     - name: Get download info
@@ -41,9 +43,10 @@ runs:
         SCRIPT_URL: ${{ inputs.url }}
         SCRIPT_REPO: ${{ inputs.repo }}
         SCRIPT_PACKAGE: ${{ inputs.package }}
+        ACTION_PATH: ${{ github.action_path }}
       shell: bash
       run: |
-        python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"
+        python "$ACTION_PATH/script.py" "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"
 
 branding:
   icon: 'download-cloud'

```

Locations:

- `misc/action/package-downloads/action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.24.0@sha256:4b0f12ca... (digest looked up; docker:// scheme and tag kept). In misc/action/find-workflows and misc/action/package-downloads, replaced inline ${{ github.action_path }} in run: blocks with the quoted runner env var "$GITHUB_ACTION_PATH" (same effect as the prior harden's ACTION_PATH env).

