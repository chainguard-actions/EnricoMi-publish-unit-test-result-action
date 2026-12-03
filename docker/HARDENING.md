<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action--docker/v2.26.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action--docker/v2.26.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation: unquoted expansion of workflow-controlled data. In the 'Publish Test Results' composite step, `platform="$DOCKER_PLATFORM"` takes its value from inputs.docker_platform, and the next line uses it unquoted: `docker run ${platform:+--platform $platform} \`. The inner `$platform` is unquoted, so the shell splits it on whitespace and expands globs. That lets a caller add extra arguments to `docker run`, for example `linux/amd64 --privileged -v /:/host`. The rule only allows the guarded form when the value is double-quoted. Fix it like this: `${platform:+--platform "$platform"}`.

Locations:

- `action.yml:239`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docker/action.yml b/docker/action.yml
index 484a83b..82b121f 100644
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

In action.yml, the 'Publish Test Results' step now runs `docker run ${platform:+--platform "$platform"}`. The quotes mean a docker_platform value can no longer be split into extra docker run arguments or expanded as a glob, and when the input is empty the flag is still left out completely. This is the same change the previous harden made. I re-read the file after editing to confirm the new line is in place; I didn't run the action or any tests. The rest of the step was already safe: every input comes in through env: and is quoted where it's used.

