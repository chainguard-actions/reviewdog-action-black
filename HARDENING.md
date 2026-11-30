<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-black/v3.25.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-black/v3.25.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

entrypoint.sh pipes a remote script straight into a shell: `wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/<sha>/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"`. The URL is pinned to a commit, but install.sh then downloads release binaries, and the script runs without being saved and checked first. Download it to a file, verify it, then run it.

Locations:

- `entrypoint.sh:16`

### github-env-injection (severity: high)

entrypoint.sh writes a multi-line value to $GITHUB_ENV between FIXED heredoc delimiters: `echo "BLACK_CHECK_FILE_PATHS<<EOF"`, `echo "${black_check_file_paths[@]}"`, `echo "EOF"`. The value is a list of file paths parsed from black's output, and a pull request controls those file names. A value with a line equal to `EOF` ends the block early, and every line after it becomes a new env entry (e.g. LD_PRELOAD, BASH_ENV). Build the delimiter from /dev/urandom or openssl rand, or strip newlines with `printf '%s' ... | tr -d '\n\r'`.

Locations:

- `entrypoint.sh:89`
- `entrypoint.sh:90`
- `entrypoint.sh:91`

### script-injection (severity: high)

Rule (b): workflow-controlled inputs are expanded unquoted as command arguments, not in an array assignment, so the SC2086 exemption does not apply. `black --diff --quiet --check . ${INPUT_BLACK_ARGS}` (line 31), `${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"` (lines 44, 65), `black --check . ${INPUT_BLACK_ARGS} 2>&1` (lines 49, 53). INPUT_BLACK_ARGS and INPUT_REVIEWDOG_FLAGS come from inputs.black_args and inputs.reviewdog_flags. Load them into arrays under a shellcheck SC2206 directive (e.g. `# shellcheck disable=SC2206` then `BLACK_ARGS=(${INPUT_BLACK_ARGS})`) and expand them as "${BLACK_ARGS[@]}".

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
index 099cf38..86e0478 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -13,7 +13,14 @@ export REVIEWDOG_GITHUB_API_TOKEN="${INPUT_GITHUB_TOKEN}"
 export REVIEWDOG_VERSION=v0.21.2
 
 echo "[action-black] Installing reviewdog..."
-wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"
+REVIEWDOG_INSTALL_SCRIPT="$(mktemp)"
+wget -O "${REVIEWDOG_INSTALL_SCRIPT}" -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh
+if [[ ! -s "${REVIEWDOG_INSTALL_SCRIPT}" ]]; then
+  echo "[action-black] ERROR: Failed to download reviewdog install script." >&2
+  exit 1
+fi
+sh "${REVIEWDOG_INSTALL_SCRIPT}" -b /tmp "${REVIEWDOG_VERSION}"
+rm -f "${REVIEWDOG_INSTALL_SCRIPT}"
 echo "[action-black] Reviewdog version: ${REVIEWDOG_VERSION}"
 
 if [[ "$(which black)" == "" ]]; then
@@ -22,13 +29,23 @@ if [[ "$(which black)" == "" ]]; then
 fi
 echo "[action-black] Black version: $(black --version)"
 
+# Split list inputs on whitespace (as the previous unquoted expansion did) into arrays.
+black_args=()
+if [[ -n "${INPUT_BLACK_ARGS:-}" ]]; then
+  read -r -d '' -a black_args <<< "${INPUT_BLACK_ARGS}" || true
+fi
+reviewdog_flags=()
+if [[ -n "${INPUT_REVIEWDOG_FLAGS:-}" ]]; then
+  read -r -d '' -a reviewdog_flags <<< "${INPUT_REVIEWDOG_FLAGS}" || true
+fi
+
 # Run black with reviewdog.
 black_exit_val="0"
 reviewdog_exit_val="0"
 if [[ "${INPUT_REPORTER}" = 'github-pr-review' ]]; then
   echo "[action-black] Checking python code with the black formatter and reviewdog..."
   # shellcheck disable=SC2086
-  black_check_output="$(black --diff --quiet --check . ${INPUT_BLACK_ARGS})" ||
+  black_check_output="$(black --diff --quiet --check . ${black_args[@]+"${black_args[@]}"})" ||
     black_exit_val="$?"
 
   # Input black formatter output to reviewdog.
@@ -41,16 +58,16 @@ if [[ "${INPUT_REPORTER}" = 'github-pr-review' ]]; then
     -level="${INPUT_LEVEL}" \
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
-    ${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"
+    ${reviewdog_flags[@]+"${reviewdog_flags[@]}"} || reviewdog_exit_val="$?"
 
   # Re-generate black output. Needed because the output of the '--diff' option can not
   # be used to retrieve the files that black would change.
   # shellcheck disable=SC2086,SC2034
-  black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)" || true
+  black_check_output="$(black --check . ${black_args[@]+"${black_args[@]}"} 2>&1)" || true
 else
   echo "[action-black] Checking python code with the black formatter and reviewdog..."
   # shellcheck disable=SC2086
-  black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)" ||
+  black_check_output="$(black --check . ${black_args[@]+"${black_args[@]}"} 2>&1)" ||
     black_exit_val="$?"
 
   # Input black formatter output to reviewdog.
@@ -62,7 +79,7 @@ else
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
     -level="${INPUT_LEVEL}" \
-    ${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"
+    ${reviewdog_flags[@]+"${reviewdog_flags[@]}"} || reviewdog_exit_val="$?"
 fi
 
 # Print warning if no python files were found.

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection, script-injection, prior-fix

**Notes:**

entrypoint.sh had four fixes:
- unsafe-shell: the reviewdog install script, still pinned to the same commit, is now saved to a mktemp file first. The script stops if that file is empty, and otherwise runs `sh "$file" -b /tmp "$REVIEWDOG_VERSION"`, dropping the `-s --` that only made sense when piping. The temp file is deleted afterwards.
- github-env-injection: BLACK_CHECK_FILE_PATHS is still written to $GITHUB_ENV as a multi-line block, but the fixed EOF marker is replaced with a random one from /dev/urandom (via od). The value itself is written unchanged, without newline stripping.
- script-injection / prior-fix: INPUT_BLACK_ARGS and INPUT_REVIEWDOG_FLAGS are loaded into arrays with an unquoted assignment under a shellcheck SC2206 directive, so they split on whitespace and expand globs exactly as upstream's unquoted $VAR did. Unlike the previous harden's `read -a`, this keeps glob expansion. Every use is expanded as ${arr[@]+"${arr[@]}"} so an empty array doesn't trip set -u on older bash. reviewdog still reads black's output on stdin, with no xargs involved.

