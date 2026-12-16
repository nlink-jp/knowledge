# Shell Scripting

Bash / zsh / sed pitfalls. Each entry follows **symptom → why → how to apply**.

---

## Shell dialects

### macOS sed is BSD sed — GNU-incompatible, and which one runs is environment-dependent

**Symptom:** Scripts that work on Linux (GNU sed) break on macOS and vice versa —
a recurring class of trouble. Worse, on machines with Homebrew GNU sed (`gsed`)
installed, *which* sed runs becomes environment-dependent, so "it worked on my
machine" says nothing about portability.

**Why (the major incompatibilities):**
- **`-i` (in-place) syntax differs.** BSD sed requires an extension argument
  (`sed -i '' -e 's/a/b/' f`); GNU sed takes bare `-i`. `sed -i '' ...` breaks
  GNU (treated as an empty filename); bare `-i` makes BSD sed eat the next
  argument as the extension.
- GNU extensions (BRE `\+` `\|`, the `s///I` flag, `sed -z`, …) don't exist in
  BSD sed. Line-continuation for `a`/`i`/`c` also differs (BSD needs `a\` +
  newline).
- **Aliases are interactive-only**: `alias sed=gsed` in interactive zsh does not
  affect `sed` inside scripts, which resolve via PATH. Conversely, putting
  Homebrew's gnubin (`$(brew --prefix)/opt/gnu-sed/libexec/gnubin`) on PATH
  switches scripts to GNU sed too, diverging from stock macOS. This structure is
  why one-liners that worked interactively break in scripts, and vice versa.

**How to apply:**
- Safest in scripts: **avoid `-i` entirely** — standardize on
  `sed ... > tmp && mv tmp file` (identical behavior on containers/Linux and
  macOS). If `-i` must be used, restrict to the **attached form `-i.bak`**
  (accepted by both) and delete the `.bak` afterwards.
- When GNU features are needed, don't rely on whatever `sed` is: **call `gsed`
  explicitly**, check with `command -v gsed`, and fail with a clear message when
  missing.
- Runtime detection: `sed --version` answers only for GNU (BSD sed errors).
- Review trigger: on seeing `sed -i`, always ask "on which OS, with which sed?"

### zsh parameter expansion is not bash — no word splitting, no globbing

**Symptom:** Pasting bash-oriented one-liners and snippets into macOS's default
interactive shell (zsh) changes their behavior — another recurring class of
trouble.

**Why (the major differences):**
- **Unquoted `$var` is not word-split** (`SH_WORD_SPLIT` off by default):
  `opts="-l -a"; ls $opts` splits into two args in bash but passes the single
  word `"-l -a"` in zsh.
- **Unquoted `$var` is not glob-expanded** (`GLOB_SUBST` off by default):
  `pat='*.md'; ls $pat` passes the literal `*.md` in zsh.
- **Unmatched globs are errors** (`NOMATCH` on by default): bash passes the
  pattern through literally; zsh aborts with `zsh: no matches found` **before
  running the command**. `scp host:*.gz .` failing on the local glob is the
  classic case.
- **Arrays are 1-indexed**, and `$array` expands to all elements (bash: first
  element only).

**How to apply:**
- **Give scripts a `#!/bin/bash` (or `#!/usr/bin/env bash`) shebang and run them
  as bash**, independent of the interactive shell's dialect. Avoid `sh file.sh`
  and `source`-ing (both change the interpreter).
- When targeting zsh, use the explicit operators: `${=var}` for word splitting,
  `${~var}` for globbing, `*.tmp(N)` (or `setopt null_glob`) to tolerate no
  matches. Hold argument lists as **arrays**, not strings
  (`opts=(-l -a); ls $opts`).
- Always quote globs meant to expand remotely (scp/ssh).
- **The glob in `git -C <dir> add *.md` expands in the current directory, not in `<dir>`.** With no match
  it aborts with `no matches found` (hit in 2026-09); with a same-named file in the current directory it
  expands silently to that list instead — `git add` then runs with another repository's file names
  (the shell expands globs before running the command; `-C` takes effect only once `git` starts).
  With `git -C` or `make -C`, name the files explicitly, or `cd <dir> &&` first.
- One-liners in documentation either state "run under bash" or are written to
  behave identically in both shells.

### On macOS's bash 3.2, an empty array under `set -u` is an unbound variable

**Symptom:** A fixture script built its optional arguments as an array and
expanded them in the middle of a long command:

```sh
set -euo pipefail
AUDIO_ARGS=()
[ -n "${WANT_AUDIO:-}" ] && AUDIO_ARGS=(-audiodev spice,id=a -device virtio-sound-pci,audiodev=a)
podman run ... "${AUDIO_ARGS[@]}" ...
```

With the option off, the script died before doing anything:
`AUDIO_ARGS[@]: unbound variable`.

**Why:** macOS still ships bash 3.2 as `/bin/bash`, and there `"${arr[@]}"` on an
*empty* array counts as unset under `set -u`. Bash 4.4 and later special-case it.
A script with `#!/bin/bash` gets 3.2 on macOS no matter which bash Homebrew
installed, so this is invisible when it is developed or tested under bash 5.

**How to apply:** Expand optional arrays as `${arr[@]+"${arr[@]}"}`, which yields
nothing when the array is empty and the elements otherwise. The same applies to
`$@` in a function with no arguments. Do not reach for `set +u` around the call:
that disables the check for everything else on the line too. And remember the
neighbouring trap in the same construct — a `#` comment cannot be placed inside a
backslash-continued command; it swallows the continuation and the command runs
with the wrong arguments or not at all.

### In zsh, `log` is a builtin — read the macOS log with `/usr/bin/log`

**Symptom:** `log show --last 5m ...` in zsh failed with
`log:1: too many arguments`. Where the error was easy to miss (output piped into
grep), it looked like "no matching entries".

**Why:** zsh has a builtin `log` (for login watching), and a builtin wins over
`/usr/bin/log` on the PATH.

**How to apply:**
- Write `/usr/bin/log show ...` with the absolute path.
- Believe a result of zero entries only after the same command finds entries in
  a window known to have them (a positive control).

### zsh's `path` is tied to `PATH` — as a loop variable it makes every command disappear

**Symptom:** `while read sha path; do h=$(git hash-object -- "$path"); ...; done < list`
run in zsh printed `command not found: git` from the first line on, and all
1,043 files were reported as mismatches (lib-series TOML decoder, 2026-11).

**Why:** in zsh `path` is an array tied to `PATH`; assigning it rewrites `PATH`.
Once `read ... path` stores the first file name in `path`, `PATH` is that file
name alone. In bash it is an ordinary variable, so the same script works there.

**How to apply:**
- In scripts zsh may run, never name a variable `path` (nor `cdpath`, `fpath`,
  `manpath` and the other tied arrays). Use `f` or `file`.
- When a verification loop reports every item as a mismatch, first check that
  the command producing the comparison ran at all (do not discard its stderr).

## Syntax & exit-status pitfalls

### trap handlers run outside function scope

**Symptom:** A cleanup trap handler referenced `local` variables and died with
unbound-variable errors under `set -u` (the same trap was hit three times).

**How to apply:**
- Declare every variable a trap handler touches as global.
- Under `set -e`, a non-zero command before the trap kills the script — protect
  with `|| true`.
- Trap `INT TERM`, not just `EXIT`.

### Never inline `$(...)` in the pattern of `${var//pattern/replacement}`

**Symptom:** A substitution loop resolving `$(VAR)` references **silently** did
nothing. No error, so the cause stayed invisible until a test was written.

```bash
s='$(OUT)'; val='dist/tool'
echo "${s//\$(OUT)/$val}"               # => $(OUT)     not replaced (no error either)
pat='$(OUT)'; echo "${s//"$pat"/$val}"  # => dist/tool  correct
```

**How to apply:** For placeholder substitution in bash, put the pattern in a
variable and write `${s//"$pat"/$rep}`. Suspect any existing inline form. Never
"simplify" it back inline (leave a prohibition comment in the code).

### `|| true` at the end of an `&&` chain forgives the whole chain, not the last command

**Symptom:** A release check was written like this:

```sh
unzip -q "$zip" -d "$tmp" && "$tmp/$bin" --version && spctl -a "$tmp/$bin" | head -2 || true
```

The `|| true` was written for the informational `spctl` probe. But a zip that did not unpack, or
a binary that did not run, still ended with the check printing OK.

**Why:** `A && B && C || true` parses as `(A && B && C) || true`. `||` takes the whole preceding
list as its left operand, not the command immediately before it — so a `|| true` written to
excuse one command swallows every mandatory gate in front of it.

**How to apply:** Put a command whose failure is acceptable in its **own statement**. Gate each
mandatory step separately with its own message: `|| { echo …; exit 1; }`. A pipeline ending in
`head` has the same shape — the exit status is `head`'s — and is not a reason to add `|| true`.

### `cmd | grep -q` under `set -o pipefail` fails on a match

**Symptom:** A release-verification script checked the signature of a downloaded binary:

```sh
set -o pipefail
codesign -dvv "$bin" 2>&1 | grep -q '^Authority=Developer ID Application' || { echo "FAIL: not Developer ID signed"; rc=1; }
```

The line before it — the same command without `-q` — had just printed
`Authority=Developer ID Application: …`. The gate still reported FAIL, twice, on an asset that
was correctly signed.

**Why:** `grep -q` exits at the first match. If the producer still has output to write, its next
write hits a closed pipe and it dies with SIGPIPE (status 141). Under `pipefail` the pipeline's
status is the rightmost non-zero one, so a *successful* match becomes a failure whenever the
producer's output is longer than the matched line. Without `-q`, grep reads to the end and the
producer finishes normally, which is why the neighbouring line looked fine. The behaviour is
racy: a short output may fit in the pipe buffer and pass.

**How to apply:** Capture the producer's output once into a variable and grep that —
`info=$(codesign -dvv "$bin" 2>&1); printf '%s\n' "$info" | grep -q …` — or use a form that
reads everything (`grep -c … >/dev/null`). The usual random-token idiom is the same trap:
`LC_ALL=C tr -dc 'a-z0-9' </dev/urandom | head -c 24` ends with `head` closing the pipe and
`tr` dying with 141, and under `set -euo pipefail` the script aborts at that line (spice-client's
live peer gate, 2026-09-18, before its first `podman run`, with this very section already in
the knowledge base). `openssl rand -hex 16` reads exactly what it needs. Never put `pipefail`, a chatty producer and an
early-exiting consumer (`grep -q`, `head`, `read`) on one pipeline whose status is a gate. When
a gate reports a failure that the same evidence, printed a line earlier, contradicts, suspect
the plumbing before the asset — then fix the check and re-run it for a machine verdict instead
of reasoning the FAIL away.

### `$?` after an `if` statement is the statement's own status, not the condition's

**Symptom:** A helper classified failures and retried one of them, passing every other
failure back with its original status:

```sh
retry_on_port_collision() {
    while true; do
        if error="$("$@" 2>&1)"; then return 0; fi
        status=$?                       # wrong
        case "$error" in
            *"address already in use"*) sleep 1 ;;
            *) echo "$error" >&2; return "$status" ;;
        esac
    done
}
```

The unit test for the pass-through path failed: the command exited 125 and the function
returned 0. `error` held the right stderr and `case` took the right branch. Only the
status was lost.

**Why:** `if` is a compound command with a status of its own. When the condition is
false and there is no `else` or `elif`, the `if` statement completes with **0**. Reading
`$?` after `fi` reads that, not the condition. This is POSIX behaviour, identical across
shells. It fails in the forgiving direction, so it shows up as the error path silently
reporting success — the hardest shape to notice.

**How to apply:** Read the condition's status **inside** a branch. Immediately after
entering `else`, `$?` is the status of the condition's last command:

```sh
if error="$("$@" 2>&1)"; then
    return 0
else
    status=$?
fi
```

Writing `cmd && return 0` and reading `$?` next does not work under `set -e`: a failing
left operand makes the whole `&&` list fail and the shell exits there. Condition context
is exempt from `set -e`, which makes `if`/`else` the only form that is safe to write.
The same trap sits after `while`, `until` and `case`. Whenever you want to keep a
condition's status, keep it inside the branch.

### `! grep -q` reads a grep error as "no match" — pass a pattern that starts with `-` through `-e`

**Symptom:** A test checked that no trace of the old form was left in a converted file:
`! grep -qF '--version && \' file`. The test also passed when the conversion rewrote nothing.

**Why:** The pattern starts with `-`, so grep reads it as an **option**. It rejects the unknown
option, prints its usage and exits 2. grep's status has three values (0 match, 1 no match,
2 error). `!` folds them into two and turns 2 into true, as if nothing had matched. A negated
check falls toward passing whenever the check itself did not run.

