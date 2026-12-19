# Build & Packaging

Lessons on Makefiles, cross-compilation, .gitignore, and CI policy. Each entry
follows **symptom → why → how to apply**. Baseline rules (`make build` → `dist/`,
versions from `git describe`) live in CONVENTIONS.md §Build Conventions.

---

## Cross-compiling & cgo

### Windows cross-compiles of CGO + upstream prebuilt static libs need UCRT + ranlib

**Symptom:** Cross-compiling go-duckdb (bundled prebuilt `libduckdb.a`) to
Windows from a Debian-based container with the default `gcc-mingw-w64-x86-64`
fails through a chain of linker errors: `cannot find -lstdc++` →
`undefined reference to pthread_*` → C++ ABI mismatch (`_Mbstatet` name
mangling) → `archive has no index`.

**Why:**
- **The root cause is the prebuilt library being compiled against the UCRT
  (Universal C Runtime) ABI.** Windows 10+ standardizes on UCRT; the default
  mingw (MSVCRT-based) mangles C++ names differently.
- Additionally, Debian's `gcc-mingw-w64-ucrt64` package ships `.a` files lacking
  archive indexes (a packaging issue), so `ranlib` must rebuild indexes across
  the toolchain.

**How to apply:** Skip the symptom-by-symptom chase; start with the UCRT
toolchain + ranlib-all:

```makefile
build-windows:
	$(CONTAINER) run --rm -v "$(CURDIR):/workspace:z" -w /workspace $(GO_IMAGE) \
		bash -c 'apt-get update -qq && apt-get install -y -q gcc-mingw-w64-ucrt64 g++-mingw-w64-ucrt64 \
			&& find /usr/lib/gcc/x86_64-w64-mingw32ucrt /usr/x86_64-w64-mingw32ucrt -name "*.a" -exec x86_64-w64-mingw32ucrt-ranlib {} + \
			&& GOOS=windows GOARCH=amd64 CGO_ENABLED=1 \
			CC=x86_64-w64-mingw32ucrt-gcc CXX=x86_64-w64-mingw32ucrt-g++ \
			go build -ldflags "-X main.version=$(VERSION)" -o $(DIST_DIR)/$(BINARY)-windows-amd64.exe .'
```

General principle: **when using a prebuilt C++ static library for Windows, first
determine which C runtime (UCRT / MSVCRT) it was built against** (usually visible
in upstream build instructions or CI workflows).

### C safety layers do not fail on findings by default — positive controls read the build rules that actually run

**Symptom:** timeout's five layers (warnings, static analysis, `-fbounds-safety`, ASan/UBSan, input stress) measured
with Apple clang 21:
- `clang --analyze -Werror` exits 0 with findings; only `-Xanalyzer -analyzer-werror` fails.
- UBSan reports and carries on, exit 0; it needs `-fno-sanitize-recover=all`.
- Apple's SDK treats `_FORTIFY_SOURCE` as at most 2 (3 has no effect; read in `secure/_common.h`).
- Apple clang has no libFuzzer (`-fsanitize=fuzzer`).
- The layers catch different things: a `memcpy` past an array passed warnings and static analysis and only ASan
  caught it; index 3 into a 3-element array was trapped by `-fbounds-safety` and read silently by a normal build.
- `-fbounds-safety` accepts `main` taking `char *__null_terminated *__counted_by(argc) argv`; the single call to
  `execvp` needs `__unsafe_forge_null_terminated`. Passing a local array to a `const char *` parameter, or
  `SIG_IGN` through a function-pointer parameter, is rejected (assigning `sa_handler` directly and a counted
  `write` are accepted).
- A positive control that checks only the flag variables passes when a rule loses the flag. Reading the rules with
  `$(MAKE) -n` also reads a different Makefile unless given `-f $(firstword $(MAKEFILE_LIST))`.

**How to apply:** give each layer its failing flags explicitly; at the start of `make test`, prove each layer fails,
with its diagnostic text, on a file with a planted bug; check the flags are in the rules through `make -n` of the
Makefile that is running.

