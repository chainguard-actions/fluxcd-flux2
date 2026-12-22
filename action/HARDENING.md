<!-- markdownlint-disable -->

# Hardening Report: fluxcd--flux2--action/v2.10.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--flux2--action/v2.10.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download the binary to the runner's cache dir' writes values that come from inputs to special environment files without stripping newlines first. (1) VERSION comes from inputs.version through env, and nothing removes its newlines when it comes straight from the input (only the version-file path runs tr -d '[:space:]'). It is written with `echo "installed-flux-version=$VERSION" >> "$GITHUB_OUTPUT"`. (2) FLUX_TOOL_DIR comes from inputs.bindir and is written with `echo "$FLUX_TOOL_DIR" >> "$GITHUB_PATH"`, so a value with newlines can add extra PATH entries. Fix: run printf '%s' ... | tr -d '\n\r' on each value right before it is written.

Locations:

- `action.yml:88`
- `action.yml:189`

### github-env-injection (severity: high)

Step 'Setup Plugins Dir' writes FLUXCD_PLUGINS, which comes from inputs.plugin-dir, to $GITHUB_ENV without stripping newlines: `echo "FLUXCD_PLUGINS=$FLUXCD_PLUGINS" >> "$GITHUB_ENV"`. A value with a newline can set any environment variable for later steps.

Locations:

- `action.yml:229`

### github-env-injection (severity: high)

Step 'Set Output' passes on the inherited env var FLUXCD_PLUGINS, which this script does not set, by writing it to $GITHUB_OUTPUT without stripping newlines: `echo "plugin-dir=$FLUXCD_PLUGINS" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:254`

### script-injection (severity: high)

Rule (b): in step 'Download the binary to the runner's cache dir', VERSION comes from inputs.version and is expanded without quotes: `if [[ $VERSION = v* ]]; then`. Inside [[ ]] bash does not split or glob the left-hand side, so the practical risk is low. The check still requires double quotes for any data the workflow controls, so it should read `[[ "$VERSION" = v* ]]`.

Locations:

- `action.yml:85`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $FLUXCD_PLUGINS in step "Setup Plugins Dir" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:229`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action/action.yml b/action/action.yml
index cd02480..e819fce 100644
--- a/action/action.yml
+++ b/action/action.yml
@@ -82,24 +82,27 @@ runs:
           echo "Unable to determine Flux CLI version"
           exit 1
         fi
-        if [[ $VERSION = v* ]]; then
+        if [[ "$VERSION" = v* ]]; then
           VERSION="${VERSION:1}"
         fi
+        VERSION=$(printf '%s' "$VERSION" | tr -d '\n\r')
         echo "installed-flux-version=$VERSION" >> "$GITHUB_OUTPUT"
 
-        OS=$(echo "${RUNNER_OS}" | tr '[:upper:]' '[:lower:]')
+        OS=$(printf '%s' "${RUNNER_OS}" | tr '[:upper:]' '[:lower:]' | tr -d '\n\r')
         if [[ "$OS" == "macos" ]]; then
           OS="darwin"
         fi
-        echo "os=$OS" >> "$GITHUB_OUTPUT"
+        safe_os=$(printf '%s' "$OS" | tr -d '\n\r')
+        echo "os=$safe_os" >> "$GITHUB_OUTPUT"
 
-        ARCH=$(echo "${RUNNER_ARCH}" | tr '[:upper:]' '[:lower:]')
+        ARCH=$(printf '%s' "${RUNNER_ARCH}" | tr '[:upper:]' '[:lower:]' | tr -d '\n\r')
         if [[ "$ARCH" == "x64" ]]; then
           ARCH="amd64"
         elif [[ "$ARCH" == "x86" ]]; then
           ARCH="386"
         fi
-        echo "arch=$ARCH" >> "$GITHUB_OUTPUT"
+        safe_arch=$(printf '%s' "$ARCH" | tr -d '\n\r')
+        echo "arch=$safe_arch" >> "$GITHUB_OUTPUT"
 
         FLUX_EXEC_FILE="flux"
         if [[ "$OS" == "windows" ]]; then
@@ -186,7 +189,8 @@ runs:
         fi
 
         echo "Adding flux to path"
-        echo "$FLUX_TOOL_DIR" >> "$GITHUB_PATH"
+        safe_tool_dir=$(printf '%s' "$FLUX_TOOL_DIR" | tr -d '\n\r')
+        echo "$safe_tool_dir" >> "$GITHUB_PATH"
 
     - name: "Print installed flux version"
       shell: bash
@@ -225,7 +229,8 @@ runs:
           FLUXCD_PLUGINS="${RUNNER_TOOL_CACHE}/flux2/${VERSION}/${OS}/${ARCH}/plugins/"
         fi
 
-        # Export it so subsequent steps can discover the installed plugins.
+        # Export FLUXCD_PLUGINS so subsequent steps can discover the plugins.
+        FLUXCD_PLUGINS=$(printf '%s' "$FLUXCD_PLUGINS" | tr -d '\n\r')
         echo "FLUXCD_PLUGINS=$FLUXCD_PLUGINS" >> "$GITHUB_ENV"
 
         # Create the directory if it does not exist.
@@ -251,4 +256,5 @@ runs:
       if: steps.plugin-support-gate.outputs.plugin-support == 'yes'
       shell: bash
       run: |
-        echo "plugin-dir=$FLUXCD_PLUGINS" >> "$GITHUB_OUTPUT"
+        safe_plugins=$(printf '%s' "$FLUXCD_PLUGINS" | tr -d '\n\r')
+        echo "plugin-dir=$safe_plugins" >> "$GITHUB_OUTPUT"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, static-unsanitized-env-write, prior-fix

**Notes:**

Put the previous harden's changes back into action.yml. VERSION is now quoted in the [[ ]] test. Newlines are stripped with printf | tr -d '\n\r' right before each value is written to an environment file: VERSION, OS and ARCH to GITHUB_OUTPUT, FLUX_TOOL_DIR to GITHUB_PATH, FLUXCD_PLUGINS to GITHUB_ENV, and plugin-dir to GITHUB_OUTPUT in the Set Output step. Nothing else in the action changed. I have not run the action to test these edits.

