<!-- markdownlint-disable -->

# Hardening Report: EnricoMi--publish-unit-test-result-action--docker/v2.24.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **EnricoMi--publish-unit-test-result-action--docker/v2.24.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation: an unquoted shell variable expands workflow-controlled data. In the composite step 'Publish Test Results', `platform="$DOCKER_PLATFORM"` copies the `inputs.docker_platform` value, which is then used as `docker run ${platform:+--platform $platform} \`. The inner `$platform` has no quotes, so the shell splits the value on whitespace and expands glob characters. An attacker-chosen docker_platform value can therefore add extra arguments to `docker run`, such as extra -v mounts, --privileged or -e options. The line is not one of the allowed forms (the `${VAR:+"$VAR"}` guarded form or a shellcheck-annotated array assignment). Fix: quote the inner expansion, e.g. `${platform:+--platform "$platform"}`.

Locations:

- `action.yml:250`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docker/action.yml b/docker/action.yml
index 4544082..82be034 100644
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

I quoted the inner expansion in the 'Publish Test Results' step of action.yml. It now reads `docker run ${platform:+--platform "$platform"}`. When docker_platform is set, its whole value goes to `--platform` as one argument, so it can no longer be split into extra docker options. When it is empty, `--platform` is still left out, as before. This is the same change the previous harden made, so it covers both findings. I also checked the rest of the step: every other `${{ }}` expression is already in the env: block, and every variable `docker run` uses is quoted. Nothing was run or tested.