**How to apply:**
- Always pass the pattern with `-e` (`grep -qF -e "$pat" file`), both for patterns that start
  with `-` and for patterns that come from a variable.
- To check that something is absent, don't stop at `!`. Require 1 explicitly:
  `rc=0; grep -qF -e "$pat" file || rc=$?; [ "$rc" -eq 1 ]`. A 2 then fails, and the form is
  safe under `set -e`.
- Break a negated check on purpose once and watch it fail. Here the only sign was grep's usage
  text mixed into the test output. Anyone reading only the pass/fail count saw a pass.

## Operational scripts & checks

### An operational script must not infer its root from $PWD — and a skipped check must never summarize green

**Symptom:** an org-wide health-check script defaulted its target root to
`$(pwd)`. Run by an agent whose shell had silently persisted in another
repository's directory, every repo came back "not found locally" — as a
warning — and the run still printed **"Result: all checks passed." with
exit 0, having checked nothing**. The wrong-cwd invocation was not a
one-off: an agent environment's working directory persists invisibly
between shell calls and drifts away from what the operator believes.

**Why:** two defects compounding. (1) The script could derive its root
from its own location (`BASH_SOURCE`) but delegated it to the caller's
cwd — the least trustworthy input deciding the most important question.
(2) Missing repositories were warnings, not counted failures — a
fail-open skip that made unexamined targets look like passing ones.
Either alone is survivable (with only the first, an INCOMPLETE verdict
surfaces the mistake; with only the second, the right root is used);
composed, they manufacture a green result out of zero checks.

