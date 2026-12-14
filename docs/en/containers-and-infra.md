# Containers & Infra

Podman on macOS, and databases/rendering libraries inside containers. Each entry
follows **symptom → why → how to apply**.

---

## Podman & containers

### macOS + Podman Machine differs substantially from native Linux containers

**Symptom:** Live testing of a containerized tool hit multiple problems, all
rooted in the VM layer (Apple Hypervisor + virtiofs + gvproxy).

**How to apply (checklist):**
- **Unix domain sockets cannot cross virtiofs** (host agent sockets can't be
  passed into containers).
- gvproxy can retain ports — sometimes ports stay bound after the container
  stops.
- Build-time OOM: the default Podman Machine memory (~4 GB) can be insufficient;
  8 GB recommended.
- Services inside containers must bind **`0.0.0.0`** (`127.0.0.1` is unreachable
  from outside the VM).
- sshd does not pass Dockerfile `ENV` to child processes — put PATH etc. in
  `.profile`/`.bashrc`.
- macOS `sed -i` differs from Linux — use the `sed + mv` pattern.
- macOS `date -j -f` ignores timezone info — take epoch values directly.

### Don't pre-touch DuckDB files; bind-mount the parent directory

**Symptom:** Touching an empty file on the host before bind-mounting makes DuckDB
fail with `IOException: not a valid DuckDB database file`.

**Why:** DuckDB safely errors on 0-byte files — it cannot distinguish "empty"
from "corrupt".

**How to apply:** Place the DB file inside a work directory and mount **only the
parent** (`-v <host>/work:/work`). Let DuckDB create the file on first
connection. Write no pre-touch code.

### matplotlib (Agg) draws everything with the first valid font in font.sans-serif

**Symptom:** With `font.sans-serif: DejaVu Sans, Noto Sans CJK JP, ...`, Japanese
labels became tofu with `Glyph ... missing from font(s) DejaVu Sans` warnings.

**Why:** The Agg backend **locks in the first valid font found** — there is no
per-glyph fallback.

**How to apply:** Put the CJK font first:
`font.sans-serif: Noto Sans CJK JP, DejaVu Sans, ...`.
Noto Sans CJK JP covers Latin/digits/symbols too, so leading with it has no side
effects on English labels. Verify with `python -W error::UserWarning` rendering a
Japanese title without warnings.

### `podman ps --filter name=` is an unanchored regular expression

**Symptom:** a server looked a container up with `--filter name=tool-<id>`. Podman matched
`tool-gamma` against `tool-gamma2-…` and against the same id created under another work
directory (measured on podman 6.1.2: two throwaway containers, the bare name lists both, the
anchored one lists one). With one wrong hit a delete force-removed someone else's container;
with several, the "ID" came back as two lines and `podman rm` failed on it.

**How to apply:** always `name=^<regexp-quoted name>$`, built in one function. A unit fake that
answers every `ps` with one canned id cannot see a wrong name at all — give it a table of
containers and match the way podman does (unanchored regex), so that a missing anchor fails
the unit test, and keep one opt-in test that asks the real podman the same question.

### An image rebuilt from the same Dockerfile takes no security updates — through the layer cache and through the base

**Symptom:** a tool ships its Dockerfile inside the binary and has the user run `podman build`
locally. After a Debian security update, a forced rebuild left the vulnerable package in place
(measured on podman 6.1.4 with a digest-pinned `debian:12-slim`). Two causes stacked:

1. **The layer cache.** The Dockerfile text does not change between rebuilds, so the
   `apt-get update && apt-get install` layer is reused from the cache and apt never runs. After
   the CVE fix, a library the tool installs fresh (`libbrotli1`) was still the unfixed version.
2. **Packages already in the base image.** Even without the cache, `apt-get install <pkg>` does
   not upgrade dependencies that are already installed. zlib, liblzma, gnutls and others that
   the digest-pinned base contains stay at the digest's versions. In the image rebuilt without
   the cache, `apt list --upgradable` still showed a pending security update for `liblzma5`,
   which runs over the data under analysis.

**Why it is missed:** a digest pin is a decision to fix versions, so it is easy to accept "updates
become an explicit rebuild" and stop there. But the explicit rebuild itself updates nothing,
because of the two causes above. The rebuild command succeeds, so nothing looks wrong.

**How to apply:**
- Run rebuilds with `--no-cache`. Pin the function that builds the argv with a unit test.
- In the Dockerfile, run `apt-get upgrade -y` before the install. `export
  DEBIAN_FRONTEND=noninteractive` so it covers every apt call in the RUN (prefixing it to the
  first command does not carry to the rest).
- After a rebuild, confirm in a throwaway container (as root, with network) that
  `apt-get update && apt list --upgradable` lists nothing. That is the measurement that the
  updates were taken.
- Write in the ADR that the digest pins the Debian release, not each package version. The
  target tool (tshark, say) is also re-resolved from the archive on every rebuild.
- A `--no-cache` rebuild gets a new ID and leaves the previous image untagged. Mention
  `podman image prune` alongside it. If the build also adds a version tag (`:<version>`), an
  image built by an earlier version keeps that tag and prune does not remove it.
