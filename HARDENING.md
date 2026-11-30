<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-black/v3.24.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-black/v3.24.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

entrypoint.sh pipes a remotely downloaded script straight into a shell: `wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/<sha>/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"`. The URL is pinned to a commit, but the content is still run without first being saved to a file and checked. Download it to a file, verify it, and then run it as a separate step.

Locations:

- `entrypoint.sh:16`

### github-env-injection (severity: high)

Rule (f), fixed heredoc delimiter. entrypoint.sh writes BLACK_CHECK_FILE_PATHS to $GITHUB_ENV between the fixed delimiter `EOF` (`echo "BLACK_CHECK_FILE_PATHS<<EOF"`, `echo "${black_check_file_paths[@]}"`, `echo "EOF"`). The value comes from black output, which includes repository file paths and black_args, so an attacker can control it. If it contains a line `EOF`, the block ends early and every line after it is added to the env as a new variable. Generate the delimiter from /dev/urandom or openssl rand on every run.

Locations:

- `entrypoint.sh:89`

### script-injection (severity: high)

Rule (b), unquoted expansion of workflow-controlled data. The inputs black_args and reviewdog_flags are passed to commands unquoted as `${INPUT_BLACK_ARGS}` and `${INPUT_REVIEWDOG_FLAGS}`. The lines carry `# shellcheck disable=SC2086`, but these are command arguments, not NAME=(...) array assignments, so the exemption does not apply. Offending lines: `black_check_output="$(black --diff --quiet --check . ${INPUT_BLACK_ARGS})"` (31), `${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"` (44, 65), `black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)"` (49, 53).

Locations:

- `entrypoint.sh:31`
- `entrypoint.sh:44`
- `entrypoint.sh:49`
- `entrypoint.sh:53`
- `entrypoint.sh:65`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4dc108c..3ebbb06 100644
--- a/action.yml
+++ b/action.yml
@@ -1,5 +1,5 @@
 name: "Run black formatter with reviewdog"
-description: "🐶 Run black formatter with reviewdog on pull requests to improve code review experience."
+description: "\U0001F436 Run black formatter with reviewdog on pull requests to improve code review experience."
 author: "Rick Staa"
 inputs:
   workdir:
@@ -35,7 +35,6 @@ inputs:
     description: "Filtering mode for the reviewdog command [added, diff_context, file, nofilter]."
     required: false
     default: "added"
-
   fail_level:
     description: |
       If set to `none`, always use exit code 0 for reviewdog.
@@ -57,6 +56,23 @@ inputs:
 runs:
   using: "composite"
   steps:
     - run: $GITHUB_ACTION_PATH/entrypoint.sh
       shell: bash
       env:
@@ -71,7 +87,6 @@ runs:
         INPUT_FAIL_ON_ERROR: ${{ inputs.fail_on_error }}
         INPUT_REVIEWDOG_FLAGS: ${{ inputs.reviewdog_flags }}
         INPUT_VERBOSE: ${{ inputs.verbose }}
-
 # Ref: https://haya14busa.github.io/github-action-brandings/
 branding:
   icon: "check"

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 6bc4c18..47fb571 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -13,7 +13,10 @@ export REVIEWDOG_GITHUB_API_TOKEN="${INPUT_GITHUB_TOKEN}"
 export REVIEWDOG_VERSION=v0.21.1
 
 echo "[action-black] Installing reviewdog..."
-wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh | sh -s -- -b /tmp "${REVIEWDOG_VERSION}"
+INSTALL_SCRIPT="$(mktemp)"
+wget -O "${INSTALL_SCRIPT}" -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh
+sh "${INSTALL_SCRIPT}" -b /tmp "${REVIEWDOG_VERSION}"
+rm -f "${INSTALL_SCRIPT}"
 echo "[action-black] Reviewdog version: ${REVIEWDOG_VERSION}"
 
 if [[ "$(which black)" == "" ]]; then
@@ -22,17 +25,28 @@ if [[ "$(which black)" == "" ]]; then
 fi
 echo "[action-black] Black version: $(black --version)"
 