**How to apply:**
- A script that lives inside the tree it examines derives its root
  **relative to `BASH_SOURCE`** (`SCRIPT_DIR/../..`), keeping an explicit
  argument as the override. A `$PWD` default is an unverified assumption
  that the caller stands in the right place.
- A checking script **separates skips from passes**: targets it could not
  find or read are counted, the summary says "INCOMPLETE — N not
  checked", and the exit status is non-zero. Green means "every target
  examined, every check passed" and nothing less — a check must never
  claim more than it verified.
- The operator-side twin habit: prefix agent shell calls with
  `cd /absolute/path &&`. But discipline slips somewhere eventually,
  which is why the script-side mechanism is the real wall.

### Tell "the input could not be fetched" apart from an empty answer

**Symptom:** While speeding up an organization-wide health check, three fail-opens of the same
shape turned up.

- The tap currency check read each repository's latest release with
  `$(gh release view … 2>/dev/null || true)` and skipped an empty answer as "no visible release,
  so no drift". Run with gh unable to authenticate, it skipped all 92 entries and printed
  `[OK] 92 entr(ies) point at their latest release` and "all checks passed".
- A failed fetch was silenced with `2>/dev/null`. With one repository's fetch made to fail, the
  check compared against the stale `origin/main` of the last fetch that worked and printed
  `[OK] up to date`.