### A cgo binary's minimum macOS is set by `MACOSX_DEPLOYMENT_TARGET` — CGO_CFLAGS/CGO_LDFLAGS alone leave Go's runtime at the build machine's OS

**Symptom:** To give an MCP server that calls Core Text through cgo (report-studio-mcp) a
minimum OS of 26.0, `-mmacosx-version-min=26.0` was passed in `CGO_CFLAGS` and `CGO_LDFLAGS` on
a macOS 27.2 build machine. The linker warned of objects "built for newer macOS": Go's runtime
cgo objects were still built for the build machine's OS (measured, 2026-11-03).

**Why:** The flags reach only your own packages' C compile and link. When the Go toolchain builds
the runtime's cgo part it reads the `MACOSX_DEPLOYMENT_TARGET` environment variable (inferred
from the observed behaviour; the toolchain source was not read).

**How to apply:**
- Put `export MACOSX_DEPLOYMENT_TARGET := <version>` in the Makefile and rebuild everything. In
  the case above the warnings went to 0.
- Check `minos` with `vtool -show-build <binary>`, and look at it on every release.
- The variable takes effect only when the external linker runs (some package imports "C"). The
  same build without cgo reported `minos 13.0` (measured).
- The Homebrew formula template declares no minimum macOS, so on an older OS the tool installs
  and then fails to start. State the minimum OS in the README.

### A C library's cancel may act only while it is executing — a cancel before the start is dropped, and the canceller holds the lock

**Symptom:** A CLI that calls an image-generation library through cgo (2026-12) moved to a newer library version. The independent pre-release check read that a cancel arriving just before a render started did not take: the render, including a first-time model load, ran to the end. The library's cancel function returns without doing anything unless an "executing" flag is set, and the library clears the cancel flag at the end of every run. The Go side called the cancel once from a goroutine waiting on `ctx.Done()`, and called a "reset the flag" function before each render. For the same reason that call did nothing either. The fix repeated the cancel until it landed. The second check then pointed out that the cancel function holds the library context's lock, and the cleanup did not wait for the goroutine to finish. So the cleanup's call that detaches the progress callback could fail with "busy". A failed detach leaves a freed `cgo.Handle` registered for the callback, and a stray cancel could reach the next render. The same window existed when the old version called the cancel once. Both points were confirmed by reading the library's source. A real-library test confirmed that a cancel before the start and one during the load both stop the render.

**Why:** A library that builds cancellation as a signal to the running work drops a signal sent before the work begins. Go's `context` reports cancellation at any moment, so bridging it with a single call loses the cancels that fall in that gap. A canceller that takes the library's lock is a separate thread that competes with the cleanup.

**How to apply:**
- Read in the library's source in which states its cancel and reset functions take effect. "Does nothing unless executing" may be missing from the header comment.
- Check `ctx.Err()` before a long C call, and do not start if the context is already cancelled. Once the call has started, repeat the cancel at an interval until it returns. Once one lands it stays, so the repetition matters only at the start.
- Clean up only after the canceller goroutine has finished: wait on a channel it closes when it exits. Check the cleanup's return value and, if it fails, keep the handle rather than free it. Never leave the library holding a freed handle.
- A `cgo.Handle` is an integer. Pass it to C as `uintptr_t` and convert it to `void*` on the C side. Converting it to `unsafe.Pointer` in Go makes `go vet` (with the cgo build tag) warn about a possible misuse of `unsafe.Pointer`. A plain `go vet ./...` without the tag does not see the file.
- Test against the real library: a context cancelled before the start, a cancel just after the start, and a cancelled run that finishes in under half the full time.

### When lowering an app's minimum macOS, run the existing measurements unchanged on the older OS, and check every place that states the floor against one another