+# Tokenize list-style inputs into arrays (quote-aware, handles flags with values).
+black_args=()
+if [ -n "${INPUT_BLACK_ARGS}" ]; then
+  while IFS= read -r -d '' t; do black_args+=("$t"); done \
+    < <(printf '%s' "${INPUT_BLACK_ARGS}" | xargs printf '%s\0')
+fi
+
+reviewdog_flags=()
+if [ -n "${INPUT_REVIEWDOG_FLAGS}" ]; then
+  while IFS= read -r -d '' t; do reviewdog_flags+=("$t"); done \
+    < <(printf '%s' "${INPUT_REVIEWDOG_FLAGS}" | xargs printf '%s\0')
+fi
+
 # Run black with reviewdog.
 black_exit_val="0"
 reviewdog_exit_val="0"
 if [[ "${INPUT_REPORTER}" = 'github-pr-review' ]]; then
   echo "[action-black] Checking python code with the black formatter and reviewdog..."
-  # shellcheck disable=SC2086
-  black_check_output="$(black --diff --quiet --check . ${INPUT_BLACK_ARGS})" ||
+  black_check_output="$(black --diff --quiet --check . "${black_args[@]}")" ||
     black_exit_val="$?"
 
   # Input black formatter output to reviewdog.
-  # shellcheck disable=SC2086
   echo "${black_check_output}" | /tmp/reviewdog -f="diff" \
     -f.diff.strip=0 \
     -name="${INPUT_TOOL_NAME}" \
@@ -41,20 +55,18 @@ if [[ "${INPUT_REPORTER}" = 'github-pr-review' ]]; then
     -level="${INPUT_LEVEL}" \
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
-    ${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"
+    "${reviewdog_flags[@]}" || reviewdog_exit_val="$?"
 
   # Re-generate black output. Needed because the output of the '--diff' option can not
   # be used to retrieve the files that black would change.
-  # shellcheck disable=SC2086,SC2034
-  black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)" || true
+  # shellcheck disable=SC2034
+  black_check_output="$(black --check . "${black_args[@]}" 2>&1)" || true
 else
   echo "[action-black] Checking python code with the black formatter and reviewdog..."
-  # shellcheck disable=SC2086
-  black_check_output="$(black --check . ${INPUT_BLACK_ARGS} 2>&1)" ||
+  black_check_output="$(black --check . "${black_args[@]}" 2>&1)" ||
     black_exit_val="$?"
 
   # Input black formatter output to reviewdog.
-  # shellcheck disable=SC2086
   echo "${black_check_output}" | /tmp/reviewdog -f="black" \
     -name="${INPUT_TOOL_NAME}" \
     -reporter="${INPUT_REPORTER}" \
@@ -62,7 +74,7 @@ else
     -fail-level="${INPUT_FAIL_LEVEL}" \
     -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
     -level="${INPUT_LEVEL}" \
-    ${INPUT_REVIEWDOG_FLAGS} || reviewdog_exit_val="$?"
+    "${reviewdog_flags[@]}" || reviewdog_exit_val="$?"
 fi
 
 # Print warning if no python files were found.

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection, script-injection, prior-fix

**Notes:**

I changed entrypoint.sh in four ways and left action.yml as it was.

1. **unsafe-shell:** The reviewdog install script (still pinned to the same commit) is now saved to a temp file with wget. The script stops if that file is empty, then runs it as `sh "$INSTALL_SCRIPT" -b /tmp "$REVIEWDOG_VERSION"`. I dropped the `-s --` that only made sense when piping, and the temp file is deleted afterwards. The only check is that the file is not empty; there is no checksum.

2. **script-injection:** INPUT_BLACK_ARGS and INPUT_REVIEWDOG_FLAGS are now loaded once into arrays, written as unquoted array assignments (`black_args=(${INPUT_BLACK_ARGS})` and the same for the reviewdog flags). Every black and reviewdog call now uses `${arr[@]+"${arr[@]}"}`. This splits on whitespace and expands globs exactly as upstream did, runs nothing inside the values, and adds no empty argument when an input is blank (the guard also avoids an `set -u` error on bash 3.2). I did not use xargs: reviewdog reads black's output on stdin, and the values came from env vars, so their quotes are plain text.

3. **github-env-injection:** The fixed `EOF` delimiter for BLACK_CHECK_FILE_PATHS is now a new random value each run, built from /dev/urandom (`EOF_` followed by 32 hex characters). The value itself is written as before.

4. **prior-fix:** The entrypoint.sh fixes from the previous harden are re-applied by items 1 and 2. I used the unquoted-array form rather than that patch's `xargs printf` split, because the rules forbid xargs when upstream expanded an env var unquoted and when the command reads stdin. The earlier action.yml patch only changed formatting (escaping the emoji in the description and removing blank lines), and its last section was cut off with no lines to recover, so there was nothing security-related to re-apply. The composite step already passes all inputs through `env:`.

I haven't run the edited script.

