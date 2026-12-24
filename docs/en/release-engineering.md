# Release Engineering

## Signing & notarization

### darwin binaries can be notarized even for tar.gz distributions (temp-zip pattern)

**Symptom:** Apple's notary service (`xcrun notarytool submit`) only accepts
zip / dmg / pkg containers — tar.gz cannot be submitted directly.

**Why it works:** The notary ticket is stored on Apple's servers **keyed by the
binary's CDHash** (a hash of the content). Whatever the final distribution format,
macOS looks up the ticket by CDHash at launch time.

**How to apply:** Insert "zip to a temp file → submit → discard the zip" before
packaging.

```make
dist-darwin: cross-build-darwin
	@for arch in arm64 amd64; do \
		cp dist/$(BINARY)-darwin-$$arch /tmp/$(BINARY) && \
		(cd /tmp && zip -j /tmp/$(BINARY)-notary.zip $(BINARY)) && \
		scripts/notarize-darwin.sh /tmp/$(BINARY)-notary.zip "$(NOTARY_PROFILE)"; \
		rc=$$?; \
		rm -f /tmp/$(BINARY) /tmp/$(BINARY)-notary.zip; \
		test $$rc -eq 0; \
	done
	# Packaging (tar.gz / .deb / .rpm) needs no changes — the binary is already notarized
```

- `rm -f` cleans temp files even on notarization failure; `test $$rc -eq 0`
  propagates the failure.
- The ticket is CDHash-keyed, so renaming the file or rebuilding the zip after
  submission is fine.

### notarytool 403 "required agreement missing/expired" is an agreement issue, not key expiry

**Symptom:** Previously working notarization suddenly fails across the board, and
the wrapper script reports "Keychain profile not found".

**Why:** The script pre-probed with `notarytool history` and inferred the failure
reason from the **exit code alone**. Running
`xcrun notarytool history --keychain-profile <profile>` directly revealed
`403 A required agreement is missing or has expired` — the Apple Developer Program
license agreement had been updated and the Account Holder had not yet accepted it.
Keys and profiles were perfectly valid.

**How to apply:**
- Never trust the wrapper's diagnosis; run `notarytool history` directly to see
  the real error.
- On `403 ... agreement ...`, accept the updated agreement at
  developer.apple.com/account (also check App Store Connect Agreements). It takes
  effect within minutes; no key re-registration needed.
- Fix wrappers to capture and **always display the probe's actual error**, and to
  point at agreement re-acceptance when 403/agreement is detected — a helpful
  misdiagnosis is worse than none.
- The `notarytool history` pre-probe is flaky (it can falsely fail for one arch
  right after succeeding for another). If the script path fails, bypass it with
  `notarytool submit --wait` directly.
- notarytool keychain profiles are **machine-local** (stored in the
  data-protection keychain — see the screen-lock entry below). They do not sync
  to other machines; each build machine needs its own `store-credentials`.

### notarytool credentials are unreadable while the screen is locked (they look deleted)

**Symptom:** Notarization that had just succeeded 8 times in a row on the same
machine and profile started failing uniformly with
`Error: No Keychain password item found for profile: <name>` partway through an
unattended run (2026-08, during a 10-app GUI release batch). It looks like a
deleted profile or a corrupted keychain — but the screen had simply locked.
The moment it was unlocked, everything worked again with no re-registration.

**Why:** `notarytool store-credentials` stores the credential in the
**data-protection keychain** (invisible to the legacy
`security find-generic-password` **even while unlocked** — which is what makes
"it was deleted" such an easy misdiagnosis). Data-protection keychain items
become unreadable while the console is locked, so a locked screen makes
notarytool report the item as missing. `security show-keychain-info
login.keychain-db` answering normally adds to the misdirection (login.keychain-db
is not involved).

**How to apply:**
- On this error, first check `ioreg -n Root -d1 | grep IOConsoleLocked` — if
  `Yes`, the credential is fine and **unlocking the screen is the whole fix**.
  No profile re-creation needed.
- Unattended releases (parallel agents, long batches) should either hold off
  screen lock until notarization is done, or be designed to resume the stopped
  portion later (resuming from a pushed tag with no GitHub release yet does not
  reuse a version).
- Never re-run `store-credentials` before checking the lock state — it is a
  needless API-key operation and teaches the wrong root cause.

### Binaries under cloud-synced folders can get SIGKILLed (provenance xattr)

**Symptom:** Copying a Go binary into `~/bin` under a Dropbox-synced folder makes
it die instantly with `zsh: killed` (SIGKILL). The same binary runs fine from
`dist/` (outside the synced tree).

**Why:** Dropbox's FileProvider extension attaches `com.apple.provenance` and
related xattrs the moment a file lands in its sync folder — **even for a local
`cp` on the same machine**. `com.apple.provenance` is system-protected and cannot
be removed with `xattr -d`. Gatekeeper SIGKILLs the combination of a weak
(ad-hoc / linker-signed) signature plus provenance. The behavior was tightened in
a macOS minor update, breaking a setup that used to work.

**How to apply:**
- Re-sign after placement: `codesign --force --sign - <binary>` makes it pass
  (provenance remains, but the signature is now "signed by this machine now").
  Each synced machine must re-sign — signatures don't propagate through sync.
- `cp` creates a new inode at the destination (fresh xattrs); Finder "move" on
  the same volume is a rename (inode preserved) and doesn't trigger it. `ditto`
  also works. Avoid bare `cp`.
- `spctl --add` is deprecated on current macOS ("This operation is no longer
  supported").
- **This is an environment/placement problem, not a code bug.** When a child
  process dies instantly (`read response: EOF` / `broken pipe`), first check the
  binary's exit code (137 = SIGKILL) and whether it lives under a synced folder.
- Don't add a personal-environment `install:` target (hardcoded `~/bin` cp +
  codesign) to project Makefiles. Projects end at `make build` → `dist/`;
  personal placement belongs in personal dotfiles.

### GUI .app signing is a separate pipeline from CLI

**Symptom:** CLI signing/notarization scripts assume a single Mach-O and cannot be
reused for .app bundles.

**Key points** (canonical procedure: CONVENTIONS.md §Code Signing → GUI app signing):
- **WebView-based apps (Wails / Tauri) need two entitlements at minimum**:
  `com.apple.security.cs.allow-jit` +
  `com.apple.security.cs.allow-unsigned-executable-memory`. Without them the
  Hardened Runtime kills WKWebView's JS and the frontend goes **silently blank**.
- **Native Swift / AppKit apps need no JIT entitlements** — Hardened Runtime
  alone works. HTTP to localhost is handled via `NSAppTransportSecurity` in
  Info.plist, no entitlement needed.