**Symptom:** A Swift GUI app that changes menu bar spacing had its minimum OS lowered from 27 to 26 (2026-11). It had
been limited to 27 not because of an API but because it had only been measured on 27.0. In a copy of the repository,
only the two floor declarations were changed to 26.0 (`platforms` in `Package.swift`, `LSMinimumSystemVersion` in
`Info.plist`). On macOS 26.7.1 the build, every test (including those that touch the real preference domain) and two
runs of the existing measurement harness passed with no source change, and the measured result objects equalled the
27.0 record exactly. A `.app` assembled with the 27.0 floor was refused by LaunchServices on 26.7.1 with `-10825`
(`kLSIncompatibleSystemVersionErr` in the SDK's `LSConstants.h`); the 26.0 build launched (measured; the refused build
also carried `minos` 27.0, so which declaration triggered the refusal was not separated). The floor was stated in five
places: `Package.swift`, `Info.plist`, the cask floor in the Makefile (`BREW_MACOS_FLOOR`), and the English and
Japanese READMEs. None reads another. The organization-wide check compared only the cask against `Package.swift`.

**Why:** SwiftPM's deployment target and the bundle's `LSMinimumSystemVersion` are separate declarations, and the
build does not reconcile them. The cask and the READMEs are written by hand. Changing one place only yields an app
that installs but does not launch, launches but does not install, or contradicts its stated requirements.

**How to apply:**
- Base the lowering on measurements on the older OS. In a copy with only the floor changed, run the existing tests
  and measurement harness **unchanged**, and compare the results with the recorded values mechanically (save them in
  the same schema and compare with `==`). Do not design a new measurement — it leaves nothing to compare against.
- Check launching through LaunchServices (`open`): the old-floor build refused, the new-floor build launching. The
  refusal also serves as a positive control that the test machine really runs the older OS.
- Check every place that states the floor against `Package.swift` in a repository check (`Info.plist`, the cask
  floor, the README wording). Keep the table of macOS versions to Homebrew symbols inside the check, and fail on a
  version it does not know rather than guess. Confirm the check catches each mismatch with copies that break one
  place at a time.
- State in the README and the evidence which versions were measured (here one machine on 26.7.1; later the notarized
  cask was installed on 26.6.2 and its launch and window checked) and which were not.

## Pinning & patching dependencies

### Pin vendored dependencies to immutable version tags, never rolling ones

**What happened:** Vendoring sherpa-onnx as a submodule for a static build failed at
the point where cmake fetches the ONNX Runtime archive: the downloaded zip was intact
(`unzip -t` passed) but its SHA256 did not match the hash upstream had pinned. The
submodule HEAD tracked master, near a tag called `xcframework`.

**Why:** `xcframework` is a **rolling tag** upstream re-uploads assets to (the GitHub
release page shows assets with mixed dates), and the commit was mid-flight — "set
onnxruntime version to 1.27.1". The problem was **depending on a mutable reference**,
not an upstream defect. The ordinary version tag `v1.13.4` matched its hash exactly.

**How to apply:** Pin submodules to **`vX.Y.Z`-style immutable tags**. Rolling tags
(`latest`, `nightly`, feature-named tags like `xcframework`) and arbitrary master
commits are not reproducible, because a third party can change what they point at.

When upstream fetches a prebuilt archive during configure, it also helps to **extract
the URL and hash from upstream's own definition, fetch it yourself, and verify the
hash before putting it in place** — which sidesteps a cmake downloader that fails on
some toolchains:

```makefile
# Avoid parentheses inside $(shell ...): a regex containing one breaks make's parser
ORT_URL  = $(shell grep -m1 'set.onnxruntime_URL' $(ORT_CMAKE) | cut -d'"' -f2)
ORT_HASH = $(shell grep -m1 'set.onnxruntime_HASH' $(ORT_CMAKE) | cut -d'"' -f2 | cut -d= -f2)
$(ORT_ZIP):
	@curl -fsSL --retry 3 -o $@ "$(ORT_URL)"
	@echo "$(ORT_HASH)  $@" | shasum -a 256 -c - || (rm -f $@; exit 1)
```

---

### "Pin the version" is sometimes not a tamper defence — inventory the exposure first

**What happened:** Work began from the position "supply-chain attacks are
worrying, so pin the submodule to a release tag". Taking an inventory showed
**the place being pinned was not the problem, and the hole was somewhere else.**

**Why:**
- **A git submodule is already fixed by commit SHA, and a SHA is
  content-addressed** — stronger against tampering than a tag name, which can be
  moved. Moving to a release tag mainly buys **auditability** (matching against
  advisories), not tamper resistance.
