<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action/v2.25.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action/v2.25.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag rather than a SHA digest: `image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.25.0'`. Pin it to a digest, e.g. ghcr.io/enricomi/publish-unit-test-result-action@sha256:<digest> # v2.25.0.

Locations:

- `action.yml:160`

### script-injection (severity: high)

Rule (a): a GitHub expression is interpolated directly into run: blocks. Line 29: `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. Line 40: `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_QUERY"`. Use "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/find-workflows/action.yml:29`
- `misc/action/find-workflows/action.yml:40`

### script-injection (severity: high)

Rule (a): a GitHub expression is interpolated directly into run: blocks. Line 35: `pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt`. Line 46: `python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"`. Use "$GITHUB_ACTION_PATH" instead.

Locations:

- `misc/action/package-downloads/action.yml:35`
- `misc/action/package-downloads/action.yml:46`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 85d2882..3790fd6 100644
--- a/action.yml
+++ b/action.yml
@@ -157,7 +157,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.25.0'
+  image: 'docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.25.0@sha256:c94dd210d38e0b4cbed1e3812faf17893823a3dd6385759252af3bbe152a810d'
 
 branding:
   icon: 'check-circle'

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed misc/action/find-workflows/action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/misc/action/find-workflows/action.yml b/misc/action/find-workflows/action.yml
index 3ea4db6..1ed8495 100644
--- a/misc/action/find-workflows/action.yml
+++ b/misc/action/find-workflows/action.yml
@@ -26,7 +26,7 @@ runs:
       shell: bash
       run: |
         python -m pip install --upgrade --force --no-cache-dir pip
-        pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt
+        pip install --force --no-cache-dir -r "$GITHUB_ACTION_PATH/requirements.txt"
         pip freeze | sort
 
     - name: Find workflows
@@ -37,7 +37,7 @@ runs:
         SCRIPT_QUERY: ${{ inputs.query }}
       shell: bash
       run: |
-        python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_QUERY"
+        python "$GITHUB_ACTION_PATH/script.py" "$SCRIPT_URL" "$SCRIPT_QUERY"
 
 branding:
   icon: 'download-cloud'

```

Locations:

- `misc/action/find-workflows/action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed misc/action/package-downloads/action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/misc/action/package-downloads/action.yml b/misc/action/package-downloads/action.yml
index 670c3f0..6cba9d2 100644
--- a/misc/action/package-downloads/action.yml
+++ b/misc/action/package-downloads/action.yml
@@ -32,7 +32,7 @@ runs:
       shell: bash
       run: |
         python -m pip install --upgrade --force --no-cache-dir pip
-        pip install --force --no-cache-dir -r ${{ github.action_path }}/requirements.txt
+        pip install --force --no-cache-dir -r "$GITHUB_ACTION_PATH/requirements.txt"
         pip freeze | sort
 
     - name: Get download info
@@ -43,7 +43,7 @@ runs:
         SCRIPT_PACKAGE: ${{ inputs.package }}
       shell: bash
       run: |
-        python ${{ github.action_path }}/script.py "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"
+        python "$GITHUB_ACTION_PATH/script.py" "$SCRIPT_URL" "$SCRIPT_REPO" "$SCRIPT_PACKAGE"
 
 branding:
   icon: 'download-cloud'

```

Locations:

- `misc/action/package-downloads/action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned the Docker image in action.yml. It is now docker://ghcr.io/enricomi/publish-unit-test-result-action:v2.25.0@sha256:c94dd210d38e0b4cbed1e3812faf17893823a3dd6385759252af3bbe152a810d, keeping the scheme and tag. In misc/action/find-workflows/action.yml and misc/action/package-downloads/action.yml, swapped the inline ${{ github.action_path }} in the run: steps for a quoted "$GITHUB_ACTION_PATH". This puts back the changes from the previous harden.