- The organization's repository list came from `gh repo list --limit 300`. gh stops at the limit
  without a word, and a repository cut off the end reads as unreleased and unarchived.

On top of that, the passing line counted entries it had not compared (it said 92; it compared 91).

**Why:** `$(cmd 2>/dev/null || true)` folds "failed" into "empty", and empty is also a legitimate
answer (no release, no drift), so the failure takes the passing path. A stale ref has the same
shape: the input that could not be fetched survives as a plausible "value from last time". The
previous entry closed the case where a target is not found; a target that exists but whose input
cannot be fetched is a different path.

**How to apply:**
- Judge an external input once, where it is fetched. Absent command, failed call, empty result,
  or a result exactly as long as its limit (possibly truncated) makes it unusable; empty it so
  nothing can read part of it.
- Report an unusable input once, as NOT checked, and count it as INCOMPLETE. A consuming check
  never prints a passing line without its input.
- A passing line that states a count counts only what was actually compared; say separately what
  was not.
- Record failures of a preparatory step such as a fetch, and report that target's comparison as
  NOT checked. Never compare against a stale ref.
- Verify before and after the fix by injecting the fault into the real target. gh fails with an
  invalid token (a bogus `GH_TOKEN`). To fail one repository's fetch only, point that one URL at
  an unreachable proxy (`GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.<repo-url>.proxy
  GIT_CONFIG_VALUE_0=http://127.0.0.1:9`); neither the repository nor any config file is touched.