- Worse, moving "back" to the release tag would have **dropped known security
  fixes**: the unreleased commits past the last tag included a heap
  out-of-bounds read and a stack-buffer-overflow, both on paths the tool feeds
  untrusted input to.
- The actual hole was that **models downloaded at runtime were verified by size
  only**. Size is trivially preserved by anyone able to substitute the file, and
  those files are then handed to a C++ parser.

**How to apply:** Do not start from a policy. **List everything fetched and write
down when it is fetched and what verifies it.**

| Fetched | When | Verified by |
|---|---|---|
| submodule | build | git SHA (content-addressed) |
| prebuilt archive | build | SHA256 |
| **models / data** | **runtime** | **← the one usually missing** |

Then:
- Separate the goals: **immutability comes from the SHA, a release tag is for
  auditability.** If a fix is unreleased, staying on the commit that has it is
  the safer choice.
- **Pin and verify a hash** for anything downloaded. Most sources publish one
  (Hugging Face exposes `lfs.sha256` through its API).
- **Close the "file already present, skip the download" fast path.** A size-only
  check there is the most dangerous kind: it reads as verification.
- Verify **before the rename**, so a failing file never exists at the real path.
- Test the case that matters: **same length, different bytes.**

**Side benefit:** collecting the hashes revealed that two catalog entries shipped
**byte-identical files** — a third-party mirror redistributing the authors' build
under a different version number — and that it was the *default*. **Take defaults
from the upstream authors.** Hash collection doubles as an inventory.

### A local patch to a vendored dependency needs applying, rebuilding and verifying checked separately — in a nested submodule none of the defaults is enough

**Symptom:** An image-generation CLI (image-forge) patched one function in a submodule of the C++
library it vendors. The patch was kept as a file, applied before the build, and checked for
presence. An independent review found three gaps in that arrangement (each measured in a throwaway
repository and with `make -n`, 2026-11-13).

1. **The library was rebuilt "when older than the patch file".** Moving the submodule pointer does
   not change the patch file's time. The library is not rebuilt, and the old one can be linked as
   it is.
2. **The check looked only at the patched directory, against the index.** A hand edit in the outer
   library's sources, a local commit in the inner checkout and an untracked file all passed.
3. **`ignore = dirty` in `.gitmodules` also removed `-dirty` from the version.** The setting is
   needed, because the patch makes the working copy differ from the pinned commit at all times.
   With it, `git describe --dirty` returns a clean version however the vendored tree is edited.

**Why:** All three come from building the arrangement around "apply the patch" alone. Make's file
times know nothing of git pointers. `git diff` compares the working tree with the index by default.
`ignore = dirty` quiets status output, and does not let you choose what goes quiet.

**How to apply:**
- Run the vendored library's build every time and let its own build system (cmake, say) decide
  what is stale. An up-to-date tree costs a few seconds. Apply the patches just before it, every
  time (a no-op when they are applied).
- Verify the vendored checkout and every submodule inside it. For each: it sits on the commit its
  parent records (the line prefix of `git submodule status --recursive`), it has no untracked
  file, and its difference from the pinned commit (`git diff HEAD --numstat`) equals what its
  patches change. A directory with no patch must show no difference.
- Once `ignore = dirty` is in use, treat the version string as no longer reflecting the vendored
  tree, and put the check above on every path that produces a binary.
- Write the order for moving the pointer (remove the patches, move it, build) at the top of the
  verification script. `git submodule update` with a patch applied is either refused or carries
  the edit across unexamined.
- If the check compares only names and line counts, say so. The document that said "a hand edit
  cannot be linked into a binary" claimed more than the check implemented.

### Working around a dependency's defect through its settings leaves what the settings do not reach — build an input that meets exactly one condition and measure

**Symptom:** After updating the same library, the GPU backend aborted on models holding one weight
format (one-byte FP8). The library has a setting that converts tensors matching a name rule to
another type as they are read, and that was used to convert the affected files. Every catalog model
worked. The independent pre-release review read in the library's source that some tensors are
exempt from any rule. No real file of that kind was at hand. A copy of an existing checkpoint with
a single tensor rewritten in that format aborted on the new version and rendered on the released
one (measured). That settled it as a regression; the settings workaround was dropped and the
function at the cause was patched.