- **Never get "a rebuild takes updates" from unverified downloads.** The same day, a tag-based
  base (`python:3.12-slim`) was given `--pull=newer` and the pip packages floors only, so every
  rebuild took the newest of everything. Fixes arrived — and so would whatever any upstream
  published next, unverified, onto every user's machine. `~=` is no defence either (most
  malicious releases are new patch releases). After the user pointed this out, it became:
  - Pin the base by its multi-arch index digest (check with
    `podman manifest inspect <name>@sha256:<digest>` that it is an `image.index` listing amd64
    and arm64). No pull policy.
  - Generate, from a constraints file (`requirements.in`), a lock with every package
    (dependencies included) at one version and the SHA256 of every distribution (e.g.
    `uv pip compile --universal --python-version 3.12 --generate-hashes`), and install only with
    `pip install --require-hashes --no-deps -r <lock>`. A lock with one hash altered was refused
    ("THESE PACKAGES DO NOT MATCH THE HASHES"). Other architectures' wheels can be checked
    against the lock with `pip download --platform … --require-hashes`.
  - The only thing a rebuild may take on its own is Debian's updates (`apt-get upgrade`), whose
    signatures apt verifies. A new base or new pip packages arrive as a release, after the lock
    is regenerated and its diff reviewed.
  - Give libraries that fix only their newest line (Apache Arrow, Pillow) a floor in the
    constraints file. With `~=` even the next lock cannot reach a fix (`pyarrow~=18.0` could not
    leave Arrow 18's vulnerable Brotli, `Pillow~=11.0` a CVE fixed only in 12.1.1). So that a
    regenerated lock that breaks is caught, end the Dockerfile with a check that exercises the
    real uses (an I/O round trip) and fails the build. `pip check` misses incompatibilities with
    dependencies that declare no upper bound.
  - A project that has a `uv.lock` can use it directly: `uv sync --frozen --no-dev
    --no-install-project` verifies every hash in the lock (measured: a lock with one package's
    hash rewritten stopped with "Hash mismatch"). Do not use `uv tool install .`, which ignores the
    lock and resolves afresh (found in a Cloud Run image). **Do not build the project itself:** its
    build backend (`setuptools` and the like) is not in the lock and is fetched unchecked into the
    build-isolation environment. Run the package from its source on `PYTHONPATH` with
    `python -m <pkg>.cli`, behind a small wrapper for the command name — and set argparse's `prog=`,
    or usage says `cli.py`. `UV_PYTHON_DOWNLOADS=never` keeps uv from fetching any Python other than
    the base image's.
  - Tools that come as release files, not from a package manager (Go, Node.js, uv, gh, a
    vendor's native binary): replace each `curl … | sh` installer with the file that installer
    would fetch, at an exact version, with the amd64 and arm64 SHA256 copied from the author's
    checksum file into `ARG`s, and `… | sha256sum -c -` on the line after the `curl`. Put each
    download in its own stage (`FROM fetch AS <tool>`, final image `COPY --from`). Then
    `build --target <tool> --build-arg <TOOL>_SHA256_AMD64=000…` is a cheap wrong-hash test; make
    it require sha256sum's own "computed checksum did NOT match", not just a failed build (a
    network error also fails). `--platform linux/amd64` under emulation checks the other
    architecture's hashes against the real files.
  - Build the "pinned hash matches" test with `--no-cache`. A cached layer skips the `RUN`, so
    neither the download nor the check runs, and a status-only test passes on the memory of an
    earlier build (cclaude v0.6.0: the `": OK"` line was missing on the cached stages).
  - A config key that took a release line (`node_version = "24"`) cannot survive a hash lock: a
    version without its hashes cannot be honoured. cclaude v0.6.0 retired its version keys
    (ignored, with a warning naming the source to remove) and kept versions only in the
    Dockerfile; ask the user before changing such a key, it is a breaking change.

### When a published image is gone, rebuild the pinned release from official source — podman-compose stops silently on an unpullable image

**Symptom:** Bringing up an OpenCTI 6.7.4 development stack on Podman, nothing happened for 23 minutes (2026-11, a lookup tool for OpenCTI).
The MinIO image the stack pinned could no longer be pulled from Docker Hub or quay.io: the upstream repository was
archived on 2026-04-24 and its images removed. OpenCTI's current compose had moved to a community fork's `latest`.

**Why:** podman-compose did not surface the failed pull; it kept waiting for the dependent services. With no error and
no exit, it looks like a slow start.

**How to apply:**
- Watch start-up for container state changes and health, with a deadline. When it stalls, first check that the images
  were pulled (`podman images`, `podman manifest inspect`, the registry API).
- Do not substitute a community fork or `latest`. Build the pinned release from official source yourself: pin the base
  images by digest, and check that the fetched source is the commit the tag points at before building.
- For an annotated tag, GitHub's refs API (`git/ref/tags/<tag>`) returns the tag object's id. Verify against the sha
  from `commits/<tag>` — mixing them up fails the check on the right source.
- A healthcheck that relies on a client bundled in the upstream image (MinIO's `mc`) does not survive the rebuild.
  Replace it with the service's own liveness URL.

### Killing the local `podman exec` client leaves the command running inside the container

**What happened:** a time limit or a cancelled call had `exec.CommandContext` kill `podman exec`, on the assumption that this ended `execute_code`'s Python. It did not. Measured with podman 5 on macOS: SIGKILL to the local `podman exec <c> sleep 62` left `sleep 62` running in the container.
- A trap in measuring it: in `podman run … && podman exec … &` the `&` applies to the whole chain, so the PID is the wrapping shell's, and killing it leaves `podman exec` itself alive. Kill the `podman exec` process itself.

**Why:** the command runs as a process on the container's side (under conmon); the local `podman exec` only carries its streams.

**How to apply:**
- When the ctx ends first, end the command inside the container too: a fresh ctx (`context.WithoutCancel` plus a bound) sends `podman exec <c> sh -c '…kill…'`.
- An image with no `ps` or `pkill` still has `sh` and `tr`, enough to read `/proc/*/cmdline`. A name random per call in the command line (the script's) matches that call and no other. A child the code starts under another command line is not followed — say so.
- Commands that create or remove state (`podman run`, `podman rm`) are not killed half-way by a cancellation: let them finish (`WithoutCancel` plus a bound) and record what they made. Killed half-way, a container is left that nothing recorded and no shutdown cleanup stops.
- Run the integration test on the long-running runtime image. With one whose default command ends at once (alpine's `/bin/sh`) the container stops, the exec fails immediately and the test passes having checked nothing. Confirm it fails on the code before the fix.

### Killing the local `podman run` client leaves the container running — name it, and remove it with `podman rm -f`

**What happened:** a time limit, a query stopped at its row limit, and a cancelled call each had `exec.CommandContext` kill the local client of `podman run --rm`, on the assumption that this ended the analysis. It did not. Measured with podman 6.2.1 on macOS: a container whose client was killed was still running 10 seconds later, and `--rm` did not remove it when the client died. An analysis past its time limit keeps using CPU and can keep writing into a work directory that has already been removed.
- Stopping it has a trap of its own. A client killed about 100 ms after the start leaves the container "Initialized", and `podman kill` refuses it ("can only kill running containers"). `podman rm -f` removed it at every point tried (20, 100, 300 and 800 ms; measured).

**Why:** as with `podman exec`, the container runs on podman's side (under conmon); the local client only carries its streams.

**How to apply:**
- Give each run a random name (`--name <tool>-<random>`). After a run that was ended early, send `podman rm -f <name>` detached from the cancelled ctx (`context.WithoutCancel` plus a bound) — not `podman kill`.
- The previous entry's "do not kill `podman run` half-way" is the rule for a `run` that only creates state. When `run --rm` is the work itself (the analysis), letting it finish disables the time limit and the row limit. Kill the client and remove the container by name: what the rule protects — no container left that nothing recorded — the name protects.
- Confirm the removal for every way a run ends (normal, time limit, row limit, cancellation, cancellation right after the start) with an integration test against the real podman, and confirm it fails with the removal taken out.
- In theory a gap remains: a `podman rm -f` sent right after the client died can arrive before a create podman's service is still processing (inferred; not observed). If it remains, write it down.

### When a long-lived container's PID 1 ignores SIGTERM, every `podman stop` waits 10 seconds — remove a stateless container with `podman rm -f -t 0`, and look at the state of one found by name

**Symptom:** an MCP server ran its work by `podman exec` in a long-lived container per workspace, started on `sleep infinity`. Its exit cleanup (`podman stop`, then `podman rm`) went one container after another, so it took 10 seconds times the number of containers. The client ended the server in the middle of it, and containers were left Running or Exited. A workspace whose container was left stopped could not be used until it was deleted: the server found the container by name and attached to it, and every `podman exec` failed with 125 (`container state improper`).

**Why:**
- The kernel applies no default signal action to PID 1. `sleep` has no handler for SIGTERM, so as PID 1 it ignores it, and `podman stop` waits `StopTimeout` (10 seconds by default) before SIGKILL. Measured (Podman 6.2.1, macOS): `podman stop` 10.12 s, `podman rm -f -t 0` 0.19 s, `podman stop` on a container started with `--init` 0.08 s.
- `podman ps -a --filter name=` also returns stopped containers. `podman exec` enters only a running one, and answers 125 for a stopped or a missing one (measured).

**How to apply:**
- When the data lives on a host mount and the container holds no state of its own, remove it with `podman rm -f -t 0`: the wait protects nothing. `--init` works only for containers started from then on; `rm -t 0` works on the ones already running too.
- Run the removals of several containers side by side, with a bound on the whole.
- `podman rm -f` answered exit 0 for a container already gone (measured on Podman 6.2.1), so removing one container from two places does not fail.
- Before attaching to a container found by name, read its state (`State` in `podman ps --format json`). If it is not running, remove it and start a new one.
- When `podman exec` answers 125 in use, check the container's state. If it is not running, drop the handle and recreate it on the next call. Do not rerun the command by yourself: whether it ran part-way cannot be told. A script can exit 125 itself, so tell the two apart by the state.

Source: data-toolbox-mcp's bug report and ADR-0015 (2026-12).

### Do not judge a container shared by processes running side by side orphaned by its label alone — record the owner's PID and start time, read so every reader spells it the same

**Symptom:** an MCP server runs one process per client session, side by side on one Podman. Containers whose cleanup never ran (the server was SIGKILLed) need a sweep at start, but removing every container with the shared label also removes the ones other sessions are using. The owner was recorded as its PID and its `ps -o lstart=` start time, and an independent review then found that `ps` writes the start time in the caller's time zone. One process read `11:19:56` in the default zone and `02:19:56` with `TZ=UTC` (measured on macOS). A server started from a shell with another `TZ` would have judged a live owner gone and removed its containers in use.

**Why:**
- A recorded start time matches only when writer and reader produce the same spelling, and `ps -o lstart=` changes with the locale and the time zone.
- Linux procps prints `lstart` as a boot time derived from "now minus uptime" plus the process's start ticks (read from the procps and `/proc/stat` `btime` documentation; not measured by stepping a clock). If so, a clock step moves every process's `lstart`, and two calls may differ by a second.
- Whether a process lives can be asked of the OS with `kill(pid, 0)`: ESRCH means there is none, EPERM that there is one owned by another user.

**How to apply:**
- Give the owner labels the meaning "ends with its owner", written only by processes that want it. Never remove a container without them (one meant to stay, or one made before the mechanism existed).
- Judge in three values: alive, gone, unknown. Remove nothing on unknown (`ps` does not run, a label cannot be read).
- On macOS read `ps -o lstart=` under `LC_ALL=C TZ=UTC0`. On Linux read field 22 of `/proc/<pid>/stat` (ticks since boot) paired with the boot id (`/proc/sys/kernel/random/boot_id`); count field 22 from the last `)`, since the command name may hold spaces and parentheses.
- Remove by ID, not by name, so that a container just recreated under the same name is not caught.
- When a container found by name has no living owner, recreate it rather than attach: attached, another process's sweep removes it in use.
- Test on the real process table that the start time reads the same under another time zone; a fake process table cannot show the difference.
- If the start time is read once and kept, read it apart from the first caller's ctx: a cancelled call's failure would otherwise stay for the life of the process.

Source: data-toolbox-mcp's ADR-0015 and its independent review (2026-12).

## Virtual machines

### A real Linux guest with its own SPICE server runs under Podman on Apple silicon without nested virtualization

**What happened:** A macOS SPICE client had only a fake peer to test against. The
backend's own live harness needs a nested KVM guest inside Apple/container, which
needs an M3 or newer; the host was an M2 Max and the Podman machine exposes no
`/dev/kvm`. A native QEMU is no way out either: the Homebrew `qemu` formula has no
spice-server backend.

**What worked (spice-client ADR-0002, 2026-09-18):** Ubuntu 24.04's
`qemu-system-arm` + `qemu-system-modules-spice` inside the Podman machine, with
`-accel tcg`, boots a minimal arm64 guest fast enough to gate on: an Alpine 3.22
`linux-virt` kernel (9.6 MB) plus an 8.4 MB initramfs made from the `alpine:3.22`
image's own userland and a pruned module tree reached its init markers 4 s after
`podman run` (2 of 2 boots), and a real spice-server 0.15.1 delivered display
frames in the tens per second, cursor, and input acknowledgements to the client.
Both base images are pinned by digest; apt/apk package versions are recorded from
the built image rather than pinned, because stable repositories keep only the
current version.

**How to apply:**
- The Alpine virt kernel ships `virtio_gpu`, `virtio_input`, `drm` **and `evdev`**
  as modules; without `evdev` the guest has `/dev/dri/card0` but no
  `/dev/input/event*`, so injected keys vanish silently. `modprobe` them in init
  and wait for the guest to report that it is reading each event device before
  injecting: evdev does not buffer for readers that are not there yet.
- Build the guest inside the pinned container, not on the host: `apk add linux-virt`
  gives kernel and modules, busybox `depmod -b` re-indexes the pruned tree, and
  `cpio -H newc | gzip -n` makes the initramfs reproducible.
- Podman machine specifics carry over: QEMU binds `0.0.0.0` inside, the host
  publish is `127.0.0.1:` and an ephemeral port read back with `podman port`
  (gvproxy can retain a fixed port from an earlier run), and a `--rm` container
  under `timeout --signal=KILL` plus removal of a stale name at the next start is
  what actually bounds an interrupted run — a trap does not fire on SIGKILL.
- A per-run ticket goes to QEMU as `-object secret,…,file=` from a `0600` file
  under `~/.cache`, never as `data=` in argv where `podman inspect` shows it.

### Give a virtual machine the devices the product actually uses — a spare display head crashed the hypervisor

**What happened:** A test guest was given `-device virtio-gpu-pci,max_outputs=2`,
copied from an upstream harness that exercises a two-head layout. With a SPICE
agent running in the guest and a client connecting and disconnecting repeatedly,
QEMU dumped core (exit 139). It reproduced on `qemu-system-arm` 8.2.2 (Ubuntu
24.04) and 10.0.13 (Debian 13), so upgrading was not the answer. The application
under test presents a single display stream and never asked for the second head.
With `max_outputs=1`, eleven consecutive runs kept the peer alive
(spice-client, 2026-09-18).

**How to apply:** Copy a fixture's device list only as far as the product's own
usage goes; every extra device is surface the product never exercises but the
test can still die on. When a hypervisor crashes rather than erring, check the
exit status before the guest logs: a container started with `--rm` throws that
status away, so a fixture container should live until its owner removes it.

**When the product does need the unstable device, isolate it instead of dropping
it.** The same fixture later gained an audio device, because playback is a real
feature, and the crash came back: 3 crashes in 12 runs with the device against
0 in 18 without, and 2 in 5 on the newer hypervisor, so upgrading was not the
answer. What the crash needed was churn — many client connect/disconnect cycles
with the playback channel open. Splitting the run into two phases, the
churn-heavy suites against a device-free fixture and the audio check on its own
fixture with a single connection, was clean in 5 of 5 and then 4 of 4 whole
runs. Measure the rate before and after rather than declaring it fixed: both of
these were intermittent, and a single clean run proves nothing.

One more detail for audio specifically: a silent stream exercises the whole
path. The transport carries whatever PCM it is handed, so the guest can play
zeros and the client's packet counters still move, which keeps the machine
running the gate quiet. Verifying audio should not mean a laptop suddenly
emitting a test tone.

## macOS system (launchd, volumes)

### Never format a macOS volume as case-sensitive — Apple's own apps break silently

**What happened:** A Photos library lived on an external NVMe formatted as case-sensitive
APFS. `photolibraryd` pinned a CPU core for hours at a time, sometimes for tens of hours.
For a library of 19k photos the database had bloated to 6 GB, and of its 210k detected-face
records **98% were orphans whose referenced asset did not exist**. Repairing the library,
rebuilding the people data, and finally recreating the library from scratch all failed to
help. **Root cause took two days to find.** Every other device syncing the same data was
working normally.

**Why:** Apple explicitly states that a Photos library must not live on a case-sensitive
volume — files may not be found, which can cause data loss. APFS is case-insensitive by
default, but **case-sensitive is offered as a choice at format time**, which is the trap.

macOS has assumed case-insensitivity since the beginning, and software that does not
support it is common. Adobe Creative Cloud refuses to install on a case-sensitive volume
and Steam refuses to start. **An app that refuses outright is the lucky case** — Apple's
own apps do not refuse, they break quietly. The chain observed here:

```
case-sensitive volume
  → asset reference resolution fails ("unexpectedly has no asset", hundreds per minute)
  → records whose target cannot be resolved accumulate as orphans
  → derived records keep being generated from them, growing into the hundreds of thousands
  → the OS tries to deduplicate; cascading deletes plus extra fetches on save go O(n²)
  → the daemon pins the CPU while committing nothing to disk
```

**How to apply:**
- **Check before putting any Apple app library (Photos, Music, and friends) on external
  storage.**

  ```sh
  diskutil info /Volumes/<name> | grep 'File System Personality'
  # "APFS" = fine / "Case-sensitive APFS" = not supported
  ```

  Or verify empirically, by checking whether names differing only in case collide:

  ```sh
  touch /Volumes/<name>/.ctest_a
  [ -f /Volumes/<name>/.ctest_A ] && echo OK || echo "NG (case-sensitive)"
  rm -f /Volumes/<name>/.ctest_a
  ```

- **Do not choose case-sensitive when formatting** unless there is a concrete reason.
  It is needed for things like hosting Linux source trees verbatim; media storage does not
  need it.
- **Other devices behaving normally proves nothing.** Corrupted data can propagate to other
  devices through cloud sync, yet a device that has finished ingesting it keeps running
  without symptoms. Nothing surfaces in the UI either — counting rows in the database is the
  only way to see it.
- **Do not settle for a partial fix.** Moving one library off the volume leaves every other
  Apple library on it still violating the same rule. Revisit the whole volume layout.
- **Check for case collisions before migrating.** Moving to a case-insensitive volume makes
  names that differ only in case collide, and one of them is lost. Lowercase the paths, count
  duplicates, and confirm zero before moving.
- **As a general triage rule:** when several machines share the same data and only one
  misbehaves, the cause is that machine's unique conditions, not the data. **Always include
  the filesystem format in the checklist.** Asking "does this happen in any other
  environment?" before digging into symptoms narrows the search dramatically.

### launchd periodic jobs can be delayed or dropped, and there is no way to observe it

**Symptom:** A 30-minute launchd job (launching an AI-agent batch analysis)
had one firing skipped and ran an hour late. The unprocessed backlog grew,
stretching turn time and token consumption in a positive-feedback loop. A
post-hoc AI investigation could not determine the cause.

**Why:** Since OS X 10.9, launchd timers are coalesced for power efficiency
(firings can be delayed). Additionally, while a job with the same label is
still running, the next firing is **dropped** (not queued). There is no way to
tell after the fact which happened: launchd cannot be queried for the next
fire time and keeps no record of a skip. Once the unified log retention
(days) has passed, the trail is gone entirely.

**How to apply:**
- `LegacyTimers: true` in the plist disables coalescing (precise firing at
  the cost of power efficiency).
- If a job's run time can exceed its period, do not use launchd periodic
  execution — a firing that lands mid-run is silently dropped.
- For periodic tasks where "it did not run" must be observable, use
  [task-clock](https://github.com/nlink-jp/task-clock): it evaluates cron
  itself and records every fire as scheduled-vs-actual
  (`on_time` / `queued` / `missed` with reasons), keeping launchd only for
  KeepAlive residency.
- Give resident daemons `ProcessType: Interactive` to avoid background
  throttling, and structure the timing loop as a short-interval ticker poll
  instead of one long sleep-until-next-fire timer — under App Nap /
  coalescing the worst-case delay stays bounded by the tick interval.

### Never park a launchd daemon's binary inside someone else's lifecycle

**Incident:** a daemon installed from a GUI-bundled CLI wrote
`os.Executable()` — an .app-interior path — into its plist. Merely
quitting the app took the daemon down with it, and a running task was
killed mid-flight; the work was lost.

**Why:** launchd cannot spawn a program whose path has vanished, and even a
running daemon is destroyed by whatever owns that path: the parent app
quitting, a cask upgrade replacing the .app, `brew upgrade` deleting the
Cellar, a rebuild re-signing dist/. The lifetime of the path in the plist
becomes the lifetime of the daemon.

**How to apply:**
- Have install self-copy the binary into a **daemon-owned home** (e.g.
  `data_dir/bin/<name>`) and point the plist only there. Order:
  bootout → copy → write plist → bootstrap (replacing a running binary
  gets it SIGKILLed on signature change; a failed copy must not leave a
  plist pointing at nothing).
- A durable stop is `launchctl disable` + `bootout`. A bootout without the
  disable is silently undone by RunAtLoad at the next login; and since
  launchd refuses to bootstrap a disabled service, the start path must
  `enable` first.
- To keep a daemon stop from destroying child work, record pid + process
  start time (`ps -o lstart=`) in a registry **at spawn time**, and have
  the next daemon adopt processes that are alive with a matching start
  time. Stop-time bookkeeping cannot cover a crash; command-line matching
  yields false negatives after an in-run exec and false positives after
  pid reuse — the start time survives exec and always changes with reuse.
  Reference implementation:
  [task-clock](https://github.com/nlink-jp/task-clock)'s live-run registry.
  - Added 2026-12: read the start time so that writer and reader spell it the same. `ps -o lstart=` writes the caller's time zone (measured on macOS), and Linux procps' value moves with a clock step (inferred from its documentation). See "Do not judge a container shared by processes running side by side orphaned by its label alone".

### Leave launchd only to keep a process running — its timers count awake time, fold what was missed, and space restarts from the previous start

**Symptom:** before building a resident agent on launchd, how it treats a job was measured on one Mac (macOS 27.2, arm64, the logged-in user's domain; 2026-11).

- `StartInterval` (60 s) does not count time asleep: it ran after 16 s before sleep plus 45 s after waking, not every 60 s of wall time.
- `StartCalendarInterval` (every minute) ran the two minutes slept through once, on waking. How many were missed is not kept.
- A `KeepAlive = true` job that kept crashing was restarted every 10.0 s exactly. Killed with `kill -9` after about 25 s of running, it was restarted within the same second: the 10-second interval counts from the previous start.
- `KeepAlive = {SuccessfulExit = false}` did not restart exit code 0 and did restart 75. `bootout` delivered SIGTERM.
- launchd gives only a few variables (`HOME`, `PATH`, `SHELL`, `TMPDIR`, `USER` and the like); `PATH` is `/usr/bin:/bin:/usr/sbin:/sbin` (no Homebrew) and there is no `LANG`.
- During the DarkWake at the start of a sleep (about 20 s) the resident job kept running and the every-minute job started.
- Deleting the running binary's file and repointing a link (Homebrew's way of replacing it) left the process running, and the next start ran the new file. Overwriting the file in place killed it at once with `OS_REASON_CODESIGNING`.

**Why:** launchd's timers run on awake time and coalesce to save power, and keep no record (the entry above). Restarting through `KeepAlive`, on the other hand, was reliable.

**How to apply:**
- A resident process that starts things at set times reads the wall clock itself instead of using launchd's timers, and records missed fires with a count and a reason (asleep, stopped, not running). Go's monotonic clock stops in sleep, so its gap from the wall clock detects sleep.
- Keep "stopped" by ending with exit code 0 (`SuccessfulExit = false`), and end every other way (a SIGTERM from logout or `bootout` included) with a non-zero code so launchd restarts it. A process killed by force can still stay stopped if, once restarted, it reads that it was stopped and ends with 0.
- The resident process sets `PATH` and the language for its children. If it reads them from the login shell, take a fixed list of names that hold no secrets: the plist is readable by anyone.
- Wait a little after waking, so a short DarkWake does not start heavy work.
- Name the link that does not change with the version (`/opt/homebrew/bin/<tool>`) in the plist.

Source: measurements before designing an agent runtime's resident worker (2026-11).

### Check a resident agent on the real machine without touching the real state — swap the same job name in with a test HOME, and leave none of the callers' settings behind

**Symptom:** An entry point for "calls from outside" was added to a resident worker, and calls from a terminal, ssh, cron, a launchd job watching a file, and across a sleep were checked on the real machine (macOS 27.2, arm64, the logged-in user's domain, 2026-12). The real worker, configuration and state, `~/.ssh/known_hosts`, the crontab and `~/Library/LaunchAgents` were left unchanged. What was measured on the way:

- `launchctl bootstrap` of the test plist under the same name right after `launchctl bootout` of the real job was refused with `Bootstrap failed: 5: Input/output error`. Once `launchctl print` no longer showed the job, it went in. `bootout` returns before its cleanup ends.
- A plist outside `~/Library/LaunchAgents` loads with `launchctl bootstrap gui/<uid> <plist>` and ran as a `WatchPaths` job. `bootout` alone takes it out, and no file stays behind.
- Over ssh to the same machine, `-o UserKnownHostsFile=<a test file> -o StrictHostKeyChecking=accept-new` recorded the host key in the test file only.
- One line put in an empty crontab ran, and `crontab -r` made it empty again (`crontab -l` back to "no crontab").
- To call on waking, a background loop read the wall clock every 2 seconds and stopped on a jump over 30 seconds. It noticed in the same second as the wake (`Wake` in the pmset log). The loop also ran during the DarkWake at the start of sleep (about 20 seconds), so the jump measured was 101 seconds from the end of that DarkWake, not the whole sleep.

**Why:** A resident job is known by its name, so swapping it means "the same name, another plist". The callers' side (ssh, cron, a watching job) is where a check most easily rewrites the machine's settings, and a missed cleanup stays.

**How to apply:**
- Make a test directory and write there a plist copied from the real one with only `HOME`, the program's path and the log locations changed. `bootout` the real job, wait until `launchctl print` no longer shows it, then `bootstrap` the test one. To restore, `bootstrap` the real plist again and compare its SHA-256 with the one taken before.
- Before taking the real job out, read whether any real work would stop meanwhile (a configuration or runbooks present).
- Put the ssh host key in a test file and the watching job's plist in the test directory. Check that the crontab is empty before adding to it, and put it back once the result is in.
- Detect waking by a jump of the wall clock. Make the threshold well above the tick, and long enough to be crossed when a DarkWake splits the sleep; ask the user for a longer sleep ("2 minutes or more").
- Set the watcher before asking the user to sleep the machine (set after asking, it misses the wake).

Source: the real-machine check of an agent runtime's "calls from outside" (2026-12). The figures are measured. That `bootout`'s cleanup is asynchronous was seen once; how many seconds it takes was not measured.

### A display that tells alive from dead by a heartbeat needs a "just started" state — until the first heartbeat, only the earlier process's is there

**Symptom:** A resident worker writes a heartbeat file on a tick of one second, and the command that shows its state sets the pid launchd runs against the heartbeat to say "running" or "not responding". In the check on a real machine before a release, for about a second after the worker was started the display said "not responding (last heartbeat 0s ago)" and pointed at the command that stops it. The worker was in the middle of a normal start.

- It lasted about 1.3 seconds after a resume, and about 1.1 seconds after the restart a reload of the configuration causes.
- The command that moves the configuration to its new shape ended by telling the operator to reload and then look at the state. Typed one after the other as told, they met this display.
- The documents said that the display "can say 'not running' while the restart is waited for". That was written from reading the code, and the real machine showed something else. launchd started the `KeepAlive` job again within the same second, so the "not running" window was never seen.

**Why:** The first heartbeat is written on the first tick after the start. Until then what is on disk is the earlier process's heartbeat (another pid), or nothing. The judgement had two outcomes, "its own heartbeat is fresh" and "anything else", and the table of states and controls had no row for "just started". The display also gave the earlier process's heartbeat time as this process's last heartbeat: "0s ago, and not responding", a sentence nobody can act on.

**How to apply:**
- A display that tells alive from dead by a heartbeat tells three things apart: its own heartbeat is fresh (running); it has no heartbeat of its own yet and the process started a moment ago (starting); anything else (not responding).
- Make "a moment ago" the same length after which a heartbeat is stale. A process stuck in the middle of its start is then "not responding" after the same time.
- Ask the OS when the process started (`ps -o lstart=`, read with the locale and the time zone fixed). When that cannot be read, take the strict side (not responding).
- Do not put a value from a record another process left into the display as this process's. Say that it has no heartbeat of its own yet.
- List every entrance that uses the same judgement and correct them together. Besides the display of the state there were the answers of pause and resume, and the code that waits to see whether a change is in effect. The waiting code does not give up at once on a starting worker as "not running": it waits for the first heartbeat within the wait it already has.
- Before writing in a document what is shown right after an operation, measure it on the real machine with a small script that reads the state every 0.1 seconds. An order read from the code does not include how fast the OS restarts a job.

Source: the check on a real machine before a release of an agent runtime's resident worker (2026-12).

### Under launchd, touching a protected folder stops the call until someone answers — grant access under launchd while someone is there

**Symptom:** a program run by launchd that listed a protected folder (Documents, Desktop) without permission brought up a consent dialog, and the read did not return until it was answered. Left unanswered it had not returned after 3 min 53 s (longer was not measured). "Don't Allow" made it return `operation not permitted`, and from then on it failed in 30 ms without a dialog. TCC's log showed the dialog was for the binary's signing identifier.

**Why:** TCC asks about the responsible process, and a program launchd starts is its own. The same operation from a terminal is answered for the terminal app, which does not cover the program under launchd.

**How to apply:**
- A program that runs unattended and touches protected places should, while someone is there, have the same binary list those places as a one-shot launchd job, so the dialogs are answered. Trying it from a terminal grants nothing to the program.
- Give children a cap on one run anyway, for a dialog that still comes up.
- `tccutil reset <service> <identifier>` cannot remove the answer (it does not accept a binary's identifier that is not an app bundle); `tccutil reset <service>` without one clears every app's answers for that service. Use a throwaway identifier for tests, and report the records left behind.
- The answer holds along a child chain: with the access allowed for the program's identifier, the launchd job → a child it starts → a sandboxed shell that child starts read the protected folder with no new dialog (measured from a state where it was already allowed).

Source: measurements before designing an agent runtime's resident worker (2026-11).

### A supervised child outlives its supervisor, and leaves what it started — record at spawn, stop groups through their leader, and have the child watch its parent

**Symptom:** an agent runtime's resident worker starts each task as a child process (the runtime's own one-shot mode). Measured on macOS (2026-11): the one-shot child had no SIGTERM handler and died at once on SIGTERM, and on SIGKILL; either way the MCP servers it had started (each in its own process group) ended when their stdin closed, but its shell command (`bash` in a session of its own) was orphaned and kept running. On SIGINT the child cancelled its turn, which kills the shell's group, and nothing was left. Signals to the child's process group never reach the shell, the MCP servers or hooks, which lead groups of their own. A command the shell put in the background (`server &`) outlives the shell too, and a worker killed between starting a child and recording it leaves a child nobody tracks.

**Why:** a group signal reaches one group; children that call `setpgid`/`setsid` (as a hardened shell runner must, to keep the terminal out of reach) are not in it. Reparenting to launchd/init hides them from a walk of the supervisor's tree. macOS has no parent-death signal (`PR_SET_PDEATHSIG` is Linux only).

**How to apply:**
- Have the child take SIGTERM as the same cancel as an interrupt, so the normal stop path cleans up; keep SIGKILL for the backstop.
- Record what the child starts — pid, process group and start time — the moment a shell command starts (from the spawn site, not by polling: a shell that backgrounds something and exits within the poll interval is never seen), and look at the whole tree on an interval for the rest. Keep a record while its process lives, and a group leader's while its group has a member.
- Stop a group whole only through its recorded leader: while the leader is still that process (same start time), or after it has gone while the group still has a member — a group id is not reused while the group exists. Never signal the supervisor's own group. Signal everything else one by one, after checking its start time (`sysctl kern.proc.all` gives pid, ppid, pgid and start time without running `ps`).
- Stop what is recorded at the end of every run, not only on stop or crash.
- Record the run before starting the child, and have the child name itself (pid, start time) in the run's directory first thing; the next supervisor stops it from there. Have the child watch `getppid()` and stop itself when its parent has gone.
- Treat the record as a backstop: something a server backgrounds between two looks can still escape.

Source: the resident worker of an agent runtime, its measurements and two pre-release reviews (2026-11).

## Operations (logs, SSH, ports, config)

### rsyslog's logrotate config is a separate package — without it, only some logs grow unbounded

**Symptom:** On a server up for 2.7 years, `/var/log/messages` had reached 62 MB
and 606,000 lines and had never been rotated. `logrotate` itself completed
successfully every day, and logs such as `dnf`, `btmp` and `wtmp` were rotating
correctly.

**Why:** Recent rsyslog ships its logrotate configuration in a separate
**`rsyslog-logrotate` subpackage**. Without it there is no
`/etc/logrotate.d/rsyslog`, and only the five files rsyslog writes — `messages`,
`cron`, `secure`, `maillog`, `spooler` — fall outside rotation. Everything else
keeps rotating, so nothing looks broken.

**How to apply:**
- Check with `ls /etc/logrotate.d/rsyslog`; install `rsyslog-logrotate` if absent.
- To spot the symptom, run `ls -la /var/log/` and look for **a large log with no
  rotated siblings** (`.1` or `-YYYYMMDD`).
- An oversized log contaminates daily log-summary reports (see "Establish a log's
  timestamp semantics before drawing any conclusion about time" in testing).
- Installing it does not rotate immediately: with a `weekly` schedule the first
  rotation can be up to a week away. Force it if the switchover is needed now. If
  the long history is archived before the switch, keep the archive **outside**
  the summary tool's scan path (outside `/var/log`).

### Passing an individual config file to `logrotate -f` discards the global settings

**Symptom:** A forced rotation via `logrotate -f /etc/logrotate.d/rsyslog` ignored
`rotate 4` — the rotated file was deleted instead of kept.

**Why:** logrotate reads **only the file it is given**. Unless
`/etc/logrotate.conf` is passed, the globals declared there (`weekly`,
`rotate 4`, `create`, `dateext`) never apply, and the built-in defaults take over
(`rotate 0`, i.e. keep nothing).

**How to apply:** Pass `/etc/logrotate.conf` even for manual runs:

```
logrotate -d -f /etc/logrotate.conf     # dry run; -d changes nothing
logrotate -f /etc/logrotate.conf
```

Confirm `rotating pattern: ... (N rotations)` in the dry-run output before the
real run. `(no old logs will be kept)` means `rotate` is not in effect. The
systemd daily run uses `ExecStart=/usr/sbin/logrotate /etc/logrotate.conf`, so the
automated path is correct and only manual invocations hit this.

### An SSH liveness check locks out the checker itself on OpenSSH 9.8+

**Symptom:** While investigating a server whose SSH went unreachable every few
minutes — `ping` and DNS answering 100% of the time, SSH alone dead — storage I/O
hang was the working theory. The cause was **the reachability probe and retry
loop being used to investigate**.

**Why:** `PerSourcePenalties`, added in OpenSSH 9.8 and enabled by default in 9.9,
accumulates penalties per source address. The defaults:

```
crash:90 authfail:5 noauth:1 grace-exceeded:10
refuseconnection:10 max:600 min:15
```

A port check with `nc -z` disconnects without authenticating — `noauth`. A timed
out `ssh` is `grace-exceeded`; a killed one is `crash`. Repeated retries pin the
total at `max`, **blocking the source for up to ten minutes**.

**How to apply:**
- **It looks exactly like a storage I/O hang.** Tell them apart from sshd's logs:
  while a penalty is active no connection is recorded at all (packets never reach
  sshd). A disk-induced stall leaves entries such as
  `Timeout before authentication`.
- If SSH is a monitored service, add the monitoring source to
  `PerSourcePenaltyExemptList`.
- Running a retry loop during an investigation makes **the investigation itself
  produce the symptom**. Back off when connections start failing; penalties
  accumulate, so retrying without a pause only deepens the hole.

### Allocating an ephemeral port and binding it later is inherently racy — the fix is a bounded retry

**Symptom:** An integration gate that publishes a container on an ephemeral loopback
port failed once in three consecutive runs:

```
Error: something went wrong with the request: "listen tcp 127.0.0.1:41343: bind: address already in use"
```

It happened starting the phase-2 peer right after the phase-1 peer was stopped. The same
sequence passed many times before and after, so it was not a configuration error.

**Why:** Publishing an ephemeral port always leaves a gap between asking the kernel for a
free one and actually binding it, and nothing reserves it in that gap. A socket that just
left TIME_WAIT, or an unrelated outbound connection, can take the same number first. No
container runtime offers an option that closes the gap (pinning the port number closes
it but reintroduces collisions with the previous run's leftovers, which is a different
problem). This is a race that follows from the shape of the API, not a defect in an
implementation. Because it is rare, the usual outcome is a team learning to treat the
gate as flaky.

**How to apply:** Retry the start itself, a bounded number of times, taking a fresh
allocation on each attempt. Waiting for the same port is pointless.

- Gate the retry on the error text for **"address already in use" only**. Every other
  failure — missing image, bad argument — must surface immediately with its own status
  and message. Retrying all failures turns a real fault into "tried five times, gave up"
  and deletes the cause.
- Print one line to stderr when you retry. A silent fix hides the frequency going up.
- Remove the named container before retrying: a failed start can leave the name taken.
- The limit can be small; five was enough. On reaching it, fail with the last error text
  included verbatim.

### A default written into the config file at install time never receives later default bumps

**Symptom:** a containerized CLI tool moved its default Node.js from 20, which had reached end of life, to 24
(2026-10-25). Existing installs went on building with 20, the maintainer's own included.

**Why:** the install step copies a template only when no config file exists, and never overwrites one. The
template wrote `node_version = "20"` as a **live value**, and a config value wins over the default. So an
old version the user never chose kept overriding the new default.

**Why it is missed:** the release that changes the default passes its tests and builds. Checked on a clean
machine with no config file, it runs on the new default.

**How to apply:**
- Leave version keys in the template commented out. A value belongs there only when the user deliberately
  pins one.
- Warn when the effective value is older than the default. Say where to remove it, from whichever source
  supplied it (the config file or the environment variable). Compare numerically: as strings, `1.100` sorts
  below `1.27`.
- In the changelog of a release that bumps a default, say how to remove the line from an existing config file.
- Test on a machine that has a config file made from the old template. A clean machine hides this bug.
- The warning can only tell "older than the default", not "unsupported": an unsupported odd release line can
  be newer than the default. Do not make the tool judge support; keep the default on a supported line instead.
