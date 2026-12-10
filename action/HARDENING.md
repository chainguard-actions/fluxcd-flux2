<!-- markdownlint-disable -->

# Hardening Report: fluxcd--flux2--action/v2.10.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fluxcd--flux2--action/v2.10.2** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Download the binary to the runner's cache dir' writes values built from inputs to special files without the `printf '%s' ... | tr -d '\n\r'` step. `VERSION` (from inputs.version) is written with `echo "installed-flux-version=$VERSION" >> "$GITHUB_OUTPUT"`. `FLUX_TOOL_DIR` (from inputs.bindir) is written with `echo "$FLUX_TOOL_DIR" >> "$GITHUB_PATH"`. A newline in either input can add extra outputs or PATH entries. The os and arch outputs are built from the inherited RUNNER_OS and RUNNER_ARCH variables and are not sanitized either.

Locations:

- `action.yml:95`
- `action.yml:198`

### github-env-injection (severity: high)

Step 'Setup Plugins Dir' writes FLUXCD_PLUGINS (from inputs.plugin-dir) to GITHUB_ENV without sanitization: `echo "FLUXCD_PLUGINS=$FLUXCD_PLUGINS" >> "$GITHUB_ENV"`. A newline in plugin-dir lets the caller set any environment variable for later steps, such as LD_PRELOAD or PATH.

Locations:

- `action.yml:234`

### github-env-injection (severity: high)

Step 'Set Output' forwards the inherited env var FLUXCD_PLUGINS to GITHUB_OUTPUT without sanitization: `echo "plugin-dir=$FLUXCD_PLUGINS" >> "$GITHUB_OUTPUT"`. This value comes from the workflow or from the earlier input-derived GITHUB_ENV write.

Locations:

- `action.yml:259`

### script-injection (severity: high)

Rule (b): in step 'Download the binary to the runner's cache dir', VERSION holds workflow-controlled data (inputs.version, a version file, or the GitHub API) and is expanded unquoted: `if [[ $VERSION = v* ]]; then`. Quote it as "$VERSION". The real risk is low, because bash does not word-split inside [[ ]], but the rule requires the quotes.

Locations:

- `action.yml:92`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $FLUXCD_PLUGINS in step "Setup Plugins Dir" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:229`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, static-unsanitized-env-write

**Notes:**

action.yml: quoted $VERSION inside [[ ]]. Every value written to GITHUB_OUTPUT, GITHUB_PATH or GITHUB_ENV now goes through printf '%s' | tr -d '\n\r' first, at the line where it is written. That covers installed-flux-version, os, arch, FLUX_TOOL_DIR (to GITHUB_PATH), FLUXCD_PLUGINS (to GITHUB_ENV in Setup Plugins Dir) and plugin-dir (to GITHUB_OUTPUT in Set Output). The original variables are still used for the install path and mkdir. When nothing contains a newline, the action behaves exactly as before. If bindir or plugin-dir does contain a newline, the directory created on disk keeps it but the exported value does not, so the two won't match. Nothing was run to test these changes.