Before that, the reason for the abort itself was invisible. The library discards every log line,
its backend's errors included, unless a receiver is registered. Only with one registered did the
name of the missing kernel appear (measured).

**Why:** A setting reaches only as far as the dependency arranged. That extent is in the
dependency's source, and when your own test subjects (the catalog models) happen to sit inside it,
every check passes.

**How to apply:**
- When avoiding a dependency's defect through a setting, read in its source the conditions under
  which the setting is **not applied**: exemption lists, branches on type, alternative paths.
- If nothing at hand meets such a condition, make it. A copy of an existing input with one element
  rewritten can often be produced by rewriting the header and appending data. Run it through both
  the new version and the released one; if only one fails, it is a regression.
- When something "just crashes with no reason", first check whether the dependency is discarding
  its logs. A library that needs a callback registered says nothing without one.
- Once the setting is known not to reach, switch to fixing the place of the cause (a patch, an
  upstream report). Enumerating the unreached cases on your side and refusing them means carrying
  a copy of the dependency's exemption list.

### When a GPU renders pure white, look for the upstream issue first, and test a workaround one part at a time

**Symptom:** A model being added to an image-generation CLI (2026-12) produced only pure-white images on the Apple GPU (Metal). The quantization format made no difference, so the first conclusion was "an upstream defect with no workaround", and the model's registration was removed. The user asked about upstream, and a search found a closed issue with the same symptom. It blamed half-precision overflow of an intermediate value and gave a workaround of passing two scale flags together. Testing them one at a time showed that enabling flash attention alone fixed it. The scale flag did nothing without flash attention, and the other flag was read only on the flash-attention path. The upstream distributor's other quantized file stayed white even with flash attention (all measured).

**Why:** "An upstream defect" is not a conclusion. It is the prompt to check whether upstream has a record of it. A workaround in an issue often combines several changes, and its author may not have isolated which one works. Taking the combination as written brings unneeded settings into the product. It also hides that the effective part may work through a side effect of some other setting.

**How to apply:**
- Once a fault looks like the dependency's, search its issues by the symptom's words, closed ones included, and reproduce any workaround locally.
- Turn each part of the workaround on and off by itself and adopt only what works. Record the combinations that did not work too.
- If the part that works is a setting a particular model needs, put it in the model's definition instead of asking users to remember it. When a user turns it off explicitly, do not override them: warn and say why.
- Another distribution of the same model (another quantization or distributor) is not guaranteed to be fixed by the same workaround. Check each one.
- When the fix is found, correct the design document that said "cannot be fixed" in the same release.

## Build environment & artifacts

### Never put binary names in .gitignore — it swallows cmd/<name>/

**Symptom:** Writing the binary name directly into `.gitignore` also excluded the
`cmd/<name>/` directory, leaving main.go untracked — code was lost on multiple
projects.

**How to apply:**
- Unify build output under `dist/` and list only `dist/` in `.gitignore`. No
  binary-name patterns at all.
- Do keep standard junk exclusions: macOS junk (`.DS_Store` `._*` …), editor
  leftovers (`*.swp` `*~`), and `.claude/`. "No binary names" and "standard junk
  yes" are compatible.

### The decision to release from local builds (no GitHub Actions)

**Symptom:** CI/CD-ifying releases (GitHub Actions) keeps getting considered or
proposed; local machine builds are maintained deliberately.

**Why (recorded as a decision rationale):**
1. **macOS runner cost**: Actions bills macOS at 10× Linux. Even a personal-OSS
   release cadence easily exceeds the free tier.
2. **Where signing keys live**: the Developer ID certificate and notary API key
   should exist only in the local Keychain. GitHub Secrets widens the blast
   radius on leak, the key-to-runner path is itself attack surface, and Apple's
   terms envision sole keyholder control of the signing identity.

**How to apply:**
- Reduce human error by making `make package` a one-shot
  cross-compile + codesign + notarize + zip (scripting replaces CI).
