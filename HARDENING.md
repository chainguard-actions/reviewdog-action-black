<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-black/v3.26.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-black/v3.26.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

entrypoint.sh, which the composite action.yml step runs, downloads the reviewdog installer and pipes it straight into a shell: `wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"`. The URL is pinned to a commit, but install.sh then fetches release binaries over the network. Save the script to a file first, check it (for example against a checksum), and run it as a separate step.

Locations:

- `entrypoint.sh:16`

### github-env-injection (severity: high)

Multi-line write to $GITHUB_ENV with a FIXED heredoc delimiter (rule f): `echo "BLACK_CHECK_FILE_PATHS<<EOF" >> "$GITHUB_ENV"`, then `echo "${black_check_file_paths[@]}" >> "$GITHUB_ENV"`, then `echo "EOF" >> "$GITHUB_ENV"`. The value comes from black's output, which depends on file names in the repository (controllable through a PR) and on the INPUT_WORKDIR and INPUT_BLACK_ARGS inputs. A value containing a line equal to `EOF` ends the block early, and every line after it is injected as a new environment variable. Generate the delimiter from a secure random source such as /dev/urandom, or strip newlines from the value.

Locations:

- `entrypoint.sh:89`

### script-injection (severity: high)

Rule (b): unquoted expansion of env vars that hold workflow-controlled inputs in the script run by the action step. The array-assignment exemption does not apply here because these are not NAME=($VAR) assignments. Offending lines: `black_check_output="$(black --diff --quiet --check . ${INPUT_BLACK_ARGS})"` (line 31), `${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"` (line 44), `black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)" || true` (line 49), `black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)"` (line 53), `${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"` (line 65). Split each one into an array once, using a NAME=($VAR) assignment with a shellcheck SC2206 directive, and pass "${NAME[@]}".

Locations:

- `entrypoint.sh:31`
- `entrypoint.sh:44`
- `entrypoint.sh:49`
- `entrypoint.sh:53`
- `entrypoint.sh:65`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index c610e43..21af5e4 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -13,7 +13,14 @@ export REVIEWDOG_GITHUB_API_TOKEN="${INPUT_GITHUB_TOKEN}"
 export REVIEWDOG_VERSION=v0.21.3
 
 echo "[action-black] Installing reviewdog..."
-wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"
+REVIEWDOG_INSTALL_SCRIPT="$(mktemp)"
+wget -O "${REVIEWDOG_INSTALL_SCRIPT}" -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh
+if [[ ! -s "${REVIEWDOG_INSTALL_SCRIPT}" ]] || ! head -n 1 "${REVIEWDOG_INSTALL_SCRIPT}" | grep -q '^#!'; then
+  echo "[action-black] ERROR: downloaded reviewdog install script is invalid." >&2
+  exit 1
+fi
+sh "${REVIEWDOG_INSTALL_SCRIPT}" -b /tmp "${REVIEWDOG_VERSION}"
+rm -f "${REVIEWDOG_INSTALL_SCRIPT}"
 echo "[action-black] Reviewdog version: ${REVIEWDOG_VERSION}"
 
 if [[ "$(which black)" == "" ]]; then
@@ -86,9 +93,10 @@ done <<< "$black_check_output"
 
 # Append the array elements to BLACK_CHECK_FILE_PATHS in github env.
 # shellcheck disable=SC2129
-echo "BLACK_CHECK_FILE_PATHS<<EOF" >> "$GITHUB_ENV"
+ENV_EOF="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"
+echo "BLACK_CHECK_FILE_PATHS<<${ENV_EOF}" >> "$GITHUB_ENV"
 echo "${black_check_file_paths[@]}" >> "$GITHUB_ENV"
-echo "EOF" >> "$GITHUB_ENV"
+echo "${ENV_EOF}" >> "$GITHUB_ENV"
 
 # Throw error if an error occurred and fail_on_error is true.
 if [[ "${INPUT_FAIL_ON_ERROR}" = 'true' && ("${black_exit_val}" -ne '0' ||

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection, script-injection, prior-fix

**Notes:**

All the fixes are in entrypoint.sh, plus one small change in action.yml. I haven't run the action to test them.

- unsafe-shell: the reviewdog install.sh (still pinned to the same commit) is now saved to a temp file. The script stops if that file is empty or its first line isn't a '#!' line. Otherwise it runs it with `sh "$f" -b /tmp "$REVIEWDOG_VERSION"`, with the old `-s --` removed, and then deletes the file. This is a basic check, not a checksum: the finding asked for a checksum, but I couldn't get a trusted hash of install.sh, so I didn't invent one.
- github-env-injection: the BLACK_CHECK_FILE_PATHS block in $GITHUB_ENV now uses a random end marker made from 16 bytes of /dev/urandom. The value itself is written unchanged.
- script-injection: INPUT_BLACK_ARGS and INPUT_REVIEWDOG_FLAGS are each split once into an array (`NAME=($VAR)` with a shellcheck SC2206 disable), which splits on spaces and expands wildcards exactly as upstream's unquoted use did. The arrays are passed as `${arr[@]+"${arr[@]}"}`, so an empty input is safe under `set -u`, including on older bash. All 5 flagged lines now use these arrays. reviewdog still reads black's output from its input as before.
- prior-fix: this re-applies the earlier patch (the installer change and the random end marker).
- action.yml: the entrypoint path is now quoted (`"$GITHUB_ACTION_PATH/entrypoint.sh"`), which fixes paths that contain spaces. Nothing else in action.yml changed.