- "The output is the same as before" does not prove a rebuilt check equivalent when the check
  prints its passing line even without input: it prints the same line when it compares nothing.
  Compare the old and new answers item by item.

### A check that reads files one at a time silently skips the ones it could not read — bash 3.2's descriptors, awk's locale, git's path quoting

**Symptom:** The org-wide health check's "do document links resolve" check read each tracked `.md`/`.toml`
through `while … done < <(awk … "$file")`. On a TOML decoder's repository (it carries a conformance suite under
testdata, 758 tracked documents in all) it printed the following, and the check still passed
(2026-11-27, measured with macOS's `/bin/bash` 3.2.57 and `/usr/bin/awk` 20200816).

```
awk: towc: multibyte conversion failure on: '…'
check-org.sh: redirection error: cannot duplicate fd: Too many open files
```

Writing the tests turned up a third case: awk could not open a document with a Japanese name, so it was skipped as well.

**Why:** In all three, "this document could not be read" looks the same as "this document has no links".

- **bash 3.2 does not close a process substitution `< <(…)` opened inside a function until the function
  returns.** One stays open per file: 94 were open at the 100th file, and 6 again once the function returned.
  The same loop outside a function does not grow (all measured). With `ulimit -n 256`, reading 300 files fails
  at the limit, and no document after that point is read. The inner loop simply gets no input, so nothing is
  reported. (They are also closed when that shell starts an external command. The next entry covers the corruption
  at descriptor 256, which happens even with room under the limit.)
- **macOS awk under a UTF-8 locale stops reading a file at its first invalid byte** (the `towc` error). The
  conformance suite's invalid-encoding cases are exactly such files, so a link after the bad byte is never seen.
- **git escapes a path containing non-ASCII characters by default** (`core.quotePath`, as git documents). No
  file is named `"docs/ja/\346\226\207…"`, so it fails to open and is skipped.

**How to apply:**
- Do not open `< <(…)` inside a per-file loop. Use one process that reads every file in one pass (with awk:
  take the list on stdin, open each with `getline line < f`, and close it with `close(f)`). If the loop needs
  input, feed it a here-document: one redirection, closed when the loop ends.
- When the patterns are ASCII only, run awk under `LC_ALL=C`. Reading bytes changes no result, and an invalid
  byte no longer stops it.
- Take path lists from git with `git -c core.quotePath=false ls-files`.
- Report a file that could not be opened by name instead of taking it as having no links (awk's `getline`
  returns -1 on failure).
- Build each test in the shape of the real failure, and confirm it fails on the old code. Reproduce a
  failure that depends on file count by setting the limit inside the test — `( ulimit -n 256; check … )` —
  instead of relying on the limit of whichever shell runs it.

### bash 3.2 corrupts its heap when a `< <(…)` inside a function lands on descriptor 256 — later children die silently, and a check reads that as "nothing found"

**Symptom:** The org-wide health check sometimes printed `Trace/BPT trap: 5` or `Bus error: 10` near its end and
counted a check that should pass as one failure (investigated 2026-12-16 with `/bin/bash` 3.2.57 on macOS 27.2.1).
Nothing was wrong with the line that died. The damage came from the check before it: a function looping over
about 125 repositories opened two `< <(…)` for each in the loop body, and held 265 descriptors at the end.

The crash is the lesser problem; the worse case is when nobody sees it. With a violation placed in the last
repository, the same check printed `[OK]` in 9 of 46 runs, with nothing on stderr.

**Why:**
- **Descriptors pile up.** A `< <(…)` inside a function stays open until the function returns or that shell starts
  an external command. When the loop body is builtins only, every iteration adds to the pile. A `$(…)` in between
  does not release them (measured).
- **Descriptor 256 exactly overruns a table.** bash marks its open descriptors in a 256-byte table and grows it only
  when the number is **greater than** the size. At 256 it does not grow, and writes the 257th byte (the direction of
  the comparison was confirmed in the machine code of `/bin/bash`). Unlike "Too many open files" at the limit, this
  happens however large `ulimit -n` is, and prints nothing at that moment.
- **Most children the damaged shell starts then die.** A death inside `$(…)` or `< <(…)` prints nothing, and a
  process substitution has no exit status to look at. Empty output looks the same as "no match".
- Whether it dies depends on the heap layout, so it looks intermittent. A small script unrelated to the check, tried
  over 49 layouts, broke in none with 200 or 240 substitutions and in 41 with each of 251, 252, 260 and 300. Occupying only
  descriptor 256 with another file beforehand gave 0; the control, occupying 900 instead, gave 41.

**How to apply:**
- In a script that runs under macOS's `/bin/bash`, do not use `< <(…)` in a loop whose count can grow. Capture the
  output, look at the status, then read it from a here-string.

  ```sh
  lines=$(list_items) || { echo "NOT checked: list_items exited $?" >&2; exit 1; }
  while IFS= read -r line; do
    [ -n "$line" ] || continue   # empty output still gives one iteration
    …
  done <<< "$lines"
  ```

  A variable cannot hold NUL. Pass output such as `git ls-files -z` through `tr '\0' '\n'` (names containing a newline
  are then not supported).
- For a command where 1 means "no match", such as `grep`, separate status 1 from death by a signal (a value above
  128). Count the latter as neither pass nor fail, and report it as NOT checked.
- Once a child of a shell has died of a signal, do not trust that shell's later verdicts. Stop there and say which
  check was in progress.
- Hold the ban with tests: one that the script contains no `< <(`, and one that puts a violation at the end of more
  than 256 inputs and confirms it is reported.
- Before suspecting the line that died, look at what had piled up before it: where the damage is done and where it
  shows are different places. When counting an intermittent failure, do not count only one name for the death
  (counting `BPT trap` alone missed `Bus error`).

### Do not pick "the artifact just built" with `ls <glob> | tail -1` — version strings do not sort by age

**Symptom:** To check a rebuilt zip, a script used `Z=$(ls dist/<name>-v*-darwin-arm64.zip | tail -1)`. `dist/` held
the previous `<name>-v0.1.1-darwin-arm64.zip` and the new `<name>-v0.1.1-2-gbcb4938-darwin-arm64.zip`, and `-2-g…`
sorts before `-darwin…` (`2` < `d`). `tail -1` picked the old zip, and the check reported the fix as not working. The
script printed the path, which is how it was caught (2026-09-27, measured).

**Why:** `git describe` versions (`v0.1.1`, `v0.1.1-2-g<hash>`, `v0.1.1-dirty`) do not sort lexically in build order.
`ls -t` (by mtime) is not reliable either once files are copied or unpacked.

**How to apply:**
- Name the artifact from the same version the build used (have the Makefile print `$(VERSION)`, or take the path the
  build printed).
- Always print the path of the file a check examined. When a result is unexpected, first suspect the wrong file.

### xargs implementations differ on empty input — combined with `git -C ""`, the work runs where the caller is

**Symptom:** A list of repositories was piped to `xargs -0 -n 1 -P 8 sh -c 'git -C "$1" fetch …' _`
to fetch them in parallel. Checking what happens when the list holds an empty line, or is empty,
gave different answers per xargs implementation.

**Why:** GNU xargs runs the command once, with no argument, even when its input is empty
(documented; `-r` stops it). macOS xargs does not, and drops empty items under `-0` (measured). And
`git -C ""` leaves the current directory as it is, as documented, so an empty argument fetches in
the caller's repository. Tried on macOS, that path never happens.

**How to apply:**
- Refuse an empty argument in what xargs calls (`[ -n "$1" ] || exit 0`); that works under any
  xargs.
- The guard cannot be tested through xargs, because macOS xargs never hands it an empty argument.
  Keep the called code in a variable and call `sh -c "$worker" _ ""` and `sh -c "$worker" _`
  directly: reproduce what GNU xargs can pass without going through the local xargs.
- Check that removing the guard fails the test. The first test, written through xargs, still passed
  on macOS with the guard removed.

### An app started with `open` runs from `/` — a relative path in its arguments reads nothing

**Symptom:** A relative path passed to an `.app` with
`open -W ... MyApp.app --args draw dist/payload.bin` could not be read, and the
app "sent" an empty payload (4 times).

**Why:** `open` launches through LaunchServices; the app's working directory is
`/`, not the calling shell's.

**How to apply:**
- Make paths absolute in the caller before passing them with `--args`
  (`"$(cd "$(dirname "$f")" && pwd)/$(basename "$f")"`).
- In the app, stop with an error when what it read is empty instead of carrying on.

## git pitfalls

### `git add` given a path already removed with `git rm` stages nothing at all

**Symptom:** A bulk-commit script staged a deletion with `git rm`, then ran `git add Makefile <new file> <removed file>`.
It exited with `fatal: pathspec '<removed file>' did not match any files` (exit 128) and **staged none of the other
paths either**; `git add -A -- …` behaved the same (git 2.54.0, 2026-09-27, measured). A guard that checked for
unstaged changes before committing stopped all 19 repositories, so no partial commit was made.

**Why:** `git add` fails as a whole when any pathspec matches nothing (a path absent from both the work tree and the
index's remaining entries matches nothing).

**How to apply:**
- Stage deletions with `git rm`, and pass `git add` only paths that exist (a directory also works).
- In a bulk-commit script, check right before committing that no unstaged or untracked change is left, and skip and
  report the repository if one is. That catches a failed `git add` even when its error is missed.

### `git rev-parse` prints a missing ref's name to stdout — read refs with `--verify --quiet`

**Symptom:** A submodule-pointer check read
`latest=$(git -C "$sub" rev-parse origin/main 2>/dev/null || echo unknown)` and had a branch that
warned "could not fetch" on `unknown`. That branch never ran. Without `origin/main`, `latest` held
two lines, `origin/main` and `unknown`, and the check failed "out of sync", showing those two lines
as the latest commit. Another check in the same script read
`remote=$(git rev-parse origin/main 2>/dev/null || git rev-parse origin/master 2>/dev/null)`; with
neither ref present, `set -e` ended the whole script on the spot, before its summary line.

**Why:** Without `--verify`, `git rev-parse` writes an argument it cannot resolve to stdout as is,
reports the error on stderr, and exits 128. `2>/dev/null` removes only the error; the name lands in
`$(...)`. The status of an assignment `x=$(…)` is the status of the command substitution, so when
the right side of `||` fails too, `set -e` fires.

**How to apply:**
- Read a ref's value with `git rev-parse --verify --quiet "$ref^{commit}"`: nothing on stdout, and
  status 1, when it does not exist.
- Close the assignment so it cannot fail (try the candidates in order inside a function, then
  `return 0`), and have the caller handle empty as "no such ref" explicitly.
- A branch on a fallback value such as `|| echo unknown` assumes the left side prints nothing when
  it fails. Measure that assumption once, in a repository without the ref.

### Applying part of a zero-context patch with `git apply --cached --unidiff-zero` puts a pure-insertion hunk on another line — build the intermediate content and place it in the index

**Symptom:** To split the changes of one file across several commits, hunks of `git diff -U0` were chosen and only those applied to the index with `git apply --cached --unidiff-zero`. A hunk that only adds lines landed on a line other than the one intended. There was no error; it was noticed by reading the diff after the commit (2026-12, git 2.54, measured once).

**Why (inferred):** A hunk with zero lines of context is placed by its line number alone, and a hunk that only adds lines has no removed line to match either. Leaving out an earlier hunk shifts the later hunks' line numbers by as many lines as that hunk would have moved, and git has nothing to correct the shift by, so the hunk lands shifted. The cause was not confirmed in the code.

**How to apply:**
- Before splitting, save the file in its final form outside the working tree.
- Instead of choosing hunks, build "the content of the file as of that commit" (the base content with only that commit's replacements applied). Make it an object with `git hash-object -w <file>`, place it in the index with `git update-index --cacheinfo 100644,<blob>,<path>`, and commit. The working tree stays in its final form throughout.
- After all the commits, compare `git show HEAD:<path>` with the saved final form using `cmp`. Read the diff of each intermediate commit by eye.
- Whether the intermediate content compiles or passes its tests is not checked by this. To check it, take that content out into another working tree and run it there.