- For well-meaning CI PRs (adding release workflows), acknowledge the motivation,
  explain this policy, and close politely. Even "lint/test-only CI" is declined —
  exceptions blur the policy; local `make check` covers it.

---

### A module cache inside the repository gets caught by recursive rewrites — find it with `go mod verify`, rebuild with `go clean -modcache`

**Symptom:** a docs-only change failed `make test` with `no required module provides package github.com/spf13/cobra`,
though `go.mod` required it and the cache held it (2026-09-22, scat).

**Cause:** the Makefile pointed `GOMODCACHE` at `.cache/go-mod` inside the repository (a sandbox workaround). A
past accident that ran a recursive formatter over the workspace had rewritten the dependency sources in it.
`go mod verify` named them: `dir has been modified` (`cobra`, `x/sys`). `.cache/` is ignored by git, so no diff
showed it.

**How to apply:**
- For a module-resolution failure that makes no sense, run `GOMODCACHE=<that path> go mod verify` first.
- Rebuild with `GOMODCACHE=<that path> go clean -modcache`. The cache is created read-only, so `rm -rf` (even
  inside `make clean`) stops half-way with `Directory not empty`.
- If the cache lives in the repository, make sure formatters and bulk replacements cannot reach it.

### Keep macOS file metadata out of Linux release tarballs — it takes both `COPYFILE_DISABLE=1` and `--no-xattrs`

**Symptom:** A four-platform Go CLI release (2026-09-22) built with macOS
`tar -czf` contained `._LICENSE`, `._README.md` and `._<binary>` alongside the
intended license, README and binary. Build, signing and notarization had passed;
only inspection of archive entry names exposed the extra files.

**Why:** macOS tar carries extended attributes into the archive in two
different shapes, and one setting stops only the first. `COPYFILE_DISABLE=1`
suppresses the AppleDouble entries (`._name`), but bsdtar still writes each
attribute as a pax header — `LIBARCHIVE.xattr.*` and `SCHILY.xattr.*`, which
`tar -tzf` does not list and GNU tar reports as unknown keywords on extraction.
Measured the next day on the same project (2026-09-23): after the
`COPYFILE_DISABLE=1` fix shipped, the archives still carried
`com.apple.provenance` and, because the tree sits in a synced folder,
`com.dropbox.attrs`. A staging directory of ordinary files does not prove the
archive holds the same set, and neither does the flag that was supposed to fix it.
The converse holds too: `--no-xattrs` without `COPYFILE_DISABLE=1` drops the pax
headers but still writes the `._` members. Extracted with GNU tar 1.35 (2026-09-23):
neither setting — warnings and stray `._` files; `COPYFILE_DISABLE=1` alone —
warnings; `--no-xattrs` alone — silent, with stray `._` files; both — clean.

**How to apply:** Archive with `COPYFILE_DISABLE=1 tar --no-xattrs` — each
setting stops one of the two shapes (both bsdtar and GNU tar accept
`--no-xattrs`). Then **check the archive, not the flag**: make the release gate
list the entries and require exact equality with the distribution contract
(binary, README, license), refuse any `._*`, `PaxHeader` or `__MACOSX` entry,
and check that no entry's **pax headers** hold a key starting with
`LIBARCHIVE.xattr.` / `SCHILY.xattr.` (`pax_headers` in Python's `tarfile`).
Do not grep the decompressed stream: it matches file text too. A bundled
CHANGELOG that named the keywords got a clean archive refused at the release
gate (2026-09-23). List
with `tar --options 'tar:!mac-ext' -tzf`: macOS bsdtar folds `._` members into
the entry they describe when it lists, so a plain `tar -tzf` shows a clean list
and a `._` check over it can never fire. Compare the sorted list in the C locale
(`LC_ALL=C sort`); under a UTF-8 locale `abuse-lookup` sorts before `LICENSE`,
and a literal expected string refuses a correct archive. Prove the gate with a
fixture per shape, the `--no-xattrs`-only one included, read back first with a
reader that does not fold (Python's `tarfile`). A packaging claim that nobody's
gate can fail is how the first fix shipped believed. Signature/notarization checks and
archive-content checks are independent; neither substitutes for the other.