- **Never `cp -r`; use `ditto`**: bundle signatures live in xattrs. `cp -r` drops
  them and the app dies at launch with "Code Signature Invalid". Distribution
  zips are built with `ditto -c -k --keepParent`.
- **Signing order:** build → deep sign (`--force --deep --options runtime
  --timestamp --entitlements`) → ditto → notarize (wrap the .app in a temp zip
  for submission) → `stapler staple`. Bundle formats can be stapled, so offline
  first launch shows no dialog. Bare CLI Mach-Os cannot be stapled (online check
  applies).
- **Tauri signs inside `tauri build`** via the `APPLE_SIGNING_IDENTITY` env var.
  Tauri's built-in notarization wants its own env credentials and cannot use
  notarytool keychain profiles — leave it disabled and run xcrun notarytool
  yourself. DMG filenames use Rust triplet arch (`aarch64`), not `uname -m`
  (`arm64`). Making `package` depend on `build` re-builds and strips the staple.
- Swift Package Manager GUIs assemble the `.app` bundle structure
  (`Contents/MacOS/` etc.) manually in the Makefile, then codesign last.

### `ditto -c -k` stores extended attributes as `._` entries — unpacked with `unzip`, they break an `.app`'s seal

**Symptom:** GUI release zips were made with `/usr/bin/ditto -c -k --keepParent X.app X.zip`. 18 of the 19 published
ones carried 9 to 21 `._*` entries — `._CodeResources`, `._Info.plist`, `._AppIcon.icns` and so on, holding extended
attributes such as `com.apple.provenance`. Unpacked with command-line `/usr/bin/unzip`, they land inside the `.app` as
files, and both `codesign --verify --deep --strict` and `spctl --assess` failed with "a sealed resource is missing or
invalid". Finder, `ditto -x -k` and Homebrew merge `._` entries back into attributes, so nothing showed there. The
signing, notarization, staple and Gatekeeper checks (run on a `ditto -x -k` copy) all passed, and nobody noticed
(2026-09-27, macOS 27.0, measured).

**Why:** ditto writes extended attributes and resource forks into the zip as AppleDouble (`._`) entries by default
(`--norsrc` and `--noextattr` in `man ditto`). An `.app`'s seal is files, not attributes (`_CodeSignature/`, the
stapled ticket, the signature inside each Mach-O), so the entries are useless — and under `unzip` they become files
inside the sealed bundle.

**How to apply:**
- Make release zips with `/usr/bin/ditto --norsrc --noextattr -c -k --keepParent X.app X.zip`. All 19 apps were
  re-zipped this way, unpacked with a plain `unzip`, and kept `codesign --verify --deep --strict`, `stapler validate`
  and `source=Notarized Developer ID` (measured; one of them end to end from notarization).
- "Bundle signatures are stored in extended attributes" does not hold for an `.app`. This organization's conventions
  said so, and it was the reason they recommended `ditto -c -k`.
- Have the release gate check that the published zip has no `._*` and nothing under `__MACOSX/` (here:
  `verify-app-zip.sh`, and check-org check 19 for the line that makes the zip). A gate that only unpacks with
  `ditto -x -k` cannot see this defect.
- Linux tarballs have the same class of problem (`COPYFILE_DISABLE=1` and `--no-xattrs`; see build-and-packaging).
  CLI zips made with Info-ZIP `zip` had no `._` entries in all 8 sampled.

### A SwiftPM release build keeps the builder's absolute paths — and `strings` does not show them

**Symptom:** an executable built with `swift build -c release` held the absolute paths of its intermediates (`.o` files
and others). The name of the home directory, that is the builder's account name, ends up in the shipped file. One app
had `/Users/` in 47 places and 23 `OSO` lines in `nm -ap` (Swift 6.4.4, macOS 27.3.1, measured).

**Why:** the linker writes where each `.o` was into the symbol table, for the debugger (the `OSO` lines, measured).
Signing and notarization do not look at it. `strings -a` on the same file printed none of them, so it looked clean
(measured).

**How to apply:**
- Run `strip -S` on a release executable after copying it into the `.app` and **before signing**. Afterwards both counts
  were 0 and notarization passed (measured). Stripping after signing would change the content and break the signature
  (inferred).
- Check the shipped file itself, with `LC_ALL=C grep -a -c '/Users/' <executable>` or `nm -ap <executable> | grep OSO`.
  Do not take zero hits from `strings` as evidence.
- Keep the build from before `strip -S`: it is needed to read a crash report (inferred).

### Re-signing a dist/ binary kills daemons running from it

**Symptom:** `make build` overwrote and re-signed `dist/<binary>`, and the
resident daemon launched from that binary was killed by macOS — data recording
silently stopped for over 30 minutes.

**Why:** macOS kills a running process when its binary's code signature changes.
Without a LaunchAgent registration, `KeepAlive` cannot restart it either.

**How to apply:**
- Launch resident daemons from the **.app-bundled path**
  (`Contents/Resources/<binary>`), not from `dist/`. It is unaffected by
  `make build` and recovers via the LaunchAgent's `KeepAlive`.
- Around any build work, check the daemon's status (last-sample time). A long gap
  may be your own build's doing.

### A CLI signed with the Hardened Runtime does not pass `DYLD_*` to its children

**Symptom:** a command started through timeout, signed with Developer ID and the Hardened Runtime, lost
`DYLD_LIBRARY_PATH` from its environment (other variables arrived; measured on macOS 27). macOS's own
`/usr/bin/env`, `nice` and `nohup` did not pass `DYLD_*` either (measured).

**Why:** macOS removes `DYLD_*` from the environment of a restricted process (Hardened Runtime, SIP-protected), and
children inherit that environment (behaviour measured; no primary source for the mechanism yet). The entitlement
`com.apple.security.cs.allow-dyld-environment-variables` lets them through, but also lets `DYLD_INSERT_LIBRARIES`
into the process itself.

**How to apply:**
- A signed CLI that starts children (a wrapper, a supervisor) documents in its README limits that `DYLD_*` does not
  reach them.
