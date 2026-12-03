<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action--docker/v2.25.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action--docker/v2.25.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in the 'Publish Test Results' composite step, the shell variable `platform` is set from the workflow-controlled input `inputs.docker_platform` (via env DOCKER_PLATFORM) and then expanded without quotes: `docker run ${platform:+--platform $platform} \`. Because `$platform` is not quoted inside the `:+` alternative, the shell splits it into separate words and expands globs. A crafted value can therefore inject extra arguments into `docker run`, such as additional `-v` mounts or `--privileged`. Fix: use `${platform:+--platform "$platform"}`.

Locations:

- `action.yml:250`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docker/action.yml b/docker/action.yml
index d5746b0..675af26 100644
--- a/docker/action.yml
+++ b/docker/action.yml
@@ -228,7 +228,7 @@ runs:
       run: |
         # Publish Test Results
         platform="$DOCKER_PLATFORM"
-        docker run ${platform:+--platform $platform} \
+        docker run ${platform:+--platform "$platform"} \
           --workdir "/github/workspace" \
           --rm \
           -e "INPUT_CHECK_NAME" \

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Fixed the unquoted docker platform value in action.yml's 'Publish Test Results' step. It now reads `docker run ${platform:+--platform "$platform"}`, so the value reaches docker as one argument instead of being split into words and glob-expanded. This is the same change the previous harden made. All other workflow inputs in that step were already passed through env: and quoted.