- Decide on the entitlement against the wider injection surface it opens (timeout does without it, behaving like
  macOS's own wrappers).
- Check environment-passing behaviour on the shipped (signed) build.

## Verifying what is shipped

### A fail-open step plus a verifier that only displays = a defective release with green checks

**Symptom:** The notarize script deliberately fails open (warn and exit
0 un-notarised) so contributors without credentials can still build.
The day Apple's updated developer agreement broke the profile probe,
the release went straight through and **an un-notarised zip shipped
with every check green**. The verifier *displayed* the Gatekeeper
verdict — but as `spctl … | head -2`, so only the pipeline tail's exit
status counted and a `rejected` could never stop the chain. On top of
that, the release operator compressed step output with `tail -1`,
which also hid the displayed rejection. The accident needed all three
failures stacked.

**How to apply:**
1. **Any step allowed to fail open needs a deterministic gate
   downstream.** Write a success marker (`<zip>.notarized`, touched
   only after confirming `status: Accepted`) and make the verifier
   require it. Gate on local determinism, not an online lookup (spctl's
   ticket check lags fresh submissions).
2. **`cmd | head` / `cmd | tail` return the pipe tail's exit status** —
   never put the command you are gating on inside a pipe. Separate the
   display path from the verdict path.
3. **If you compress a release step's output, grep for the success
   token.** `tail -1` relies on the last line happening to be the
   success message; on failure a hint line lands last and reads like
   success. `grep Accepted` is empty exactly when it failed.
4. **Exercise the gate in both directions**: it passes with the marker
   and fails without it. A one-direction check cannot detect a gate
   that never fires.
5. Notarising a zip does not change its bytes (bare CLI distributables
   cannot be stapled). Re-submitting the identical zip after the fact
   heals an already-published asset — the sha and the download stay
   valid. Worth remembering when deciding whether a re-upload is
   needed.
6. **Rolled out everywhere, 2026-08 (15 GUI + 60 CLI repos).** Both
   canonical notarize scripts write the marker (and rm any previous
   marker at startup, so a rebuilt artifact never sits next to a stale
   verdict), and each repo's `make verify-release` double-gates. The
   second gate differs by distribution form: **GUI uses an offline
   `stapler validate`** (stapled bundles need no online lookup);
   **CLI uses an `-nt` freshness test** (bare zips cannot be stapled,
   so the marker must be newer than the zip — a zip rebuilt after its
   marker fails until re-notarized). check-org check10 byte-compares
   the vendored copies against the canonical to catch drift (including
   slack-router's build-tools/ layout).
7. **The marker gate does not cover the recipe that follows it.** In
   repos whose `verify-release` was written before the template's, the
   last block chained `unzip && binary --version && spctl | head -2`
   and ended the single statement in `|| true` — so the escape applied
   to the unzip and the `--version` too, and a zip that did not unpack
   passed. Judge each step on its own (`if ! …; then rc=1; elif …`),
   end the block with `exit $rc`, and allow `|| true` on the
   informational spctl line only. Also require the packaged binary's
   `--version` to **contain the tag**: a zip left over from another tag
   clears both notarization gates and is caught only here. Prove it by
   control — with a fresh marker, an empty file named as the release
   zip must exit non-zero. check-org's check10 compares the *vendored
   scripts*, not the Makefile recipe, so this class has to be fixed per
   repo, at the latest as the first step of that repo's next release.
8. **That control needs a control of its own.** The single empty-file
   state in 7 shows only that the gate refuses *something*. What the old
   form actually misses comes out only from **six states (no marker /
   good / another tag / does not unpack / does not run / stale marker)
   run against both the old and the new recipe**. Measured on
   voice-scribe, the old form passed **three of the six at exit 0**:
   another tag, does not unpack, does not run. A stand-in shell script
   plays the packaged binary, so no build is needed.
   **The trap:** the first run reported exit 2 for all six states under
   both recipes — it looked like a working comparison and compared
   nothing. Creating the zip and its marker back to back gives them the
   same mtime, `-nt` is false, and **every state dies at the second gate
   before reaching the block under test**. The tell is that **a state
   that must pass (good) is failing** — always include the success row
   and confirm it is green before believing the table. Fix it by setting
   mtimes explicitly (backdate the zip with `touch -t`, then touch the
   marker), not by sleeping.


Lessons on macOS signing/notarization, release archives, and Homebrew tap
distribution. Each entry follows **symptom → why → how to apply**, extracted from
incidents on real projects. Prescriptive rules live in
[CONVENTIONS.md](https://github.com/nlink-jp/.github/blob/main/CONVENTIONS.md)
(§Release Archive Standard, §Code Signing and Notarization); this document covers
the "why" behind them and the traps that don't fit into rules.

---

### Verify release archives by downloading the published assets

**Symptom:** Build logs and local dist can look right while the published asset is
wrong. An org-wide audit (52 repos / 171 archives) caught a zip missing
README/LICENSE.

**How to apply:**
- `gh release download` the **published** assets and inspect: canonical binary
  name / `file` arch match / README.md + LICENSE bundled / darwin signature.
- **Extract .app zips with `ditto -x -k`, never `unzip`** — unzip breaks
  symlinks/xattrs and `codesign --verify --deep` then *falsely* fails with
  "a sealed resource is missing or invalid" (the original zip is fine).
- **`spctl -a -t exec` rejects bare CLI Mach-Os by design** ("the code is valid
  but does not seem to be an app") — regardless of notarization. Verify CLIs with
  `codesign --verify --strict` + `Authority=Developer ID Application` +
  identifier match. Only `.app` bundles can be assessed by `spctl`
  ("accepted, source=Notarized Developer ID").
- **Whether a bare CLI is notarized can be checked directly** with
  `codesign --test-requirement="=notarized" --verify`, which answers
  `explicit requirement satisfied`. This is stronger than falling back to the
  Authority and Identifier check above: it rejects a binary that is correctly
  signed but never notarized. Run it against the asset fetched with
  `gh release download`, not the local `dist/` copy (demonstrated on
  mcp-bridge v0.1.0, 2026-08-23).
  - **This check does fail right after notarization, though.** A bare Mach-O
    cannot be stapled, so its ticket is looked up online, and for seconds to
    minutes after `notarytool` reports `Accepted` the check still answers `code
    failed to satisfy specified code requirement(s)`. **Do not read that as a
    failed notarization** — `notarytool`'s `Accepted` is the authority, and this
    check only observes whether the ticket has been distributed yet. Running it
    against the published asset after upload builds in the wait naturally; retry
    in an until-loop if it still fails (hit on mcp-bridge v0.1.1, 2026-08-23).
- **Lightweight tags are invisible to `git describe`** (annotated-only by
  default). Derive versions with `git describe --tags` (includes lightweight).

### Executables inside release zips use the canonical name

**Symptom:** `zip -j` uses the basename of the input file as the entry name, so
zipping per-arch artifacts (`tool-darwin-arm64`) directly ships binaries with arch
suffixes, forcing users to rename on install. 32 tools needed a sweep fix.

**How to apply:** Stage-and-zip — copy the per-arch artifact to a staging dir
under its canonical name, then zip.

```make
$(eval STAGE=dist/_pkg-$(GOOS)-$(GOARCH)) \
rm -rf $(STAGE) && mkdir -p $(STAGE) ; \
cp dist/$(BINARY)-$(GOOS)-$(GOARCH)$(EXT) $(STAGE)/$(BINARY)$(EXT) ; \
zip -j $(ARCHIVE) $(STAGE)/$(BINARY)$(EXT) LICENSE README.md ; \
rm -rf $(STAGE) ; \
```

- `cp` preserves signatures for single Mach-Os (unlike .app bundles, no ditto
  needed).
- Notarization is CDHash-keyed and filename-independent, so renaming keeps it
  valid.

### CLIs must answer the `--version` flag (brew test invokes it)

**Symptom:** Tools with only a `version` subcommand fail `brew test` with
"unknown flag" because the shared formula template asserts on
`shell_output("#{bin}/<name> --version")`. `brew install` succeeds, so the
problem only surfaces after tap inclusion — four tools needed patch releases at
once.

**How to apply:**
- Wire `--version` at scaffold time (cobra: `rootCmd.Version = Version`). Keep
  the subcommand for compatibility and align both outputs.
- In regression tests, **never assign `rootCmd.Version` inside the test** — that
  grows the flag artificially and a broken binary still passes. Assert on the
  production init wiring (`rootCmd.Version != ""`).

### Run the built binary's `--version` before uploading

**Symptom:** With `VERSION ?= dev` hardcoded, `make build-all` produced release
binaries all reporting `dev`, which were uploaded as-is.

**How to apply:**
- Use `VERSION ?= $(shell git describe --tags --always --dirty 2>/dev/null || echo dev)`
  from the start (`?=` keeps manual override possible).
- Right after `make build-all`, run `dist/<binary>-darwin-arm64 --version` and
  confirm the expected string before uploading. Put it on the release checklist.

### A GUI's first release shipped without an app icon — the release gate checks the icon inside the published zip

**Symptom:** A new menu-bar app (Swift, `.app` assembled by the Makefile) was published without an app icon.
`make verify-release` checked the notarization marker, the staple, Gatekeeper, the linked SDK and the version, and
passed; an independent review did not flag it either. The user noticed after installing it (2026-09-27).

**Why:** The scaffold never added the icon generation or `CFBundleIconFile`. The organization's GUI example copies an
icon, but nothing checks for one. Signing and notarization pass without an icon. A menu-bar app never shows in the
Dock, so there is hardly a moment during development when the icon is seen.

**How to apply:**
- Add the icon at scaffold time. Draw the source with a script (as net-meter does: `scripts/gen-icon.swift` →
  `assets/AppIcon-1024.png` → `make-icns.sh`), and make the build fail when the source is missing (not a warning).
- In `verify-release`, check the icon in **the zip users download**. This organization vendors one script
  (`templates/verify-app-zip.sh` in `.github`, which also refuses AppleDouble entries — next entry) verbatim into every GUI repository and calls it. It requires exactly
  one top-level `.app`, a `CFBundleIconFile` in its `Info.plist`, `Contents/Resources/<that file>` as a **whole
  entry name**, and icns content (the first four bytes). A substring match takes an AppleDouble `._AppIcon.icns` in
  the zip for the icon (18 published zips actually carry one).
- Fixing the existing repositories does not reach the ones created later (this omission happened in a new one). The
  organization health check (check-org check 18) fails an `.app`-building Makefile whose `verify-release` lacks the
  call.
- Exercise the check with states that must pass as well as states that must fail
  (`scripts/exercise-app-zip-gate.sh`: twelve built zips, plus the 19 published ones).

### For a package with a bundled payload, size gives the lie away first

**Symptom:** a release that bundles a CLI binary inside a GUI app was built with
`make package` straight after `make clean`. The bundling step was **silently
skipped and the result still passed notarization**. The zip was 1.2 MB where a
correct one is about 10 MB, which is how pre-upload verification caught it.

**Why:** the bundling step guarded on `[ -x "$CLI_BIN" ]` and merely warned when
the file was absent. `make clean` had removed the plainly-named binary, and the
`build-all` target that `package` depends on only produces
platform-suffixed names. Neither signing nor notarization detects missing
*contents*.

**How to apply:**
- **Always extract the archive and inspect it before uploading**: the payload is
  present, the executable answers `--version`, and the signature checks out
  (`spctl --assess`) — on the real artifact, not the build tree.
- Payload size is the cheapest sanity signal there is. An order-of-magnitude
  change deserves suspicion.
- If a dependency step "warns and continues" when something is missing, make it
  **fail on the release path**. Convenience during development becomes a
  shipping accident unchanged.

### Make a separate release asset part of make package and verify-release — a step written only in the checklist gets skipped every time

**Symptom:** An MCP server's bundled skill was to ship as a release asset separate from the binary
(2026-07). `make package-skill` existed but was part of neither the release steps nor `make package`. The
skill reached a release twice; the seventeen releases after carried the binary only. Users who installed the
skill from a release kept one that taught an argument the server no longer accepted (found by an issue,
2026-11).

**Why:** `verify-release` required the binary zip; nothing required the skill zip. A step that only prose
asks for is the first one skipped in a hurried release.

**How to apply:**
- Make the asset a prerequisite of `make package`, so it is built with the binary.
- Put a target that checks it among `verify-release`'s prerequisites. It fails when:
  - this version's file is missing;
  - its contents differ from the files `git ls-files` tracks (an extra file, a missing one) — compare the
    zip's listing;
  - its contents differ from the working tree — unpack it and `cmp`;
  - the version is `-dirty`, which would ship uncommitted content under the tag's name.
- Make developer installs (`make install-skill`) unpack the built zip too. Copying the source tree hides a
  packaging defect from the developer.
- A local check cannot see whether the asset was uploaded. Say "upload it with the binaries" in AGENTS.md,
  and accept that as the remaining gap.

### Checking a cask over ssh on a borrowed machine: a running process is not a launched app — the first launch stops at a confirmation dialog

**Symptom:** On a macOS 26 test VM, over ssh, a cask was installed from the public tap with
`--appdir="$HOME/Applications"` and opened with `open` (2026-11). `open` exited 0 and the app's process existed, but
the only new window was CoreServicesUIAgent's, 260×290, and the app had none — the confirmation shown the first time
an app downloaded from the internet is opened. Once the person at the VM's screen clicked Open, the app's window
appeared, and the quarantine attribute changed from `0181` to `01c1`. Two more things happened. `brew install`
deleted old caches and logs of unrelated tools. And after `brew uninstall --cask --zap` and `brew untap`, the
downloaded zip was still cached under `Cask/` and `downloads/` in `~/Library/Caches/Homebrew/` (all measured).

**Why:** A cask keeps the quarantine attribute (see the tap entry above). The first-launch confirmation is
LaunchServices UI and cannot be operated over ssh; the process exists while it waits. The deletion of caches and logs
is the periodic cleanup Homebrew runs after an install (stopped by `HOMEBREW_NO_INSTALL_CLEANUP`, per Homebrew's man
page). The download cache is not something uninstall removes.

**How to apply:**
- Judge "launched" by a window, not a process. Build a small Swift tool locally with
  `-target arm64-apple-macos<version>` that filters `CGWindowListCopyWindowInfo([.optionOnScreenOnly], kCGNullWindowID)`
  by owner name and prints layer and bounds, and copy it over. Owner names and bounds were available without a
  Screen Recording grant (measured; window titles were not read).
- Ask the person at the machine to click the dialog, and to look at the app's window at the same time — the visual
  check then costs no extra round.
- On a borrowed machine, prefix `brew` with `HOMEBREW_NO_AUTO_UPDATE=1 HOMEBREW_NO_INSTALL_CLEANUP=1`.
- Decide what you will place and how to remove it before you start, and remove it in order afterwards, checking
  each: quit with `pkill -TERM` matched on the path (AppleScript's quit was avoided because Apple Events may ask for
  a permission — inferred) → `lsregister -u <app>` while the app still exists → `brew uninstall --cask --zap` →
  `brew untap` → the tool you copied → the download cache. Finally confirm the app, its registration (its identifier
  absent from `lsregister -dump`), the tap, the cache and the places the app writes are all gone.

## Versions, publishing & procedure

### Never reuse a published version number (fix-forward)

**Symptom:** Deleting and re-pushing a tag that has a GitHub Release reverts the
release to Draft and drops the "Latest" designation, requiring manual recovery.

**Why:** Once users have downloaded a binary, a different binary under the same
version number destroys the version's value as an identifier.

**How to apply:**
- Even when a fix affects published assets, don't re-release — land it in the
  next patch/minor release (fix-forward).
- Before deleting any tag, check `gh release list`. Only tags without releases
  may be re-pointed.

### Run the vulnerability gate before the version is spent — tagging and creating the Release first leaves an empty Release when it stops

**Symptom:** The checklist's order was tag → create an empty Release → build. In one CLI's release,
after the tag was pushed and the Release created, the `govulncheck` gate that `make package` depends on
stopped on an advisory published the day before. A version number is never reused, so the fix shipped as
the next patch version, and the stopped version stayed as a Release with no assets and a note (measured).

**Why:** The advisory database moves under an unchanged source tree; a gate that passed yesterday
stopping today is the gate working. When it stops after the version is spent, it leaves a skipped number
and an empty Release behind. The build, meanwhile, reads its version from `git describe --tags`, so the
tag has to come before the build.

**How to apply:**
- After committing the release, run `make vuln` on its own before pushing. On a finding, undo the
  unpushed release commit (`git reset --soft HEAD~1`), fix the finding in its own commit, and commit the
  release again. The version has not been spent.
- Run `gh release create` only after tag → build → verification (`verify-release`) have passed. A build
  or verification that stops after the tag then publishes no empty Release, because none exists yet.
- Keep the gate `package` depends on. The database can move between the standalone run and the build.

### Prebuilt-binary Homebrew tap practices and verification

**Symptom:** Building from source strips the Developer ID signature. The tap
installs signed+notarized release zips as-is (prebuilt).

**How to apply:**
- **Formula (Go CLI)**: `depends_on arch: :arm64` + `depends_on :macos`,
  `bin.install "<name>"`. Brew's automatic version detection doesn't work with
  version-in-the-middle asset names, so hardcode `url` and declare `version`.
  `brew style`'s ComponentsOrder requires `url` before `version`, so `#{version}`
  interpolation in `url` is not possible.
- **Cask (GUI .app)**: `depends_on macos: :big_sur` (string forms get corrected
  to symbols by style), `zap trash: [...]`. **An app that needs a newer macOS
  must set that floor explicitly** — the shared template's `:big_sur` default
  otherwise advertises support the app does not have, and nothing fails: the
  cask installs on a system where the app cannot run. The symbol is not the
  marketing name; read it from Homebrew's own table, `brew ruby -e 'puts
  MacOSVersion::RELEASES'` or `Library/Homebrew/macos_version.rb` (26 is
  `:tahoe`, 27 is `:golden_gate`).
- **Whether `zap` should remove an app's saved state is a judgement, not a
  checklist item.** For a tool that changes a *system* setting and keeps the
  record of the previous value, zapping that record strands a changed machine
  with no way back — `zap` cannot undo the system setting itself. Leave such a
  record alone and tell the user to undo inside the app before uninstalling.
- **The cask is the true notarization test**: brew strips quarantine xattrs for
  formulae but **keeps them for casks** → `spctl -a -t exec` performs the full
  Gatekeeper assessment. "accepted, source=Notarized Developer ID" on a clean
  machine is decisive proof the signature survived.
- **Without a clean VM**: download the published zip, attach
  `com.apple.quarantine` yourself, then `codesign --verify --strict` and execute
  the quarantined binary. A quarantined notarized binary that runs has passed
  Gatekeeper's online check.
- **Pre-publication testing needs no GitHub**: clone the tap working copy into
  `$(brew --repository)/Library/Taps/<org>/homebrew-tap` and
  `brew install <org>/tap/<name>` works (urls point at public release assets).
  `brew audit --tap` skips casks unless a Casks/ directory exists.
- brew over ssh is not on PATH (`/opt/homebrew/bin` comes via `.zprofile`) —
  prefix commands with `eval "$(/opt/homebrew/bin/brew shellenv)"`. Cask installs
  can use `--appdir="$HOME/Applications"` to avoid the sudo prompt (which hangs
  non-interactive ssh), but **`--appdir` is install-only — uninstall rejects it**
  (it resolves from the receipt).
- Cleanup order: uninstall → untap (untap refuses while artifacts remain
  installed).

### After a push to the tap, a user's `brew upgrade` can still see the old version — tell them `brew update` first

**Symptom:** Right after a new cask version (0.1.0 → 0.1.1) was pushed to our own tap, a user's
`brew upgrade --cask <name>` said "Not upgrading <name>, the latest version is already installed". Homebrew's copy of
the tap on that Mac (`brew --repository <org>/tap`) was still at the previous commit (the 0.1.0 cask). After
`brew update`, the same `brew upgrade` moved to 0.1.1 (2026-09-27, macOS 27.0, once). 0.1.0 had been installed on the
same Mac a few tens of minutes earlier.

**Why:** The auto-update that `brew upgrade` runs first fetched the official API data but did not advance the
third-party tap's copy (observed). It may skip re-fetching taps based on the time since the last update; this was not
checked.

**How to apply:**
- When announcing a new version, give two steps: `brew update`, then `brew upgrade --cask <name>` (no `--cask` for a
  formula).
- When it says the latest is installed, look at the tap's copy first:
  `git -C "$(brew --repository <org>/tap)" log --oneline -1` and the file's `version`.
- Check the published side with the tap repository's content and the sha256 of the published zip (downloaded and
  hashed). A stale copy on a user's Mac is not a publishing defect.

### When a CLI turns a silent success into a failure, a GUI that bundles it can go blank — compare exit codes of the published and new CLI before bundling

**What happened:** A usage CLI took a source it could not read for an empty one and succeeded. It was corrected to
ingest the rest and then return an error, which is right for a CLI. The two GUIs that bundle it ran "ingest, then
read the figures" as one step and gave up on the figures when the ingest failed. Shipping the new CLI alone would
have removed the figures from the screen of anyone with one unreadable location (2026-12, noticed before release).
The check that compares `--json` output between the two versions passed throughout and did not find it.

**Why:** Output is not the whole contract with a caller. The exit code is part of it, and a difference there shows
only under conditions that fail.

**How to apply:**
- Before raising the bundled version, run **the CLI inside the GUI that is published now** and the new one under
  failing conditions (a location that cannot be read, one that is missing, a broken configuration) and compare
  exit codes. Two working builds do not show the difference from the published one.
- For each condition that changed, decide what the GUI shows. When only a part failed, keep the other figures on
  screen and say why beside them.

### Pin the version string explicitly when building something to bundle

**Symptom:** a single Makefile line changed after tagging, and `git describe`
started returning `v0.1.0-1-g<sha>`, so the **bundled binary reported a
non-release version**.

**Why:** with a version derived from `git describe --tags`, any commit after the
tag changes the string — even one that touches nothing compiled.

**How to apply:** build bundled payloads with the version stated outright
(`make build VERSION=vX.Y.Z`), after confirming with
`git diff --stat <tag>..HEAD` that nothing compiled actually changed.

### A status written at scaffold time is not updated by releasing

**What happened:** three tools were found whose READMEs said "pre-release" or
"not yet released". All three had shipped. One had **shipped four times, had a
Homebrew formula, and printed that very `brew install` command two lines below
the banner**. Another said "not yet released — once published:" and then gave a
brew command that already worked.

**Why:** the release checklist looks at the changelog, the version, the
signature, and the archive. **Nobody looks at prose written at scaffold time.**
And "not released yet" is *true* when written — it only becomes false at the
first release, which is exactly the moment its author is thinking about something
else. A related case: a catalog entry kept advertising a behaviour that a later
measurement had disproved.

**How to apply:**

- **Do not state status in prose.** Whether something has shipped is already
  conveyed by whether there are install instructions. Do not write a version
  number either — `git tag` is the single source.
- If you must state it, put it only in a file the **release procedure itself
  touches** (the changelog). A banner at the top of a README is in nobody's
  checklist.
- **This is mechanically detectable**: "has at least one release AND the README
  matches `not yet released|pre-release`" is a grep plus a `gh release list`, and
  belongs in whatever org-wide check you already run.

### Appending to LICENSE breaks its classification, and splitting the notice out must ship with the artifact

**Symptom:** Five repositories showed up as "Other" licensed on GitHub. All five
were MIT; a third-party attribution appended to the end of LICENSE was all it
took to defeat the template match. Splitting those attributions into
`NOTICE.md` then exposed a second defect in two of them — **the attributions
for code they actually bundle (Chart.js; highlight.js + Mermaid.js) had never
been included in a release archive at all**, and the repository consulted as
the precedent for the split had the same hole. In a third, the notice was
pasted in from another project and declared a provenance that did not apply.

**Why:** GitHub's classification depends only on LICENSE matching a template,
and one appended line drops it to "Other". Whether attribution is actually
satisfied, though, depends not on the file being *in the repository* but on it
being **in the distribution**: MIT and BSD make including the notice a
condition of distributing. The two pull in opposite directions — **moving the
notice out of LICENSE to fix the classification also removes it from the
artifact.**

**How to apply:**
- Keep LICENSE as the bare template and put third-party attribution in a
  separate file (`NOTICE.md`). **Do not even add a pointer from LICENSE to it** —
  that pointer is itself an append, and breaks the match. Point from the README.
- Make the split and the packaging change **the same commit**. Split them in
  time and any release in between ships without the attribution.
- Do not settle for reading the packaging. Staging is one long shell loop: a
  failing `cp` does not stop the `tar`/`zip` that follows, so the archive is
  built, silently, without the file. Build one and list its contents.
- Signed `.app` GUI archives are a different case: the archive is the bundle
  alone and nothing can be placed beside it without disturbing the signature.
  Bundled third-party code has to carry its notice inside the app's Resources.
- **A precedent repository is not evidence of correctness** — the one consulted
  here had the same hole. Take the format from precedent; judge correctness
  against the condition (does it reach the distribution?).
- Attribution text spreads by copy-paste. Check the body does not still name
  another project.

### A second agent's build during a release: freeze, then prove the published asset's origin — never rebuild to compare

**Symptom:** While one session was releasing gem-agent (2026-09-13), another
agent ran `make build` in the same working copy (and in a sibling repository),
wrote an ad-hoc-signed `dist/<name>`, and then reported that its output might
have reached the published archive. `dist/` is a shared output directory; two
writers were in it within minutes of each other.

**Why it matters:** Structurally the mix-up is unlikely — `make build` writes
`dist/<name>`, `make package` builds and zips `dist/<name>-darwin-arm64` and
never reads the other file, and the release's opening `make clean` removes
whatever was there — but "unlikely" is not evidence, and the first impulse
(rebuild and compare) destroys the evidence that exists. The question has to
be settled from the published asset and from records nobody edits.

**How to apply:**
- **Freeze first.** No `make clean`, no rebuild, no re-sign until the audit is
  done; every step below is read-only.
- **Origin, from the published asset itself.** `gh release download` the zip
  to a file, `ditto -x -k` it, then `go version -m <binary>`: `vcs.revision`
  must be the release commit and `vcs.modified=false`. A binary built at
  another commit or from a dirty tree cannot forge these. Here the stray build
  carried `v0.77.1-2-g93b02e6`, a commit older than the release commit — that
  alone placed it before the release's `make clean`.
- **Identity, from Apple.** `xcrun notarytool history --output-format json`
  gives the submission id; `xcrun notarytool log <id>` carries the `sha256` of
  what Apple actually examined. It must equal the published asset's
  `shasum -a 256` (saved to a file, never piped), the local zip's and the tap
  formula's. Four equal hashes close the question; `cmp` of the zip's binary
  against `dist/<name>-darwin-arm64` is the fifth.
- **Timeline, from what nobody edits.** `git reflog --date=iso` (commit and
  amend times), `ls -lT dist/` (binary → zip → `.notarized` marker order), the
  asset's `createdAt` from `gh release view --json assets`, and the stray
  artifact's mtime. Put them in one table: the stray build either precedes
  `make clean` (deleted, never packaged) or follows the upload (irrelevant),
  and a build inside the seconds between binary and zip still writes a
  different file name.
- **Operationally, a release owns its working copy.** Another agent that needs
  a build of that repository works in its own clone or waits; a shared `dist/`
  is where two writers meet. The release steps are the guard (`make clean &&
  make package`, `verify-release`'s marker-freshness gate); `go version -m`
  and the notary log are the audit that proves it afterwards.

### A script that releases many repositories in a row checks each one's steps and can resume any step

**Symptom:** 24 repositories carrying the same change were released by one script, in order
(2026-11). It stopped three times. (1) A tag pushed right after main was rejected with
`! [remote rejected] … (missing necessary objects)`; main had arrived, the tag had not. (2) lite-rag
builds its release with `make dist`, not `make package`, and the script stopped on
`No rule to make target 'package'`. (3) In zsh, `for a in $assets` treated three file names as one,
and the upload failed (the shell-scripting entry on zsh expansion, again).

**Why:** release steps differ slightly per repository, and a batch that cannot resume where it
stopped needs its state checked by hand after every stop. GitHub accepts a tag ref only once the
objects of the push just before it have propagated; timing decides whether it is rejected.

**How to apply:**
- Before running, check mechanically that every repository's Makefile has the targets the script
  calls (`package`, `verify-release`, `brew`). Route the ones that do not to their own procedure.
- Make each step idempotent: do not re-create an existing tag, retry the tag push a few times, do not
  re-create an existing release. A stopped run then resumes from that step.
- Stop at the first failure and print which repository and which step in one line; print DONE per
  repository on success.
- Write the script for bash and run it with bash; do not rely on word splitting in zsh.
- Do not run steps that write to a shared destination, such as the tap (`make brew`), in parallel.

### A scripted edit "from anchor A to the first B" must prove B is inside the section — and a release command must not run on an empty file

**Symptom:** While rewriting the unreleased part of a changelog by script ("replace from the Unreleased
heading up to the first Documentation heading"), the unreleased part had no Documentation heading. The first
one in the file belonged to the previous, already released version, so the edit deleted that version's
heading and two of its sections. The tree was committed, tagged and pushed in that state. It surfaced one
step later, when the script that cuts the release notes out of the changelog failed to find the previous
version's heading — and because that script was a separate line, not chained, the next command created the
release with an empty body.

**Why:** A range between two text anchors is only as narrow as the second anchor is unique within the
intended span; "the first occurrence after A" silently reaches into the next section. Diff statistics do not
show it — the edit both removed and added about as many lines as expected. And a multi-line shell call keeps
going after a failed line unless the lines are joined.

**How to apply:**
- End a range edit at the next heading of the same level, or assert that no heading lies between the two
  anchors before writing. After a changelog edit, list its version headings and compare with the tags.
- Generate release notes into a file, test that it is non-empty (`test -s`), and chain the release command to
  that test.
- A published tag keeps what it pointed at: repair forward with a commit that says what happened, and fix
  the release body with an edit, not by re-tagging.

## Dependency vulnerabilities

### The toolchain that builds the artifact is the one govulncheck must judge

**Symptom:** after the host moved to Go 1.27, `wails build` (wails v2.12.0) failed on an unchanged tree with
`internal error: package "os" without types was imported from ...`. Pinning `GOTOOLCHAIN=go1.26.4` in the Makefile
fixed the build — and `govulncheck ./...`, run from the shell under go1.27.3, reported nothing reachable. Under the
pinned toolchain it reported ten standard-library vulnerabilities in `net/http`, `crypto/tls` and `crypto/x509`,
fixed by go1.26.9 / 1.26.10. Separately, a Go CLI's Linux and Windows binaries came from a container image pinned to
`golang:1.26.2` while its darwin binary used the host's go1.27.3 (2026-10-25, measured).

**Why:** the wails CLI embeds `golang.org/x/tools` v0.30.0, whose static analysis cannot read Go 1.27 export data —
the same failure golangci-lint shows after a Go update. A tool built with an older x/tools breaks on the next Go
minor; the usual escape is to pin the build to the previous minor. But source-mode govulncheck judges the standard
library of the toolchain *it* runs under, so a pinned toolchain or a pinned container image ships a standard library
nothing has checked.

**How to apply:**
- When a build must stay on an older Go minor, pin the **newest patch** of it (`GOTOOLCHAIN ?= go1.26.10`,
  `golang:1.26.10`), say why in the Makefile, and bump it with each security release.
- Run govulncheck under the same toolchain: `GOTOOLCHAIN=<pin> govulncheck ./...`, or `govulncheck -mode=binary`
  on the built artifact.
- Before upload, read `go version <binary>` for **every** platform's artifact. A cross-build container can sit on a
  different patch from the host build.

### A vulnerability scanner's "reachable" is a static call graph — measure which copy of the code runs before writing what was exposed, and make the scan a prerequisite of the package

**Symptom:** A release went out with five HTTP/2 advisories in `golang.org/x/net` that `govulncheck` reports
as "your code is affected", with traces through the tool's connection to its API. The fix release's notes
first said the advisories "were reachable from the connection". A reviewer measured instead: a request
through the tool's client showed every HTTP/2 frame handled by the standard library's bundled copy and none
by `x/net`, because the tool supplies its own base transport and the auth library takes the `x/net` branch
only when none is given. The same advisories exist in the standard library, fixed in a later Go release;
the shipped binaries were built with a newer toolchain and were never exposed. What protected the
connection was the toolchain version, which `go.mod`'s floor did not require. Separately: the scanner had a
Makefile target of its own and nothing ran it — the fix commit added the target and, as first written, left
it just as unconnected.

**Why:** `govulncheck` proves a path exists in the call graph, not that it is taken; a library that chooses a
transport at run time has both branches in the graph. The standard library vendors its own HTTP/2, so one
advisory has two homes with two fixes: a module version and a toolchain version. And a check that is only a
target is a step to remember, which is the kind that is skipped.

**How to apply:**
- Before stating exposure in release notes, find which implementation the product's connection actually uses
  (a stack capture or frame count against a local server is enough), and name what was measured and what is
  the scanner's inference.
- For advisories that also list `stdlib`, raise `go.mod`'s `go` line to the fixed release, and check the
  toolchain that built the published artifact — that binary, not the source tree, is what was shipped.
- Make the scan a prerequisite of the packaging target, not of the everyday check: it needs the network and
  its database moves under an unchanged tree, which is acceptable at a release and noise in a commit loop.
- Update the module anyway. Removing the affected code from the build is cheaper than arguing it is unused.

### Whether an x/net HTTP/2 advisory is fixed by the module or by the toolchain depends on the x/net version and on who built the transport — and a sweep judges the published binaries, not the source trees

**Symptom:** After one tool's HTTP/2 advisories turned out to be the toolchain's (the entry above), the same
advisories were found in seven more tools on the same SDK, and the same conclusion did not hold (2026-11, a sweep
of 81 repositories). It was measured with each tool's own `go.mod`: a request through the client against a local
TLS server, with the stacks captured while the client waited. With `x/net` v0.38.0 and v0.52.0 the frames were
handled by `golang.org/x/net/http2`; with v0.56.0 and later, built by Go 1.27, by `net/http/internal/http2`.
Those tools pass no transport of their own, so the auth library's default calls x/net's
`http2.ConfigureTransports`; and x/net only became a wrapper around the standard library in v0.56.0, behind a
`go1.27` build tag. For five tools the fix was the module, and no toolchain would have fixed it. Separately,
`go version -m` on the published darwin assets of 74 repositories showed 12 built with Go 1.26.4–1.26.5 and 19
with 1.27.1, each holding 14 to 24 standard-library advisories. The source scan, run under the host's current
Go, reported none of them. Three repositories built their Linux binaries in a container on a different Go minor
from the darwin build. One deploy Dockerfile named `golang:1.24` under a `go.mod` that requires 1.26: it had
been stopping at `go mod download`, and nobody had noticed.

**Why:** Three things decide which copy of HTTP/2 runs: whether the product passes its own transport, the x/net
version (its own implementation, or the wrapper), and the Go version of the build (the wrapper sits behind a
build tag). A scan of the source knows none of them. The standard library it judges is that of the toolchain it
runs under, which says nothing about a binary built months ago, or inside a container.

**How to apply:**
- Do not carry "the fix is the toolchain" from one tool to the next. Measure per set of dependencies: a program
  of some 60 lines that copies the tool's `go.mod` and captures the stacks against a local server is enough.
- In a sweep, fetch each repository's latest release asset, read `go version -m`, and run
  `govulncheck -mode=binary` on it. That is the list of what shipped. Discount the result on a stripped binary
  (`-s -w`): an advisory that names whole packages (`x/crypto/openpgp/*`) is reported from the module being
  present. Before believing it, check with `go list -deps` whether the package is in the build.
- Set the `go` line to the release whose standard library you rely on, and tie every build image to it. The
  official `golang` image sets `GOTOOLCHAIN=local`, so a tag below the `go` line stops the build, and a different
  tag ships a second standard library under the same release tag. Name the image by tag and digest, and move
  tag, digest and `go` line together.
- Raising `grpc` to clear a finding can bring the auth library up several minors with it (v0.9 → v0.18 here).
  Say so in the release notes, and say what the new set was exercised against and what it was not.
- A `govulncheck ./...` gate judges the build for the host's OS only. Run it once per release target as well
  (`GOOS=windows GOARCH=amd64 govulncheck ./...`): an advisory in an OS-only package — `x/sys/windows` here —
  is a module-level line on macOS and never stops the gate.
- Read the level before counting. A table of "advisories per binary" built from module-level lines is not a
  table of exposure: of 29 binaries listed with 2 to 24 standard-library advisories, 8 linked none of the
  affected functions (tools that open no network connection). Say which kind a rebuild is in its release notes.
- Gate the build the release makes, not `./...`. A cgo tool that is released under a build tag, or whose
  vendored tree carries stray Go files, needs the package list and tags of its own build
  (`govulncheck -tags "$(TAGS)" $(PKGS)`). Bare `./...` stopped at loading in two such tools (`swig` not found;
  a vendored binding's header missing), and without the tags the cgo bridge and what it imports are not scanned
  at all. Loading needs the headers, not the built libraries — measured on a clone that held only the include
  directories — so the gate can still run before the native build.
- A per-platform gate mirrors the build line, not a list of its own: loop over the same platform variable and
  put the same environment words before `govulncheck` as before `go build` (`CGO_ENABLED=0` where the build
  sets it, nothing where it does not), and end the line `|| exit 1` — a failing command inside a shell loop
  does not stop the recipe by itself. Prove both with a stand-in `govulncheck` first on `PATH` that records
  `GOOS/GOARCH/CGO_ENABLED` and exits 3 for one platform: the record shows what was scanned, the exit shows
  that one finding stops everything. Scan all the builds *before* converting (247 here, all clean), so the
  day the gate widens is not the day releases stop. What this cannot reach: a cgo build for another OS made
  in a container — the host cannot load it, and with `CGO_ENABLED=0` it loads a different build or none.
- Scan a container-built cgo target inside that container, right before its build, with the build line's own
  environment (cross `CC` included): `make vuln-linux-native build-linux-native` in the recipe the container
  runs. It loads there because everything the build needs is there, and it cost under a minute per container.
  Install the scanner by version as a file target whose path holds the version, outside `GOPATH/bin` — a
  repository-local GOPATH shared with the host already has the host's binary at that name, and make would
  take the wrong-OS file for an up-to-date tool. The file target is also what makes the gate provable: mount
  a stand-in at that path and no install runs.

### A Python lock file accumulates advisories in transitive dependencies silently — make `uv audit` the `make vuln` target and run it before the tag

**Symptom:** A Python CLI had just been released with a direct dependency upgraded. Running `uv audit`
on its lock reported 23 known advisories (urllib3, cryptography, pyasn1, anyio, certifi, idna,
pydantic-settings, and pytest in the dev extra). None was a direct dependency; the lock kept pinning old
versions. `uv lock --upgrade` within the existing constraints brought it to zero, and tests, lint and the
type check passed without code changes (measured).

**Why:** A lock pins transitive versions for reproducibility. Upgrading one direct dependency leaves every
other transitive pin where it was. Without a check built into the release, as `govulncheck` is for Go,
nobody looks.

**How to apply:**
- Put `uv audit --frozen --preview-features audit-command` in `make vuln` and run it before the tag. It
  exits 1 on a finding (measured: 1 on the old lock, 0 on the upgraded one). `--frozen` audits without
  rewriting the lock. `uv audit` is experimental for now; `--preview-features audit-command` silences
  that warning.
- Say which installs are affected. The lock governs environments made with `uv sync` from the repository
  (developers' environments and the tests). `uv tool install` resolves dependencies at install time and
  does not read the lock (per uv's documentation; not measured).
- When an advisory survives `uv lock --upgrade`, look for a lock forked by Python version. If a dependency's
  fixed release requires a newer Python patch version, uv keeps pinning a vulnerable release for the older
  range `requires-python` still allows (measured: soupsieve's fixed releases require Python 3.11.5, and a
  `>=3.11` lock kept 2.10 for 3.11.0–3.11.4 — `uv.lock` lists the name twice, one entry marked
  `python_full_version < '3.11.5'`). Raising `requires-python` to that version removes the fork. It narrows
  what is supported, so the release bumps the minor version.
