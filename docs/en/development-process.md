# Development-Process Judgment

Lessons about **how to decide**, not how to build — rewrite vs refactor,
external contributions, ADR granularity, documentation practice. Each entry
follows **symptom → why → how to apply**. Prescriptive process (ADR-first, small
typed commits) lives in CONVENTIONS.md.

---

## Design & implementation decisions

### Consult the knowledge base at the decision point, keyed by mechanism name

**Symptom:** One session produced two GUI defects whose preventions were
already recorded (2026-09, a menu-bar GUI). (1) Asked for a user-resizable
panel, a grip-based workaround was built on MenuBarExtra, felt wrong, and was
scrapped — only then were the documented "resizable menu-bar NSPanel"
precedent and its two trap entries found. (2) Click-away: an entry stating
"a `.nonactivatingPanel` can miss resign events entirely; shown-only event
monitors are the established fix" existed and **had been read during that
same migration**, yet was not applied — the panel shipped once without
click-to-close.

**Why:** The consultation trigger was "at project kickoff". Reading the index
at the start does not survive to the individual design decisions that follow
(choosing a resize approach, designing the close path). Neither defect came
from missing knowledge — both came from **missing retrieval at the decision
point**. "Read but not applied" costs more than "never knew": the memory of
having read it produces a false sense of having checked.

**How to apply:**
- The trigger is **every design decision and every newly adopted mechanism**
  (not once per project). Search the knowledge base and the workspace memory
  by the mechanism's name (NSPanel, notarize, reload, cask, …) and read every
  hit before writing code.
- When porting from a reference project, read its CLAUDE.md / AGENTS.md
  **in full, before the code** — the traps are recorded there, not visible in
  the code itself.
- Do not stop at reading: state **which of the entries constrain the design
  at hand** before implementing.
- The binding norm lives in `.github/CONVENTIONS.md` §Consult and feed the
  knowledge base.

**Symptom:** A tool that was one 636-line main.go was faster to rewrite from its
spec than to refactor. Another tool, already split into files with moderate
coverage, only needed refactoring.

**Criteria for rewriting (consider when all three hold):**
- One giant file (600+ lines) with global state referenced directly from
  functions
- Extremely low test coverage (<10%), black-box tests only
- Untestable error paths (`log.Fatal` scattered outside main, hardcoded I/O)

**Rewrite procedure:** extract the spec (README + code + test expectations) →
architecture doc → move current code to `legacy/` → **keep testdata and expected
outputs** (regression guarantee) → reimplement → all regressions pass → delete
legacy.

### Before building a workaround, check whether upstream already fixed it

**Symptom:** Against a pinned vendored dependency's limitation, a custom
converter was designed and implemented — but upstream had landed **the exact
same fix five days after the pin**. Bumping the submodule three commits made the
custom work entirely unnecessary (and the custom version had a gap that crashed
rendering).

**How to apply:** When blocked by a dependency: (1) check upstream's latest /
issues / PRs first (grep `git log HEAD..origin/master`); (2) even a fresh pin can
trail a fix by days; (3) assess bump side effects via header diffs; (4) bump the
submodule pointing at upstream (no fork needed).

### Structural drift calls for restructuring from first principles, not minimal patches

**Symptom:** For information hand-maintained in four parallel places, the
minimal "consolidate the lists" patch was proposed — and pushed back with
"reconsider assuming a full restructure". The eventual restructure removed the
very source of the parallel lists, and the drift stopped.

**How to apply:** When "drift keeps getting observed" or "the same symptom
recurs across versions", present the target end-state in 2–3 sentences instead
of a minimal fix and ask for a decision. Restructuring costs are recovered in
maintenance savings — but full restructures need approval; don't do them
unilaterally.

### Scope a cross-cutting guide by the problem it guards against, not by what its members are

**Symptom:** An MCP tactics guide for not alerting the party under
investigation (2026-07) defined its scope as "every in-house MCP server". The
production servers (audio, video and image generation) have no place on the
axis it guards — who can see a query — yet they were in from the first
release. The following problems then came from that one line (2026-11):
- their triggers took room in the description
- call sequences inside one server crept into the guide
- a new production server had no tier to sit in, and its writing skill had
  no home

While fixing this, the definition of "strategy" was widened to keep them,
up to a general three-layer theory of tool guidance. The user stopped it
with "a strong sense that something is wrong", and the fix went back to the
original scope.

**Why:** A scope drawn by what things are (an MCP server, a CLI) admits
members that have no position on the axis the guide protects. With nothing
to say about them in the guide's own terms, their entries fill with the
details of using each one. A general theory added to justify the scope then
turns the mistake into an organization rule.

**How to apply:**
- When creating a cross-cutting guide (tactics, index, checklist), write in
  one sentence the failure it prevents, and scope it to what that failure
  involves.
- Each time a member is added, ask where it sits on the guarded axis; if
  there is no answer, it is out of scope.
- If a fix starts widening a definition so that existing members can stay,
  go back to how the scope was drawn.

### Don't change defaults for a minority complaint — rescue via opt-in flag

**Symptom:** A "the default implicit behavior hurt me" report prompted strict
fixes, but (a) existing users weren't hurting, (b) a complete fix was
structurally impossible, (c) the reporter was an expert who notices the issue
immediately.

**How to apply (triage):**
1. Check whether anyone besides the reporter suffers under the current default.
   Zero → opt-in is the leading option.
2. Is the behavior destructive (data loss/crash) or recoverable (empty result,
   instantly noticeable)? Recoverable → lean opt-in.
3. Is a complete fix feasible? If holes remain, make it opt-in and don't promise
   "smart" behavior.

Design shape: CLI flag + config field (CLI > config > default), **default stays
compatible**, and expose an enum of three states from the start (smart /
compatible / no automatic handling) — a single opt-out flag proliferates into
per-input-path flags. Leave a "why the default is X" paragraph in the README.

### Breaking changes: confirm users exist → present options → get approval

**Symptom:** A config restructure proceeded without raising compatibility, and
the user had to interrupt to ask. The reverse failure too: deprecation code was
implemented and then deleted immediately because "there are no users" — written
and thrown away.

**How to apply:**
1. **Confirm real users first.** Even for released software, zero users means
   zero compatibility code.
2. With users, stop before changing user-facing interfaces and present options —
   clean break / migration shim / examples-only change.
3. Write code only after approval. Never write the compatibility code first.

### Migrations and integrations go regression-tests-first

**Symptom:** In a library-integration migration, writing regression tests for
current behavior first allowed accurately classifying post-migration differences
as improvements vs regressions.

**How to apply:** Write tests for current behavior → migrate → triage failures
into improvement/regression → update expectations for improvements, fix
regressions.

### Build the budget into the design when the external API is a metered resource

**Symptom:** a design that polls an API with a hard daily call limit. Exceeding it
came back not as an explicit error but as **"Unauthorized" (401)** — that is,
**indistinguishable from a wrong token**.

**Why:** many metered APIs express exhaustion as an authentication failure. A
client that does not track its own spend will misdiagnose the outage as broken
configuration.

**How to apply:**
- **Count the spend durably.** Held in memory it is forgotten on restart, and a
  restart loop can walk straight through the limit.
- Default to a **budget below the limit**, leaving room for ad-hoc manual calls
  and for anything else using the same credential.
- **Refuse at configuration time**: derive the daily spend from "N devices ×
  interval" and have the diagnostic and install paths reject a schedule that
  would cross the budget, naming the value that fits. Far better than breaking
  quietly once it is running.
- Let the error type express "this may be exhaustion" (treat 401 as possibly
  rate-limited) and back off exponentially on it.
- Show **today's spend and the current schedule's projection** in the status
  output, so the number is visible before it becomes a mystery.

### Where two things could do the same job, prevent overlap with a conditional no-op, not a protocol

**Symptom:** both a resident daemon and a GUI app can collect the same data. The
naive design has the GUI check whether the daemon is running — which leaves all
of the detection, synchronisation and race problems in place.

**How to apply:** provide one operation meaning "**do this only if the last
result has gone stale**", and have both callers use it. If one of them is
already working, the data is fresh and the other call costs nothing; if neither
is, whoever calls becomes the worker. **Neither needs to know the other exists,
and there is no setting to keep in sync.**
- Where duplication is actually harmful (double writes, double billing), add an
  **exclusive lock** as well. Prefer a mechanism the kernel releases when the
  holder dies (`flock`) over a PID file, so a crash cannot leave it stale.
- Judge "is it running?" from **how fresh the data is**, not from which of the
  two is up. A display that believes in only one of them lies about being idle
  while the other is working.

### Rendering across a boundary: guarantee the same content, not the same bytes

**Symptom:** One renderer produced both the archived file and the delivered
message, on the reasoning that a single implementation cannot disagree with
itself. It could: the destination's dialect had no inline Markdown links, so
the archived file carried working links and the delivered copy carried none.
Adding a second dialect then broke the delivery splitter as well, because it
had been locating article boundaries by matching `## ` and `### ` — markup the
new dialect does not use — and started cutting items in half.

**How to apply:**
- A single renderer is worth keeping, but state the invariant as *the same
  content*. Give it a flavour parameter and assert per flavour that nothing
  load-bearing is lost (every URL present, every item whole).
- Prefer forms no converter can damage over forms that look better. A bare URL
  on its own line survives every dialect; an inline link is the first thing to
  be dropped.
- Never recover document structure by matching the markup a renderer chose.
  Have the renderer expose the boundaries (a list of atomic blocks) and have
  the consumer pack them. Anything else breaks on the next output format.

### A generated report's caveats must say what they change for its reader

**Symptom:** A digest's anomaly section ended with "this source's summary field
is not a summary of the article" — accurate, internal, and leaving the reader
with nothing to do about it. The section was mixing two audiences: notes for
whoever maintains the configuration, and warnings for whoever reads the output.

**How to apply:**
- Split by the question *does this change a conclusion the reader might draw?*
  What is missing, what was judged on thin evidence, what to verify elsewhere
  is a caveat. How a source behaves is maintenance, and belongs in the run's
  report to the operator.
- Make the schema carry both halves — what happened, and what it changes — and
  have the validator reject an entry without the second. An entry the reader
  can do nothing about buries the ones they can.
- Generated caveats need this too: "articles from X are missing and re-running
  will not recover them" is usable; "gap detected for X" is not.

### Eliminate candidates on the output contract before comparing them on accuracy

**Symptom:** Six candidate replacements for an existing component were compared
on accuracy. The most accurate had **half the error rate** of the incumbent —
and could not emit timestamps, so it could not satisfy our output format
(time-stamped segments). Nor could the runner-up. Had the accuracy table come
first, the recommendation would have been a candidate that cannot be used at
all. The one that could be used ranked mid-table on accuracy.

**Why:** Building a comparison invites starting with the most visible metrics —
accuracy, speed, size. But **a hard requirement is a yes/no, not a continuous
quantity**, and no amount of the latter revives a candidate that fails the
former. Reversed, the order costs measurement time on candidates that were
already out, and worse: an impressive number starts tempting you to see whether
the requirement could be bent.

**How to apply:**
- Put the **requirement columns to the left of the accuracy column**: output
  format, input length limits, licence, dependencies added, platforms supported.
- **Drop failing rows before measuring anything.** Keep them in the table with
  the reason — "why didn't you pick the accurate one?" is always asked later.
- Where a capability-query API exists, **test membership, not count.** One
  implementation advertised exactly one supported language while rejecting every
  language hint as unsupported; gating on `count > 0` walks straight into it.
- If only one candidate clears the requirements, that is the answer. The
  accuracy comparison shrinks to picking a variant within it.

### A fork inherits the reference project's *unapplied* lessons too — point the independent pass at the origin as well

**Symptom:** A sister tool was forked from an existing menu-bar GUI. The
independent verification pass flagged "when notification permission is
denied, nothing appears on screen and the toggle stays ON" (the counterpart
of a usage-accounting GUI, 2026-09). The defect existed in the origin; the
knowledge base already said "when denied, the UI must say so and offer a way
to the settings pane". The origin predated that entry, so it never applied it,
and the fork carried it over verbatim. The same pass also found a JSON field
the fork itself had added (checksum-mismatch count) that was decoded but
rendered nowhere.

**Why:** "Copy proven code" does not mean "copy code audited against today's
lessons". Reading the reference project's CLAUDE.md / AGENTS.md in full does
not reveal lessons it never applied. An independent verifier owes the origin
no loyalty, so "it was already like that" is not a reason to let it pass.

**How to apply:**
- When forking, explicitly include in the verification brief "lessons
  recorded after the origin was written" (use the dates in the knowledge base
  and memory to enumerate entries newer than the origin).
- A defect traced to the origin is fixed in the fork *and* filed against the
  origin — the symptom continues there otherwise.
- A field added to a contract but never rendered: grep for its consumers in
  the commit that adds it — the author is the one most likely to miss it.

### "It is slow because it is sequential" — measure by section; when the wait is round trips, batch before you parallelize

**Symptom:** An organization-wide health check took 2:39, and the explanation on hand was "it does
everything sequentially". Measured with a copy that stamped the time at each check, CPU use was
42%, and two thirds of the time was network round trips made one at a time (116 fetches, about a
minute; 92 release lookups, about 40 s).

**Why:** "Sequential" network round trips and sequential local work call for different remedies.
Most of the per-item lookups asked for facts that one listing call returns for every item at
once. Parallelizing the local work as well would have meant rebuilding the output order and the
tallies for a small gain.

**How to apply:**
- Before changing anything, measure time and CPU use per section. Stamping a copy of the script
  and running it on the same input leaves the original untouched.
- Replace per-item lookups with one listing when the listing answers them. Before switching, compare
  the old and new answers item by item on real data (here, all 92 agreed).
- Parallelize what can only be fetched per item (the fetches), and check what else writes the same
  resource once it runs in parallel (see "An umbrella's `git fetch` writes into its submodules
  too").
- Result: 2:39 → 0:53. What remains is local work at 84% CPU, and the parallelization that would
  need a rebuild was left out.

### Development that uses an API or a standard reads its documentation first — what conjecture fills in is where it breaks

**Symptom:** A Bluetooth sub-display (m5-notify-deck) was withdrawn after two
days in which its Bluetooth behaviour did not converge: listed by the Mac while
refusing to pair, asking for a PIN the device never showed, reconnecting right
after Disconnect. Its pairing refusal had "passed" the release gate and had
never once worked.

**Why (measured facts, and their reading):**
- Pairing and advertising were designed without reading the Bluetooth
  specifications (Core GAP and SMP, HOGP, HIDS) or Apple's guidelines. The
  specifications were fetched and set against each state 30 hours in; the
  deviations showed within hours.
- The refusal method was a conjecture from reading the library source and the
  stack's disassembly. Logging the events on the device showed that the
  library's default asks every connecting central to pair and that the refusal
  callback was never called (measured; details in embedded.md).
- The gate counted as a pass an observation that another mechanism (the PIN not
  displayed, the 10 s drop) produced as well — the very case of testing.md's
  "A gate that cannot name the layer it observes" and "When two defences cover
  one failure". The entries existed and were not consulted.

**How to apply:**
- A design that uses an API, a protocol or a standard reads its documentation
  first (specification, API reference, platform guidelines) and writes down
  what it relies on. No design or implementation on conjecture.
- What the documentation does not say, or whether an implementation behaves as
  documented (a library's defaults, a stack's callbacks, an OS's reactions), is
  observed on the device with the events logged before it is relied on. What
  reading the source yields is a hypothesis.
- Anything that talks to an OS as a device or a protocol endpoint writes its
  state machine (state × event → what the OS and the user see) with the
  specifications' support first. Taking on a role the OS manages, such as a
  keyboard, lists the OS behaviour that comes with it and decides whether the
  main purpose needs it.

### Stop on-device iteration at the second fix and return to the design — do not make the user the test harness

**Symptom:** In the same project, each round of flashing, a manual check by the
user and a patch added a mechanism (a pairing flag, a 10 s drop, a quiet state,
nameless advertising, switching IO capabilities). The user toggled Bluetooth,
re-paired and drove two Macs many times, and ended up worn out by the
complexity.

**Why:** Symptoms on a device look different every time, so "three of a kind →
fix the class" never fired. There was no stop condition.

**How to apply:**
- When a behaviour seen on the device (connection, pairing, reconnection, …)
  needs a second fix in the same area, stop and return to the state machine and
  the specification.
- Treat a test that has the user repeat manual steps as a sign of a design
  problem in itself.

### Do not go from the RFP straight to code — an unwritten practice drops out as the work follows the written rules

**Symptom:** A tool that takes suspicious mail apart and returns facts (2026-11,
unpublished) had its purpose and scope fixed by its RFP. The "plan" that
followed was a list of principles and a table of build steps; URL reading was
one row. Implementation began seven minutes after that plan was committed.
What to read and how far was decided in the triage of independent reviews,
each finding becoming a design change. "Every message is written by an
attacker" — a robustness rule for the reader — was read as "miss nothing a
browser would see"; every round added a defence (a work meter, per-document
allowances, a separate reading merged back, a re-read on exhaustion), and each
defence brought the next round's regressions. Six rounds did not converge and
the maintainer judged the project unrecoverable. A week earlier, a lenient
address reader in the same line of work had been rewritten after six rounds of
patches.

**Why:** The design step was a practice, never a rule (checked against each
repository's history). In 2026-04, projects wrote an architecture (decisions
with alternatives), a detailed design (packages, errors, test design) and a
development plan (Phase 1 = design, with completion criteria) after the RFP. In
2026-06 – 07 only decision records were written at the start; in 2026-08 – 09
no record preceded the first code; in 2026-10 – 11 there was only the RFP (and a
Phase 0 measurement). The organization's development-plan template read
"Phase 1: core functionality + tests", and the RFP skill's next step was
"proceed to scaffolding". Following the written rules faithfully skipped
design, so the skipping never surfaced as a violation and no check could see
it. Without a design, the review question "is there a hole?" always has an
answer, and every answer becomes design.

**How to apply:**
- After the RFP (the requirements) and before scaffolding or code, write an
  architecture (components, which carries each requirement, each one's
  contract, out of scope, decisions with alternatives), a detailed design (per
  component: inputs, outputs, procedure, bounds, error and hostile-input
  handling, test design) and a development plan (Phase 1 = design; completion
  criteria per step). Size them to the tool, but never skip them.
- Have an independent pass check the design against the requirements (every
  requirement to a component and back; what each component must decide is
  decided), and get the maintainer's approval before implementing.
  Implementation follows the design; a finding that asks for behaviour the
  design does not define is a design change request, not a defect.
- Do not read a robustness rule (do not break, bound resources, do not
  misrepresent) as a demand for functional completeness.
- When a practice that is being followed turns out to be missing from the
  rules, write it back where the work actually looks — the rules' templates,
  a skill's next step. Recording it as knowledge alone lets it drop out the
  same way again.
- Organization rule: [ADR-029](https://github.com/nlink-jp/.github/blob/main/adr/029-design-before-implementation.md).

### Do not design a platform around its first means — write the rules into the port contracts, and make the first means an example part that meets them

**Symptom:** A platform for a virtual workforce that runs around the clock
(2026-12, unpublished) had Slack as its first output. The design was written
as "what would Slack need": the bot's permissions, its history limits and how
replies and reactions come back went into the platform's sections, and
measuring Slack's permissions and history became a condition of approving the
platform design. On the maintainer's correction it was rewritten as a core
plus three connection ports (input, output, hands) (from the design
documents' revision record).

**Why:** Written around its first means, the platform cannot tell that
means's circumstances (its unit of permission, its rate limits, how its
return path works) from its own rules. Each new means forces a rethink of
which rules belong to the platform and which to the first means. And until
that means is prepared (an account, permissions, its terms checked) the
platform design cannot be approved, so the platform moves at the pace of one
means (inferred; after the rewrite the Slack measurements left the platform
design phase and moved to the phase before the first worker runs).

**How to apply:**
- Define the platform as a core plus standard connection ports (for example
  input, output and hands). For each port, fix the shape of its parts and its
  contract (what they receive, what they return, which credentials they hold).
- Write the platform's rules — how credentials are split, how the
  supervisor's identity is treated, not turning one's own output into
  stimuli, rate limits — into the port contracts, not into the section of any
  one means. They then apply the same way to every means.
- Describe the first means, in a section of its own (an appendix), as an
  example part that shows how it meets the contracts. Even a part shipped with
  the platform talks only through the contract and takes no shortcut into the
  core.
- Move measurements about a particular means (permissions, limits, terms) to
  the phase where that means is first used; they are not a condition of
  approving the platform design.
- A check: when a product name appears in a platform section, ask whether the
  sentence is an example of a contract or belongs in that means's section.

Origin: the design of a virtual-workforce platform (2026-12-19, rewritten on
the maintainer's correction).

### Changing a borrowed machine's state needs the change and its removal stated first — "harmless" is not a reason to leave it

**Symptom:** At the same project's withdrawal, the development Mac held Launch
Services registrations, Bluetooth permissions (TCC) and a keyboard-type record,
and the test machine (a MacBook Air used over ssh) held a signed app, its logs,
its registration and its permission. None had been announced or recorded; the
clean-up found them. The clean-up then failed on order — removing the
registration before resetting the permission (`tccutil` resolves the bundle id
through Launch Services) — an app placed in `/tmp` could not be resolved by its
id at all, and an AppleScript lookup meant as a check (`path to application
id`) launched the app (all measured).

**Why:** What could be done and what may be done were not told apart. A record
left behind can change behaviour for whatever later matches it, and a withdrawn
project leaves no trail to diagnose it by (the user's point).

**How to apply:**
- Trying files, `/tmp` included, is fine. Anything that changes a setting,
  registers something or has a permission granted (launching an app, TCC,
  defaults, login items, pairings) is announced first with a removal method
  checked to work.
- Record it when made; remove it at the end of the test and verify it is gone.
  For a macOS app: the permission, then the Launch Services registration, then
  the files.
- "The effect is limited" is not a reason to leave something.

### Verify a vendored patch by replaying it against upstream — hashes prove "unchanged", not "explained"

**Symptom:** A pinned upstream dependency was vendored with local patches, one per ADR.
Every vendored file and every patch file was pinned by hash and checked by a script. When
the time came to add a third patch, the two recorded ones no longer explained the
difference between the vendored tree and upstream. The check had been green throughout.

**Why:** Hashes pin one property: nobody edited anything without recording it. The patch
files are hashed too, but that says their contents did not change, not that applying them
to upstream produces the vendored tree. Those are independent properties, and checking
only the first lets a patch decay quietly into a description. The decay surfaces when the
pin is moved — exactly when the record is most needed.

**How to apply:** Actually **re-apply** the recorded patches to the pinned upstream and
require the result to equal the vendored tree.

- Read the files a patch touches from the patch's own headers, so adding a patch needs no
  change to the checker.
- Apply them in the **order** the upstream record lists. The order is part of the record.
- Fetching upstream needs the network, so this can be its own target rather than part of
  the offline test run — but run it before moving the pin.
- Past one local patch, split them one patch per decision (one ADR). Which decision needs
  which lines is the only handle you get when reconciling with upstream changes later.

### A local patch is part of the system under test — read your own diff before the dependency's code

**Symptom:** A file transfer through a dependency stalled partway. Reading the
dependency's implementation turned up a re-entrancy defect, which was fixed. It still
stalled. The third cause found was the real root. The first was in a local patch this
repository had applied two ADRs earlier: it returned early on a denied-permission path
and skipped unrelated work at the end of the same method.

**Why:** A local patch is the least-reviewed code in the repository. Upstream's tests do
not exercise it. Your own tests look at the feature the patch was for — the clipboard, in
that case. What the patch does to the **other responsibilities of the same function**
falls through both nets. Worse, it is filed in memory as "a small clipboard change", so
it is not a candidate when chasing an unrelated feature.

**How to apply:**

- The moment you suspect a dependency, **read your own diff against it first**, side by
  side with the pristine upstream file. Read the diff, not your memory of it.
- Check what the patched function does besides the patch's purpose. An early `return` or
  `guard` is the classic way to strand unrelated work at the end of a method.
- Expect several causes behind one symptom. A symptom that does not move after a fix
  usually means there is another cause, not that the fix was wrong.
- When you widen a patch, record that decision in the **current** ADR, not the original.
  When and why the patch grew is what the next person moving the pin needs.

### After a test joins a Wi-Fi network, clean up two places — Known Networks and the System keychain — and find Launch Services entries by bundle id

**Symptom:** Cleaning up after a test in which a Mac joined a device's setup Wi-Fi (one-time password)
(macOS 27.0, 2026-09-26, once):
- Joining added the network to Known Networks at once; when the device stopped its Wi-Fi the Mac rejoined its
  previous network by itself after ~11 s.
- `networksetup -removepreferredwirelessnetwork <IF> <SSID>` removed the entry without admin rights, but the
  "AirPort network password" in the System keychain (`/Library/Keychains/System.keychain`) remained. Deleting it
  took `sudo security delete-generic-password -a <SSID> -D "AirPort network password" /Library/Keychains/System.keychain`
  (run by the maintainer).
- When unregistering the test app, `lsregister -dump` also listed a **never-launched** build output with the same
  bundle id (the `.app` in `dist/`).
- An unprivileged process could not read the current Wi-Fi name (`ipconfig getsummary` shows it redacted,
  `networksetup -getairportnetwork` reports "not associated").

**Why:** The Known Networks entry and the password are stored separately (as observed). System Settings › Wi-Fi ›
Known Networks › "Remove From List" **removed both** (2026-09-27, macOS 27.0, measured once: neither the `networksetup`
list nor the System keychain had it afterwards). How the build output came to be registered is unknown (it may be
the per-build registration described in macos-gui, "Notification clicks resolve by bundle ID — resident apps must
enforce a single instance"). Later observations (2026-09-27, macOS 27.0): an `.app` that was only assembled, signed
and notarized — **never launched** — was registered; and an `.app` removed with `lsregister -u` was registered again
later without being rebuilt (it was running when removed, and the user quit it afterwards). Which action registers
them was not isolated.

**How to apply:**
- When telling users how to remove such a network, name System Settings' "Remove From List" (it takes the password
  too). `networksetup -removepreferredwirelessnetwork` leaves the password; follow it with the admin-rights delete.
- List both Known Networks and the System keychain in the clean-up, and confirm with
  `networksetup -listpreferredwirelessnetworks` and `security find-generic-password -a <SSID> <keychain>`.
- For Launch Services, search `lsregister -dump` by bundle id rather than the launched path, and `lsregister -u`
  everything it finds. **Count again after every build or release** (assembling alone registers, and removed entries
  can come back). Leave the copy the user installed (`/Applications` and the like).
  Verifying `.app` copies unpacked in temporary directories (`codesign`, `stapler`, `spctl`) also left registrations
  (2026-09-27, 19 of them). `lsregister -u` removes a path even after it is deleted; an `.app` whose directory had
  been deleted was later found registered again.
- Registrations from verification in temporary directories **pile up across sessions**. Search `lsregister -dump`
  by temporary-directory prefix too, not only by bundle id: on 2026-09-27 that found 19 left by six earlier sessions
  and Python temporary directories (every directory already gone). End each verification procedure with a step that
  removes the registrations it made.
- To log which network the Mac is on, use the address and router (`ipconfig getifaddr` /
  `ipconfig getoption <IF> router`) rather than the SSID, and never write other networks' names to the log.
- With wired Ethernet as the primary service, switching Wi-Fi to a test network does not cut the working session.

### No trace of use is not evidence of no demand — a feature that cannot be used is not used

**Symptom:** planning an engine to show mermaid diagrams as images in the terminal (2026-09), the mermaid
blocks in about 250 agent sessions were counted to decide the scope. There were 51, but checking where they
came from showed that every one came from requests to test the display ("show some diagrams to test the
rendering"); mermaid arising naturally during real work was close to zero. An independent verification pass
flagged "no evidence of demand". The operator's explanation ran the other way: they want diagrams, but the
current box-drawing text rendering is too poor to use, so they do not ask for them; once usable, diagrams
will go into their work instructions.

**Why:** usage records capture behaviour under the features as they are. When a feature works badly, users
route around it and stop asking. The gap in the records then measures the current feature's quality, not
the size of the need.

**How to apply:**
- Before using "no trace of use in the records" as a reason to reject or defer, check whether the feature
  was usable at all, and ask the person who holds the demand (the operator) directly.
- Count what comes from the records by provenance (real work / display-test requests / file writes) and
  state it as such. Samples from test requests can serve to choose the syntax to support, but not as grounds
  for coverage or demand.
- When the operator's explanation establishes the demand, record the decision and its reason in the RFP
  (if only the numbers remain, later readers will raise the same objection again).

### When porting a parser generator's grammar, port the lexer rules in order, not the documentation's prose

**Symptom:** mermaid's erDiagram and sequenceDiagram (jison) were ported to Go (mermaid-render,
2026-09). Every detail that "writing to the documentation" was expected to match came from the
lexer's nature instead: words such as `one` and `to` are never names in any case, `direction TD`
is two entities rather than a direction (the lexer has no TD), `#` cuts a message's text. An
independent review found more port mismatches: Go did not reproduce JavaScript's lookahead
backtracking (`participant Alice # …` was refused), the `\s` and `.` character sets differ, and
Go's `(?i)` folds `ſ` to `s`.

**Why:** a jison lexer takes the **first rule that matches** unless `flex` is set (not the
longest), appends `\b` to a rule ending in a word character, and `case-insensitive` applies to
every rule. JavaScript's `\s` includes Unicode spaces and its `.` also stops at `\r`, U+2028 and
U+2029. Go's regexp has no lookahead `(?=…)`, and JavaScript shortens a match until its lookahead
holds.

**How to apply:**
- Keep the rules as a table in the original order, with each exclusive state's scope. Reproduce
  the automatic `\b`.
- Spell out JavaScript's `\s` and `.` character sets. Write lookaheads as functions and reproduce
  the backtracking too.
- Check each ported matcher position by position against the original regular expression as an
  oracle, in a differential test.
- Keep surprising behaviour as the original has it. Before "fixing" one, check the original's
  source does otherwise.

### A regex tried at every token that reads to the line's end makes lexing quadratic — answer from per-line facts, and adopt the original's limit

**Symptom:** the same port tried ER's `.*direction\s+TB[^\n]*` at every token: 106 s on one 40 KB
line. The sequence lexer lowered the whole rest of the source for every name it matched: 23 s at
32,000 lines. A prefilter skipping lines without the word did nothing on lines with it. The first
fix still fell back to the original regex on lines ending in a bare "direction": 167 s at 48 KB.
Deeply nested blocks recursed until the stack overflowed, a fatal error that took the calling
process down (mermaid-render, 2026-09).

**Why:** a lexer tries rules at every position. A rule that reads to the line's end costs a line's
length per token: quadratic in the line. A leading `.*` rereads the same stretch at every shifted
position.

**How to apply:**
- Turn a rule that runs to the line's end into a function that gathers facts (occurrences, stops)
  once per line and answers each position by binary search. Lexing only moves forward, so keeping
  positions as "length remaining" makes the state safe.
- Keep both a differential test against the original regex and a timing test on inputs the
  original is slow on. The timing test also catches a fix whose branch still falls back to the
  original regex.
- Adopt the original system's limit (mermaid's `maxTextSize`, 50,000 characters) and bound
  recursion depth. The limits are a backstop; the fix is the complexity.

### Before building a tool, check whether it is "not visible" or "not installed" — and test its skill with an ordinary request, naming nothing, in a fresh session

**Symptom:** an agent kept reaching for headless Chrome, mermaid.js from a CDN or hand-drawn SVG to turn mermaid into an
image (2026-11). The first diagnosis was "our own engine exists but is not visible", and an MCP server, discovery by
name, steering by server instructions and user-scope registration were stacked onto the design. In fact no command on
PATH turned mermaid into an image: the engine was a library and its only command a debugging tool that was never
distributed — the earlier decision "no distributed CLI" was itself the cause. The session transcripts used as evidence
had also been misread, from the first request alone.

**Why:** inferring a mechanism's defect (discoverability) from a symptom (odd means) grows fixes shaped to that
inference. Whether the tool can run on this machine now is answered by one command, yet it is not asked first.

**How to apply:**
- When a missing tool is suspected, look first at `command -v` and at the past decision not to build or ship it.
- When session transcripts are the evidence, read up to what was said just before the fumbling, not only the first
  request.
- Once the tool and its skill are installed, start fresh sessions with ordinary requests that name neither the tool nor
  the trial — one scene the tool handles and one it does not. Count from the transcripts' tool calls whether the skill
  was loaded, whether the tool was used, and whether other means were reached for. Here both scenes loaded the skill
  first and drew with the tool alone, and the unsupported type ended in a question with choices.

### A rule that judges by its neighbours answers differently at the edges of what was read — and machinery to fix the edges changes the output even with the rule off

**What happened:** A rule was added at aggregation time over a list of recorded spans: "a no-input span of at
most ten minutes directly followed by an absence counts as the absence". The rule looks at the neighbouring
span, so a span straddling the start of the read looks shorter than it is, and a span just past the end is not
seen. The first draft of the design removed this by padding the read on both sides and clipping to the window.
An independent verification (the design against the existing code, one pass) found:
- The padding needed is longer than drafted (behind: the rule's limit + its confirmation time + the largest
  sample gap).
- Padding and clipping **change the output even with the rule set to 0**. The existing totals counted only "from
  the first to the last sample inside the window"; clipping newly counts the fractions at both ends and a sleep
  straddling the window's start.
- A span that looks short at the head of a read, once rewritten by the rule, fuses with its neighbour into "a
  long absence that is not there" and misleads another routine that uses such an absence as its marker (deciding
  how far back to read).

**Why:** A context-dependent rule over a windowed list lacks context at the window's edges. Machinery that
fills the gap touches the foundation — what is read and how it is totalled — so it changes behaviour
independently of the rule.

**How to apply:**
- If the edge disagreement is "rare and bounded", **leave it and record it in the design as a residual**. Here
  it arose only when the change fell exactly across a day boundary, and by at most the limit each time. Keep
  padding-and-clipping as a rejected alternative, with the reason.
- If you promise "turned off, the output is what it was", write **not touching the read window or how totals
  are taken** into the design as an item. The promise breaks in the read path, not in the pure functions' tests.
- At design time, look for any routine that uses the rewritten list as **a marker for a different purpose**. If
  there is one, have it judge on the list before the rewrite (and when the rewrite is one-directional, say which
  direction is the safe one).
- Before adding a rule where two copies of the same computation exist, **make them one, and first confirm the
  existing tests pass with their expectations unchanged and the rule not yet in**. A rule added to one copy makes
  two commands disagree about the same number.

### Accepting an id's prefix: a full id that finds nothing must not fall through to the prefix search

A cleanup command that took only full session ids was changed to accept a unique prefix, as the tool's resume flag already did. The new lookup ran in three steps: the exact id in the listing, the id as a directory name, then a prefix search. The independent review before the release found the gap between the second and the third. Older ids are timestamps, and two sessions started in the same second are told apart by a suffix (`20250101-120000` and `20250101-120000-2`). When the first one's directory was already gone, its full id missed both exact steps, matched the second as a prefix, and `--yes` deleted the wrong directory.

**Why:** a prefix search treats every input as the start of something longer. A full id is also the start of any id that extends it, so wherever ids can extend each other (a suffix, a version, a counter) a miss on the full id becomes a hit on a neighbour. The resume flag already guarded this — a well-formed id is looked up as that id only — but the new code copied the order of the steps and not the guard.

**How to apply:**

- When adding prefix matching to anything that names a thing to change or delete, check first whether the input is a well-formed full id. If it is, look it up as that id and stop: a miss is "not found", never a prefix.
- Port the guard together with the order when the behaviour is meant to match an existing lookup, and test the case where the full id is missing and a longer id it prefixes exists.
- Refuse a prefix when the listing it searched was truncated: the one match found may not be the only one.
- De-duplicate what was named: a prefix and its full id given together are one target, not two in the confirmation's count.

Origin: the work-directory cleanup command of two agent runtimes (2026-11).

### Review protections from a facts-only inventory and against the level already accepted — and count a setting's readers before "simplifying" it

**Symptom:** in an agent runtime, as an upstream fix was being taken in, the user asked whether the protections had grown excessive, and decided to review them, including what had shipped and the user's own decisions. The runtime had added 101 protections of its own, about 7,400 lines of implementation and 10,300 of tests (estimated from per-function line counts).

**What it showed:**
- Most were sound (robustness such as cleaning up child processes and handling the clock, the core safety of unattended runs, fixes for harm measured on the machine).
- The excess came in one shape: **a check whose harm needed narrow preconditions, or the operator's own configuration, hardened again at every review finding.** The placement check of a notification command the operator configures grew through eight findings to links, hard links, directories and system files, while hooks and MCP commands, which also run with the user's rights, had no placement check at all.
- **A proposal to simplify can add code.** Making a required setting optional turned out, under review, to need a "not set" branch in about ten places (writers, drafting, a command's form, a count check, displays) to gain one line; it was withdrawn.

**How to apply:**
- Start the review from **a facts-only inventory with no assessment in it** (for each protection: what it prevents, the harm's preconditions and their basis — measured, code, inferred — where it is stopped, overlaps with other layers, code size, effect on use, history). An inventory that states verdicts pulls the assessment toward them; having another worker build it keeps the author's defence out.
- Measure against **the level already accepted**, not against perfection: if hooks and MCP commands running with the same rights have no placement check, a notification command has no reason to be held tighter.
- Before fixing a finding with narrow preconditions, set "who, holding what, gains what" against that level. Writing the line into the design lets later findings of the same shape stop there.
- Give a revision that removes protections an independent pass too, but **do not ask it for new protections**: only for what removing breaks, heavy harm the line cannot explain, and documents left unfixed.
- Before deciding to make a setting optional or to drop it, count the code that reads it.

Source: an agent runtime's review of its protections (2026-12).

## Bulk & mechanical changes

### Verify "identical generated output" mechanically before sweeping vendored templates

**Symptom:** A template change was about to be mass-copied to 69 repositories
"because it's mechanical" — and was challenged: a conversion job that never
checks each project works is not acceptable. Writing the verification script
proved byte-identical old-vs-new output for 67 repos — the first actual grounds
for safety.

**How to apply:**
1. Run each repository's real generation command under old and new templates and
   diff (contrive dummy inputs to avoid full builds).
2. Sweep only after all-match (dry-run → apply). Exclude repos with detached
   HEADs or local changes.
3. Re-verify + org health check after the sweep.
- Pitfalls: archived repositories can't be pushed and drift forever — use the
  hosting side's archived state as truth and exclude them. Duplicate checkouts of
  one repo cause double commits.

### Absence of findings is not success — prove the checker ran

**Symptom:** Three shapes of the same failure in one day. A linter that had
been panicking for weeks hid the fact that six repos had no lint config at all
— "no complaints" read as "clean". An automated errcheck fixer reported "0
findings", which was actually "the build broke, so the linter found nothing".
And a 15-repo release was reported complete with the tap-update step silently
skipped — nothing failed, because nothing had run.

**Why:** A gate produces two kinds of silence: "checked and clean" and "never
checked". They are indistinguishable in the output unless something forces the
distinction, and every mechanical loop that reads only the finding count will
mistake breakage for progress.

**How to apply:**
- Pair every "0 findings" with evidence the finder executed: build + tests in
  the same loop (a fixer that edits code must gate each pass on `go build`),
  the checker's own exit status, and a before-count that makes "50 → 0"
  meaningful in a way "0" alone is not.
- After any mechanical sweep, audit the *whole* result surface — build, tests,
  lint — not the metric the sweep optimises. The sweep's own success number is
  the one number it can corrupt.
- For multi-step procedures, completeness comes from the authoritative
  checklist, not from the absence of errors: enumerate the steps and tick them
  against the canonical document, because a skipped step fails silently by
  construction.

### Changing a boundary invariant means dispositioning every consumer

**Symptom:** A second writable root (a per-session work directory) was added
beside the project directory. The sandbox profile, the file tools, the system
prompt, and the status display were all updated — but the auto-approve risk
ladder still judged "outside the project" against one root, so every
work-directory write cost a model review or a human prompt (three cases in the
first field transcript, one spending 1,871 tokens to reach the wrong answer).
Fixing the ladder and re-applying the lesson turned up one more consumer: the
`@`-reference resolver.

**Why:** An invariant like "the writable universe is the project directory"
is not stored in one place — it is re-implemented by every consumer that ever
asked "is this path inside?". Updating the producers of the new boundary
(sandbox, tools) feels complete because those are the components being built;
the stale consumers keep working, silently, against the old boundary, and each
one surfaces later as its own confusing bug.

**How to apply:**
- The invariant lives wherever its identifier is consumed: `grep -rn
  projectDir` (or whatever encodes the boundary) and list every hit **before**
  shipping the change.
- Disposition each consumer explicitly — change it, or record why it stays
  (an @-completion that stays project-scoped is a decision worth one comment;
  an undispositioned consumer is a latent bug).
- Write the disposition list into the ADR. The field bug class here is not
  "wrong code" but "component nobody re-asked".
- Reasons and audit lines that name the boundary must follow it: recording a
  work-directory write as "inside the project" — or refusing with a message
  that claims a root that does not exist — turns the audit trail false.

### A linked worktree breaks in a repository that needs `core.worktree`

**Symptom:** A task was dispatched into a fresh `git worktree` inside a
submodule. In the new worktree every tracked file showed as deleted and the git
directory's own contents (`HEAD`, `config`, `hooks/`, `index`, `info/`, `logs/`)
showed as untracked. The main checkout was untouched and healthy.

**Why:** A submodule's git directory lives outside its checkout, so it *must*
carry `core.worktree` — a path relative to the git directory. Enabling
`extensions.worktreeConfig` without migrating `core.worktree` into the main
worktree's `config.worktree` leaves it in the shared config, where every linked
worktree inherits it. The same relative path then resolves from a different
base:

| resolved from | lands on |
|---|---|
| main gitdir `…/modules/<name>` | the checkout ✅ |
| linked gitdir `…/modules/<name>/worktrees/<wt>` | the git directory itself ❌ |

The work-tree root becomes the git directory, which is exactly the symptom.

**How to apply:**
- The condition is **not** "it is a submodule" — it is
  `git config --get core.worktree` returning anything. A standalone repository
  with the same extension enabled is fine, because it has no `core.worktree` to
  inherit. Check that before dispatching work into an isolated worktree.
- A fresh submodule does not reproduce it: `git worktree add` alone is harmless.
  The breakage needs the extension enabled without the migration, which is what
  the isolation tooling does.
- Recovery: `git worktree remove --force <full path>`, delete the leftover
  branch, `git config --unset extensions.worktreeConfig`, then **prove** it by
  creating one worktree and checking `git rev-parse --show-toplevel` before
  removing it again.
- Sweep for residue across the org: `grep -l worktreeConfig */.git/modules/*/config`
  and a `find` for orphaned worktree directories. Registration and directory can
  outlive each other in either order.

### Bulk renames process longer identifiers first

**Symptom:** Running `register-object` → `register_object` first mutated
`sandbox-register-object` into `sandbox-register_object`, so the later
replacement found nothing — a silent rename gap.

**How to apply:** Sort targets by length descending (if one identifier is a
substring of another, the longer goes first). Finish with a grep for the old
pattern to confirm zero remnants. Separator swaps (kebab → snake) collide most
easily.

### Do not let parallel subagents use `pkill -f` — they stop each other's processes

**Symptom:** A pre-release independent review ran as three subagents in parallel, each starting and
exercising the same binary (an MCP server). One cleaned up with `pkill -9 -f <binary name>` and
stopped a process another agent was in the middle of testing (observed once, 2026-11-04). The agent
that lost its process then had to tell that failure apart from a bug in the subject.

**Why:** `pkill -f` selects by matching the command line. Parallel agents start the same binary under
the same name, so a name cannot tell which process is yours.

**How to apply:**
- In the brief for parallel agents, write: "stop only the processes you started, by their PID; do not
  use `pkill` or `killall`".
- Give each agent its own scratch directory too.
- When a test sees an unexplained exit, suspect the parallel work first.

### Don't split a move onto a shared library into one independent agent per consumer — write the shared plan first, then do it in one place

**Symptom:** Moving four tools onto a new shared mail-parsing library was handed to a separate agent session per
tool, "each at the tool's own judgment" (2026-11). Two tools whose code had been byte-for-byte identical ended up
judging by different policies, and two tools whose output had been identical ended up printing different JSONL.
Half the tools kept their own formatting and so did not use the spoofing fix the library provided. Consumers were
released before the library's fixes, one of them twice in a day, and a session inside a sandbox created the tag and
the release before stopping at signing, publishing a "Latest" with no assets. All four were reverted to before the
library and the move was redone.

**Why:** Spreading the decisions without a shared plan breaks what comes in pairs (identical code, identical
output). The irreversible steps were delegated without checking that the environment could finish them (signing,
notarizing).

**How to apply:**
- Before the move, write the shared plan as one document: the library APIs every consumer must use (no reimplementing
  them), the judgment and output shapes, and pairs kept identical as pairs. Ask the owner the open decisions first.
- Fix the library's defects first and release it; release each consumer once, after. Write no workarounds in the
  consumers.
- Implement and release in one place, in order. Use subagents only for read-only independent review, and check the
  pairs there (compare the files that should be identical).
- Before the irreversible steps (pushing the tag, creating the release), check with a local tag that signing,
  notarizing and the asset checks all pass.

### Rewrite locals into struct fields from the type checker's resolution of each reference — not by text substitution

**Symptom:** to split a function of about 1,900 lines, the locals rewritten after startup and the locals its closures read — some forty — moved onto the fields of one struct. They had 758 references. The first receiver name chosen, `s`, was used about a hundred times in the same function for something else (`func(s string)` and the like).

**Why:** text substitution cannot tell a variable from another of the same name: a closure parameter, a declaration in an inner block, a key in a struct literal, a field of another value. The type checker has resolved which variable every identifier denotes.

**How to apply:**
- In Go, load the package with types (`golang.org/x/tools/go/packages`), and from `types.Info.Defs` and `Uses` select only the variable of that name declared directly in the function (`Parent()` is the function's scope). Rewrite its uses from the end of the file backwards.
- Handle declarations by form: delete `var x T` without a value; turn `x := v` into `recv.x = v`; and for a `:=` whose left side also declares a new local, have the tool report it and fix it by hand (4 of 758 here).
- Pick a receiver name that the function never uses.
- When a closure becomes a method, fields are read when it is called, which keeps the closure's read-at-call meaning. A method value (`recv.f`) binds its receiver when it is taken; with a pointer receiver it follows later rewrites.
- Around every step, check that it type-checks and that the behaviour characterization still matches (testing.md, "Before restructuring a large function, record what the whole thing does as a characterization").
- **If text substitution touched the rewrite even once — cleaning up old names left in method declarations and comments — compare the string literals before and after.** Such a regex reached two refusal messages ("cannot draw inline images" became "inline fe.images", "no screen" became "no ld.screen"). No scenario called them, the characterization still matched, and the change shipped in one release. Extracting every string literal of both versions with a parser, sorting them and diffing shows every changed message. Add a test that refuses a literal naming a local.
- A characterization judges only the paths its scenarios take. Record which paths it does not cover — a sandbox, an outside server, a resume — and keep what was checked by reading apart from what was compared.

Origin: restructuring the session assembly of an agent runtime, and its pre-release review (2026-11).

## External contributions

### Mine legitimate signal even from PRs you reject

**Symptom:** An AI-agent-generated PR bundled several changes plus the agent's
internal files — close-worthy — but contained **three legitimate hardening fixes
and a real bug report**. These were cleanly reimplemented and shipped.

**How to apply:**
1. Close with concrete reasons (scope mixing / AI artifacts); ask for splits of
   bundles.
2. Evaluate security/stability fixes and bug reports independently of the
   rejection; **rewrite adopted ones from scratch** (never copy PR code), with
   your own tests and rationale.
3. Credit adopted reports in commit messages and issues; close the loop
   afterwards ("your report shipped in vX.Y.Z").
4. Reporters are usually sincere — don't treat them as adversaries.

### When outside PRs keep breaking the same rules, check that the rules are written anywhere before closing the next one

**Symptom:** Three outside pull requests arrived in five months, and none could be taken as sent:
several changes bundled into one, an AI agent's working files committed, CI (GitHub Actions) added to
an organization that deliberately does not use it, no tests and no documentation. Each was closed with
reasons, and nothing stopped a fourth from arriving in the same shape. On inspection the organization
had no `CONTRIBUTING.md` and no pull request template, and the two repositories that had their own
guide described building the tool (nlink-jp, 2026-09).

**Why:** Contributors can follow only the rules they can see. "One change per pull request", "no CI"
and "outside code is re-implemented by the maintainers, not merged" can be the maintainers' consistent
practice and still not exist for a contributor if they are written nowhere. A contributor who does not
know the last one does a whole piece of work that the policy will never merge.

**How to apply:**
- Put `CONTRIBUTING.md` and `PULL_REQUEST_TEMPLATE.md` at the root of the organization's `.github`
  repository (which must be public). GitHub shows them for every repository that has none of its own
  (GitHub documentation, "Creating a default community health file"). Do not copy them into each
  repository — the default also reaches repositories created later.
- **State how contributions are taken in, up front** (for example: outside pull requests are read as
  proposals, and wanted changes are re-implemented by the maintainers with credit). Say that issues come
  first. There may be fewer pull requests; contributors waste less work.
- **A repository with its own `CONTRIBUTING.md` does not show the organization default** (same
  documentation). Give such a repository one line linking to the organization's policy, and do the same
  in any repository that writes its own guide later.
- Check the result with `gh api repos/<org>/<repo>/community/profile`: `files.contributing` and
  `files.pull_request_template` return the organization default's URL for a repository without its own
  files (measured).
- Writing the guide makes policies explicit that were only the maintainers' habit (here, "no CI" and
  "no outside code shipped" had been written nowhere). It doubles as an inventory of unwritten rules.
- Related: "Mine legitimate signal even from PRs you reject" (handling a pull request that arrived).
- Write down **not only "add tests" but also "run the whole test suite and make every test pass before
  sending" and "say how you checked it (what you tried and what you did not)"**. With "add tests" alone,
  a pull request arrived whose existing tests did not even compile, carrying a feature checked only in
  the contributor's own two languages (vetting instant-translate PR #1, 2026-09). Give the pull request
  template a "how this was tested" section.

### Vet an outside PR without merging it: export it and only compile — after checking what runs at build time

**Symptom:** A closed outside pull request (six features in one) was vetted afterwards for quality and
danger. Without taking it into the repository, the review found nothing malicious, but **its existing
tests did not even compile** (a property added without a default left the tests' initialisers short of
arguments), and its language filter passed identifiers the recognizer does not know, stopping detection
for those languages (measured) (instant-translate PR #1, 2026-09, macOS 27.0 / Swift 6.4).

**Why:** Reading the diff tells you neither whether the tests were run nor whether the change works.
Merging or branching the PR dirties the working tree or the submodule state. And "just building" still
runs the contributor's code on your machine if the PR changed anything that executes at build time —
the package manifest, build plugins, the Makefile, scripts.

**How to apply:**
- **Look at the scope first.** `gh pr view <n> --json files`: check that the manifest, build plugins,
  Makefile, scripts, CI configuration and signing or entitlement settings are untouched. If any changed,
  read that diff before building.
- **Grep the added lines for risky calls** (network, file operations, process launch, dynamic loading,
  keychain, external URLs). Grepping the diff's `+` lines narrows where to read.
- **Export instead of merging.** `git fetch origin pull/<n>/head`, then
  `git archive FETCH_HEAD | tar -x -C <scratch dir>`. Create no branch and no worktree (worktrees have
  broken submodules).
- **Build the app and compile the tests, but run nothing** (for Swift, `swift build` and
  `swift build --build-tests`). Here that settled that the tests had never been run.
- Check suspected behaviour with **small verification code of your own**, not by running the PR (here:
  feeding the recognizer the same kind of input the PR would).
- Report findings as confirmed (compiled, measured, or plain in the code) or inferred (needs running to
  settle).
- Related: "Mine legitimate signal even from PRs you reject"; "When outside PRs keep breaking the same
  rules, check that the rules are written anywhere before closing the next one".

### Judge a feature proposal by the scope you defined — "other apps have it" is not a reason

**Symptom:** A lightweight translation app received an outside pull request adding a "read the translation aloud"
button. The only reason given was that it is "a common feature in many translators"; no situation of use was
named. The maintainer declined: "other translators having it is not a reason", and "the app is defined as a way
to get a translation quickly; loading it up with features was never the intent" (instant-translate PR #3, 2026-09).

**Why:** Accept "others have it" and every feature has the same reason, and the app drifts from its definition.
The scope question comes before whether a use case is good. And if the scope is not written in the README, the
person proposing cannot know it.

**How to apply:**
- Judging a proposal, first ask **whether it falls inside the defined scope (RFP, ADR)**. If not, decline even a
  reasonable use case. Answering with "scope" gives the same answer to every proposal of that kind.
- If users may still need it now and then, **check whether a built-in OS feature covers it and point to it**
  (here: select the translation, right-click › Speech › Start Speaking, confirmed by hand in the panel).
- **State the app's scope at the top of the README** ("deliberately small; features beyond that are left out on
  purpose, even where other apps have them"), so it is known before anyone proposes.
- Make the reason for a proposal — the situation of use — something discussed in an issue before code (see "When
  outside PRs keep breaking the same rules…").

### A fork shipping binaries under upstream's name: separate licence from etiquette, and ask with technical reasons

**Symptom:** A fork of an MIT-licensed app published prebuilt binaries with upstream's README, app name and bundle
ID (`jp.nlink.instant-translate`) unchanged, versioned by appending a digit to upstream's versions (v0.3.1.1,
v0.4.1.1, v0.4.1.2). The fork had issues disabled, so there was no place to reach its owner (instant-translate,
2026-09).

**Why:** MIT only requires keeping the copyright and permission notice, and the fork kept it — **this is not a
licence violation**. The problem is etiquette, and its harm can be stated technically (the first two points are read
from upstream's code and the local settings file, not measured with the fork installed alongside):
- This app keeps its settings in a domain named after the bundle ID
  (`~/Library/Preferences/jp.nlink.instant-translate.plist`, readable with `defaults read jp.nlink.instant-translate`).
  A fork with the same ID shares settings with the upstream build, and each overwrites the other's.
- Its single-instance guard is `LSMultipleInstancesProhibited` plus a startup check for a running app with the same
  bundle ID (`NSRunningApplication.runningApplications(withBundleIdentifier:)`). With the same ID, upstream and fork
  count as "the same app", and one of them will not start.
- With upstream's README unchanged, bug reports about the fork arrive upstream, and a version with an extra digit is
  hard to tell from upstream's.

**How to apply:**
- First **check the licence's conditions and settle whether it is a violation**. If it is not, write a request, not
  a demand. `gh repo view --json licenseInfo` came back empty for the fork; read the verdict from
  `gh api repos/<owner>/<repo>/license`, or compare the sha of `contents/LICENSE` with upstream's.
- Make the request **concrete steps with technical reasons**: an unofficial-build notice and a link upstream at the
  top of the README; a changed `APP_NAME` and `BUNDLE_ID` (to avoid the settings and single-instance collisions);
  versions distinguishable from upstream's; bug reports about the fork taken by the fork.
- If the fork has no issues, post **where the person is listening** — a pull request or issue they opened upstream.
- Publish it as organization policy (CONTRIBUTING, "Forks and redistribution"), and **publish the policy before**
  asking with a link to it. Do not cite a policy that is not public yet.
- When giving technical reasons, **say which parts were measured and which were read from code**. Here the
  settings file name was observed locally, while the single-instance collision was read from upstream's code, not
  measured with the fork installed alongside. In the message itself, state as fact only what was observed.
- When they reply that it is done, **check each requested item in the source before answering**. Here the fork had
  been renamed, with an unofficial notice at the top of the README and a new app name, bundle ID, tap and version
  line. How: extract `gh api repos/<r>/tarball` into a temporary directory → read `APP_NAME`/`BUNDLE_ID` in the
  Makefile and the top of the README → grep for leftovers of upstream's ID (`jp.nlink`) → compare the sha of
  `contents/LICENSE` with upstream's → see the distribution runs with `gh run list`. The shipped binary was not
  downloaded, so say the check was on the source. The reply was thanks naming what was met, plus the one item left
  (issues disabled, so reports about the fork's features can only land upstream).
- **Leave problems that stay inside the fork alone.** Here the signing and notarization scripts remained unused, and
  the agent-facing docs still described upstream's steps. The suspicion was "the cloud build cannot work", but the
  make targets the workflow calls had been rewritten for unsigned builds and the runs succeeded. "Does not run" and
  "left unused" are different things, and neither affects upstream or its users, so the reply did not mention them.

### Review behavior-describing doc PRs against the implementation

**Symptom:** A field-notes PR contained the **accurate, measured** statement
"if one object is quarantined the whole call fails; no partial success". Merging
it would have frozen a defect as documented spec. The implementation showed other
overage cases skip-and-continue while only unreadable objects aborted — the
asymmetry proved unintended design. The code was fixed first, the sentence
rewritten, then merged.

**How to apply:**
- Two-stage review question: ① does the description match actual behavior?
  ② **is that behavior intended?** Skipping ② promotes bugs into spec.
- Suspect asymmetries ("A skips, B is fatal") — usually omissions, not
  decisions.
- Fix order: **code → description → merge**. Merging first leaves wrong
  descriptions public.
- Behavior descriptions scatter across docs — grep the whole surface before
  fixing.

### Before proposing a fix upstream, read the project's participation history, not its settings

**What happened:** A local patch fixed a real defect in a vendored dependency,
and the defect was still live at the tip of the dependency's `main` — the very
commit the project pinned. The obvious next step was to offer it upstream. The
repository was public, MIT, unarchived, with issues open and pull requests
allowed from anyone, which all reads as "contributions welcome". The history said
something else: no `CONTRIBUTING`, no issue or pull-request template, no
discussions, zero forks, one star, and every pull request across the maintainer's
two related repositories was their own, from agent-generated branches, three of
them still open after three weeks. The one issue ever filed was the maintainer's
own. The decision was to keep the local patch and revisit at the next dependency
upgrade (spice-client, 2026-09-18).

**How to apply:** Repository settings say what is mechanically possible, not what
is wanted. The cheap signals that a proposal will be read are participation ones:
forks, pull requests from accounts other than the owner's, issues from outside,
and how long the maintainer's own pull requests sit before merging. When those
are all zero, budget the proposal as a gift with no expected reply, or skip it.
A solo, agent-driven project is also the case most likely to reach the same fix
on its own, which lowers the value of the proposal further. Either way, write
down the decision and its evidence next to the patch, so the next person does not
redo the investigation — and make the upgrade path check whether the hole was
closed upstream, since a patch that stops applying cleanly is the signal.

## ADR & release granularity

### Decide an ADR's log by what it binds — and force the question at write time

**Symptom:** Nine of an organization ADR log's first sixteen records were
project-scoped (one app's internals; one skill's design each) and had to be
moved out together later, each spent number leaving a redirect behind.

**Why:** At writing time the org log was the only codified location — the
convention said where organization-wide decisions go and never named a place
for project decisions, so the sole documented log became the default sink.
ADR format is learned by imitating existing records, so the first
misplacement became the reference shape for the next eight. A prose rule
added afterwards still mis-sorted hybrid records (retire a tool + design its
successor): a "retirement goes to the org log" clause reads as keeping a
record whose substance is the successor's design.

**How to apply:**
- Codify both logs first. An unstated alternative never beats a documented
  default.
- Decide by what the record binds: constrains other projects → org log /
  constrains one project → that project's log / hybrid retire-and-design →
  design payload in the successor's log, the retirement fact staying in the
  org index row and redirect.
- Put a mandatory **Binds** field (organization / project name) in the ADR
  header template: imitation then copies the which-log question along with
  the format, and a value contradicting its log is visible at a glance in
  review.
- Write the real misplacement cases next to the rule as counterexamples.
  Abstract criteria failed twice; worked examples are what get read.
- When a record moves: the number stays spent and a redirect stays behind
  (published release notes and changelogs link to it); living references are
  re-pointed to the new location directly.

### Ported code carries the source's ADR numbers bare — qualify them with the source's name and close the class with an existence test

**Symptom:** A repository started as a separate product line by porting
packages from an existing runtime (2026-09) had about 850 `ADR-NNNN`
citations in comments that were still the source's numbers. The repository
had ADRs 0001–0005 of its own, and `ADR-0004` meant "MCP tools advertised
on demand" here and "the auto-approve ladder" in the source. A maintainer
opening the local ADR-0004 from an auto-approve comment read a different
design. A shipped template even pointed users at ADR-0008 / ADR-0077, which
did not exist.

**Why:** A port copies the comments with the code. The source's design
references are worth keeping (the "why" lives only in the source's
records), but a bare number does not say which repository's record it is.
Every new local ADR widens the collision range, so the problem only grows
if left alone.

**How to apply:**
- Copy the source's references qualified with the source's name, as in
  `gem-agent ADR-NNNN`. A bare `ADR-NNNN` is reserved for the repository's
  own records.
- The range that collides with local numbers (0001–0005 here) cannot be
  rewritten mechanically — read and classify each site. Everything else is
  one regular expression.
- Close the class with an AST test: a bare `ADR-NNNN` in a comment or
  string literal fails unless `docs/en/adr/NNNN-*.md` exists. That test
  caught the one site where a line break had split `gem-agent` from
  `ADR-0065`.
- Shipped artifacts (config templates, user-facing docs) name config keys,
  never ADR numbers.

### When a port drops a callback or an argument, count the duties it carried

**Symptom:** A port made the design change "per-session values leave the
system prompt", and removed, as no longer needed, the "rebuild the prompt"
callback that the function switching the work directory took. That callback
was also the only call that applied the instruction files `/clear` re-read.
From then on `/clear` re-read the instruction files, reported "changed —
not loaded", and went on with the prompt built at startup. The method that
replaces the prompt was left with no caller, and every existing test
passed. It was found when the user manual was checked line by line against
the implementation (established by reading the code; confirmed after the
fix by inspecting what a real session sent to the model).

**Why:** A callback is named for when it is called and states one reason.
In the porting source one rebuild carried two changes (the work directory
and the instruction files). Looking only at the one that motivated the
removal lets the other disappear silently.

**How to apply:**
- Before removing a callback or an argument, count the variables the
  porting source rewrites just before that call. Anything beyond the one
  that motivated the removal needs another route.
- Read a public method left with no caller as a sign that a duty vanished
  (linters do not report unused methods).
- "Re-read, then discarded" defects rarely trip behavioural tests; checking
  user-facing documentation against the code finds them. Where the wiring
  sits in a closure no behavioural test reaches, pin the call site in the
  source and write down that it guards one wiring mistake only (the
  independent review showed by mutation that a control-flow change gets
  past such a check).

### Bundle small independent UX polish into one wide-scope ADR

**Symptom:** Five small improvements from live feedback (each <100 lines,
strictly additive) would, as individual ADRs, repeat the same Context five times
with thin Alternatives — ADRs that don't function as ADRs.

**How to apply:**
- **Bundle-able**: all strictly additive / no existing-path behavior changes /
  decision rationale shares one common ground.
- **Individual ADR**: independent design trade-offs / unique alternatives /
  likely to be searched for alone in six months. Any one criterion → separate.
- Bundle ADRs number their Decisions and keep per-item Alternatives (don't skip
  them). README/CHANGELOG unbundle into per-item entries. One bundle ADR ≈ one
  minor release.
- Counter-pattern: a breaking change in the mix forbids bundling (split into a
  polish ADR + a breaking ADR).

### Co-reinforcing design changes ship together

**Symptom:** Two ADRs treating different amplifiers of the same symptom were
discovered, with one's features depending on the other's output signals.
Shipped separately, neither changes the felt behavior alone.

**How to apply:** Early in design discussion, map which inputs/outputs the
changes share. If they overlap: keep ADRs as separate documents with individual
approval, but implement under one version bump and mark the release notes
"together".

### An en/ja mirror check that only verifies pairing does not protect content — compare identifiers

**Symptom:** A bilingual mirror script checked only that every
`docs/en/X.md` had a `docs/ja/X.ja.md`. A feature commit updated
`README.ja.md` and not `README.md`, so **the English README lost a whole
capability for six releases** — the pair existed, so the check stayed
green every time. The root READMEs were not even in scope. Both INDEX
files meanwhile claimed "full parity, enforced by the script",
**asserting a stronger guarantee than the script provided**.

**Why:** From the correct premise that prose cannot be compared across a
translation, the design jumped to the wrong conclusion that content
cannot be checked at all. In fact some elements **must not change in
translation** — tool names, config keys, CLI flags, slash commands — and
those are exactly the things that go stale.

**How to apply:**
1. Extract only **identifiers** in backticks and outside fenced blocks
   from both languages, and require the sets to be equal. Restrict the
   pattern to language-invariant shapes: `--flag`, `/command`,
   `snake_case`, `[section].key`.
2. Exclude placeholders (`<escaped-path>` ↔ its translation), filenames
   and prose. **Measure the false-positive rate over the whole set
   before adopting it**: a naive "all code spans must match" rule fired
   on 24 of 55 pairs, while the identifier-only rule fired on 0 — and
   caught three real one-sided identifiers on its first run.
3. **Include the root READMEs as a pair.** A check that walks only the
   docs directory is not looking where the accident happens.
4. When the check fires on prose, drop the backticks rather than
   weakening the rule.
5. Keep the guarantee the check provides and the wording in the INDEX in
   step. If you write "enforced by the script", say precisely whether it
   is structure or content.

## Documentation

### Architecture docs explain "why"

**Symptom:** Explicit feedback that structure-only descriptions don't carry the
context needed for future change decisions.

**How to apply:**
- Structure sections as "why X", including **rejected alternatives and their
  reasons**.
- Ground claims in operational evidence (measurements, incidents).
- Don't write "what" that code already answers.
- For large innovations, split per subsystem and link from an overview document.

### Docs for prompt-driven tools include the original prompt verbatim

**Symptom:** Documenting prompt content only in translation creates drift from
what is actually sent to the LLM and misleads readers.

**How to apply:** Quote the original (English) prompt verbatim in a blockquote
with the translation below. Specify evaluation criteria (severity etc.) as
tables with examples. Common boilerplate: full text at first occurrence,
elision afterwards.

### A ranking document must be re-checked whenever the fleet it ranks grows

**Symptom:** A tactics document ranked our MCP servers by how observable a
query is, topping out at "the target sees a visit from urlscan.io". Two
servers shipped afterwards, one of which drives our own Chrome — contact from
our own IP, strictly more exposing than the stated ceiling. The document was
not wrong about any row it contained; it was wrong about where the ladder
ended, which is the part an agent reads as "nothing is worse than this".

**Why:** Catalog drift (a missing row) is visible on any audit and degrades
gracefully. Ranking drift does not: a scale whose top rung sits below the real
maximum actively teaches a false ceiling, and the omitted step is precisely
the one taken without deliberation. The same review found the companion
failure — the document's blanket claim that *every* server ships a `get_usage`
tool, against three that ship none. A universal quantifier in prose is a
promise that the next addition can silently break.

**How to apply:**
- When adding a component to a fleet that some document ranks, re-derive the
  ranking's endpoints, not just its membership. Ask "is anything now above the
  top, or below the bottom?" before adding the row.
- Scope such a document by **capability, not by purpose**. A browser
  automation server belongs in an OSINT tactics book because it *can* contact
  the target, whatever it was built for; excluding it by category leaves the
  most exposing tool undescribed.
- Prefer "most X do Y; the exceptions are A, B, C" to "every X does Y".
  Naming exceptions costs one sentence and converts a future silent breakage
  into a future one-line edit.
- Amend the originating ADR by reference rather than rewriting it, so the
  superseded ranking and its reasoning remain readable.

### Attribute even "inspired-by" sources

**Symptom:** Even when code is informed by (not ported from) another project,
attribution costs zero while omission risk is non-zero.

**How to apply:** Whenever a design or heuristic is informed by another project,
regardless of "derivative work" status: (1) reference project/author/license in a
source-file comment; (2) add a Third-Party Notices section to LICENSE.

### A session-scoped resource that many holders point at is restarted by swapping its insides, and its consumers are a list you walk

**What happened:** A CLI agent made `/clear` a new session (new id,
transcript, work directory) and exported the new facts to children.
Three consumers kept the old ones: the sandbox profile built at
startup (every shell write to the new work directory was denied), the
side-call tools that had captured the logger *by value* (their usage
records went to the closed file), and the MCP servers spawned with the
old id in their arguments (their claims were attributed to the old
session while the hooks reported the new one). Telemetry had the id
baked into its resource and was declared "a known limit". Each was
found one review later than the rotation itself.

**Why it matters:** "Follow the variable" — the rule from an earlier
live-reload bug — is not enough when a consumer holds a copy, a derived
artefact (a compiled profile), or a child process. And a resource whose
pointer is held in many places (the agent, deferred closers that bound
the receiver at `defer` time, child sub-sinks) cannot be replaced by
reassigning the variable at all.

**How to apply:**
1. When a session-scoped fact rotates, write down its **consumer
   list** — every place that read it at startup, including derived
   artefacts and spawned processes — and make the rotation a function
   that walks the list. Pin it with a test that exercises each consumer
   against both the old and the new value (the sandbox test writes to
   both directories).
2. For a resource held by pointer in many places, **restart in place**:
   keep the pointer, swap the internals under a mutex (`Restart(id)`),
   and let derived handles (`Sub`) read the root rather than copy its
   fields. Deferred calls and long-lived holders then follow for free.
3. Processes that carry the fact in their arguments or environment are
   respawned, not told — the same path the operator's manual reload
   uses.
4. A limitation you write down as "known" is a consumer you have not
   rotated yet; say so in the document, and expect the operator to ask
   for it.

### Fixes go after the root cause — reviewers observe, contributors decide

**Symptom:** A CLI agent (2026-09) went through nine external review
passes after a release. Every pass "fixed all findings" (103 in total),
and the next pass surfaced another instance of the same kind. Classified
by root cause after the ninth pass, 48 findings (13 of the 16 re-finds)
came down to three causes — deriving shell semantics from command text,
a confinement API that returned a lexical path its callers reopened, and
caps that did not report being reached — and each closed with one
structural change. The operator's verdict: "too focused on local cases;
fix the root cause."

**Why it matters:** CONVENTIONS' "smallest change that addresses the root
cause" degrades in practice into "the smallest change that silences the
report" — only the first half gets read. A reviewer observes symptoms and
holds no design, so their findings are local by nature, and that is the
right behaviour for a reviewer. The failure is on the receiving side:
merging a finding as the fix makes the design follow the reviewer's next
spelling. Yet local observations also surface real holes (keystroke
injection into the terminal, a wholesale `.git` swap) — not merging is
not the same as ignoring.

**How to apply:**
1. **Classify before fixing.** Sort every finding into a root-cause class
   and count instances and re-finds. Three of a kind, or one re-find after
   a fix, stops instance fixing: write down the class's cause.
2. Name causes as domains: is a decision taken over an unbounded domain
   (text, spellings, program names)? are names and handles (paths and
   descriptors) mixed? does a cap return the fact that it was reached? is
   one decision implemented in several places?
3. Close the class structurally and **pin it with a test that names the
   class** (an architecture test plus a behaviour test); per-instance
   regression tests are the supplement.
4. A stopgap patch is allowed only with its root cause and closing plan
   written into an ADR or an issue. If that cannot be written, the
   problem is the design, not the patch.
5. **Take a reviewer's finding as a fact, never as a fix.** The contributor
   decides the remedy from the design. A finding not adopted is recorded
   with its reason (the ADR's "recorded, not changed" section, the review
   response) — dropping one silently is as much an abdication as merging
   one.
6. "All findings fixed" is not the result; a closed class is.

CONVENTIONS.md §Build small, fix small — "Root cause before patch" and
"Reviewers observe; contributors decide" — is the canonical rule.

### An index check that matches by identifier walks past a rename — a number is not a link

**Symptom:** A check matched ADR files to index entries by their four-digit number. Renaming an
ADR left both language indexes pointing at paths that no longer existed, while the check went on
reporting "index complete and ordered".

**Why:** The number survives the rename. The check verified that an entry exists; it never
verified that the entry leads anywhere.

**How to apply:** Resolve the index's relative links against the file system. Identifier
agreement and link resolution are different properties, and the first does not imply the second.

### A lesson nobody is held to is a note — turn it into a check the day it is written

**Symptom:** an audit of one week's changes across about forty repositories found the same
shape four times. The knowledge base said a menu-bar popover's re-click handling was saved by
an animation's timing "in two other apps" — and those two apps' own documents still stated the
insufficient rule as fact. It said a cask's macOS floor must be set deliberately — and ten
casks carried the template default, two re-issued after the entry was written. A tool learnt
that `NaN` passes a range check written from the outside, fixed its config parser, and left its
own flags and the six siblings it was copied from. A sweep's fix reached some servers and not
the two that share a workspace. In every case the lesson was *recorded* correctly. Nothing
held anything to it.

**How to apply:**
- When you write the entry, ask what would fail if it were ignored tomorrow. If the answer is
  "nothing", write that check now: an org-wide comparison (cask floor vs `Package.swift`), a
  source check in the package, a retired-phrase scan that covers every read surface.
- The same day, grep the fleet for the old shape. "Applied where it was found" is the normal
  outcome of a fix, not the end of one.
- A list repeated in a second file drifts unless something compares them. Replace the copy with
  a pointer, or write the comparison.

### Line citations move with the code — remap all of them by diff, from the base copy

**Symptom:** ADRs cite code as `file.go:NNN`, and a test fails when a cited line no longer
carries one of its paragraph's identifiers. An edit that added lines tripped it three times in
one series. Fixing the citation the test reports is the wrong repair: the test cannot see a
citation that shifted onto *another* line naming the same thing. And the first remapping script
was not idempotent — it read the numbers from the working copy, so a second run moved
citations it had already moved.

**How to apply:** map every citation into every file changed since a base ref, by diffing the
base text against the working tree (`difflib` equal-blocks give the line map). Read the number
to map from the **base ref's copy of the document**, pair citations by position, and report —
do not guess — a cited line that was itself edited or a document whose citations were added or
removed. Run it twice; the second run must move nothing.

### A pair-parity check does not resolve references — follow the links, from the document's own directory

**Symptom:** eleven records were moved and translated, and a structure comparison of each pair
(headings, table rows, code fences) reported eleven matches and no mismatches. The release
shipped with four changelog links to `docs/ja/adr/NNNN-slug.md` when the files are `.ja.md`, a
README sending English readers to the Japanese copy, and a config comment still naming a path
from two moves earlier. A sweep across the whole organization then found **55 dead links in 6
repositories** — 46 in one repo, whose feature lists broke on the first link of the paragraph,
and four in changelogs, where the link is the only route from a release note to the record.
Every one of those repositories passed its pair check.

**Why:** a parity check looks *inside* a pair. A reference is a path *into* it, held in a third
file the check never opens, and an extension or one directory level is invisible to the eye that
just compared two documents it wrote.

**How to apply:** resolve the references mechanically, and by cd'ing to the linking document's
own directory so `../` behaves as it does for a reader following it. Report "N of M resolved",
not "fixed". Exempt what is shown rather than offered — fenced blocks, inline spans, external
schemes, absolute paths, anchors, vendored copies — and assert each exemption is silent in a
test, so the exemptions cannot quietly become "nothing is checked". Repair a label that spells a
path along with the target it points at: a label that lies is the next broken link. Then wire it
into the organization gate the same day — the class recurs on every move, and nobody re-runs a
one-off script (see *A lesson nobody is held to is a note*).

### An agent's long-lived memory rots silently and duplicates under new names — keep re-derivable values out, keep each lesson in one place, make the check a script

**Symptom:** the maintainer has run Claude Code's file-based memory for months. Each fact is one file, reached from an index that is always loaded. Every stocktake found the same kinds of drift. All the counts below were measured, by a check script and by reading the bodies.
- At 185 files, it found:
  - over a dozen index entries with stale versions;
  - released work still marked "in progress";
  - 8 files pointing at paths that did not exist;
  - 66 broken links between memories.
- After versions were taken out of the index, the versions left in each memory's description (the one line read at recall) were checked. 13 of 20 were stale.
- At 468 files, about 20 passages still named a project's old working-copy path as canonical, although the project had moved to its proper place.
- At the same point, a search for duplicate bodies found:
  - 9 whole duplicate pairs. Each was the same lesson written again later, under another name and in other words.
  - 11 passages where one memory repeated part of another. Most were project records retelling a lesson at length.

**Why:** a memory is an observation at the moment it was written, and nobody updates it afterwards. A value whose truth lives elsewhere (a version, a status, a path) starts going stale when it is written. Believed later, it quietly leads to wrong work: redoing a finished port, writing to an old path.
Duplicates come from not looking up what exists before writing.
- A later rewrite differs in context and in words. A dedup that rejects lexical overlap at insert time (llm-integration's *LLMs repeat the same observation in different words*) catches paraphrases of one observation. These, however, it likely misses (inferred, not measured).
- What found them was a check that reads for meaning: five read-only subagents, one per theme, proposed candidates. It cost about 1.34M tokens, and one theme had no duplicates at all.

**How to apply:**
- Keep re-derivable values (versions, code structure, build steps) out of the index, the descriptions and the bodies.
  - Write what cannot be re-derived later: the reason for a decision, a trap, a rejected option and why.
  - Keep status as coarse as "released".
- When a project moves or changes state (from a working copy to its proper place, into an archive), rewrite its memory's path, status and description in the same piece of work.
- Before writing a new memory, list every memory's description and look for the same lesson. If it is there, add to that memory instead.
- Keep each lesson in one place. A project record holds the facts and the history, and links to the lesson.
- Turn whatever a machine can see into a check script, and run it at every stocktake.
  - What it can see: broken links, files no index lists, index line length and total size, versions in descriptions, a name that does not match its file name.
  - What the check does not look at (a table carrying versions, a statement of status) survives it. A clean check does not replace reading the bodies.
- Subagents can propose duplicate candidates. Merge in this order:
  1. Merge only what you confirmed by reading both bodies.
  2. Move the cases, steps and numbers only one of them holds into the target before deleting the other.
  3. After repointing references, look for a line that now cites the same target twice, and for an index left with two lines for one entry (both happened during the repointing).
- Decide between merging and deleting by inbound references. A memory others cite is where a lesson came from: keep it and cut its contents instead.

## GitHub operations

### Repositories are no longer watched automatically (auto-watch sunset 2025-05)

**Symptom:** Watch states across 124 org repositories had drifted — about half
the active repos sat on Default, meaning **external issues/PRs produced no
notifications**. The cause: GitHub sunset "Automatically watch repositories" on
2025-05-23. Repos created before the sunset had been auto-watched; everything
created after stayed on Default — a fault line by creation date. This is also
why the toggle is gone from the settings page.

**Why it matters:** Default (Participating & @mentions) does not notify even the
owner of new issues/PRs. In a solo-run org, external contributions to unwatched
repos sink silently.

**How to apply:**
- Watch explicitly right after creating a repository:
  `gh api -X PUT /repos/<org>/<name>/subscription -F subscribed=true`
  (part of the scaffold checklist).
- On archiving, switch to Ignore (archived repos accept no issues/PRs, so a
  lingering watch is pure noise): `-F ignored=true`.
- Auditing the current state is mechanical via the REST API:
  `GET /repos/<org>/<name>/subscription` (404 = Default, `subscribed` =
  Watching, `ignored` = Ignoring).

### `(#N)` is reference-only — auto-close needs a Closes keyword

**Symptom:** Committing `fix(...): ... (#15)` did not close the issue; it stayed
open and was pointed out. Releasing via direct pushes to main (no PRs) means
nothing closes issues unless the commit body says so.

**How to apply:** Issue-resolving commits add `Closes #N` at the end of the body
in addition to the parenthesized reference. Multiple issues need a keyword per
number (`Closes #15, closes #16` — GitHub ignores extra numbers after one
Closes). Put it on the fix commit, not the release commit.

### An unused feature of an already-linked runtime looks free — order it licence, measure, implement

**Symptom:** A preprocessing capability turned out to be exposed by a runtime
**already statically linked** into the project. No third dependency, one bridge,
RTF 0.04 at runtime. It looked nearly free. It was **not adopted**.

**Why:** two costs were invisible from the API surface.

1. **The model licence.** Both candidate models left their weights' licence
   undeclared, which rules them out of default distribution. **No amount of
   engineering fixes that, so it should have been checked first.**
2. **What it improved was not what it was wanted for.** It missed the motivating
   target (18 → 14 where the true answer was a handful) and helped a different
   failure mode nobody was aiming at. **"Did it help?" is the wrong question;
   "what did it help?" is the one that decides adoption.**

**How to apply:**

- **Check the licence before the technical evaluation.** Done in the other
  order, you end up discarding something you have already proven works, which is
  a much harder call to make honestly.
- Before writing a bridge, **build the upstream CLI example straight from the
  submodule** and measure with that. For an already-linked runtime this is
  usually one extra configure, and it also reaches parameters your own bindings
  never exposed.
- **Measure per target, not in aggregate.** Rolled into one verdict, "it did
  nothing for the thing we wanted" disappears behind "it helped".
- **Record rejections as ADRs too** — with the numbers and with what would have
  to change to reopen it — so the next person to spot the same free-looking
  feature does not repeat the investigation.
- **But keep rejections out of the CHANGELOG.** A changelog records what changed
  *for users*, and a feature you did not add changed nothing for them. Listing
  "will not be added" under "Changed" makes the file unreadable as what it is.
  Decisions go in the ADR, contributor warnings in AGENTS.md; the changelog moves
  only when behaviour or user-facing docs actually moved.

### Status output is not documentation — a true line shown every time still reads as "so what?"

**Symptom:** An operator's field test flagged a family of UI text in a
CLI agent: a caption on every `/usage` render ("cache saves
cost/latency, not window space"), a "(hand-written)" label on a file
the operator wrote by hand, a two-line feature explainer on every
`/mcp` listing, design rationale inside `/help` ("because you typed
them yourself"), and a help text whose hand-wrapped source lines broke
at half the width of a wide terminal. Every line was accurate. The
operator's reaction to each was "…so what?"

**Why it matters:** These lines are design-document prose leaked into
the UI — they answer the *designer's* concern (an honesty caveat, a
taxonomy, a rationale), not the question the operator has at that
moment. A caption that is true but unactionable on every viewing
trains the reader to skim, and skimming is fatal exactly where a line
finally matters (a warning, a disclosure). The cost is paid on every
render, forever.

**How to apply:** Sort operator-facing text by the question it answers:
1. **Session facts** (numbers, states, provenance that varies, what
   just happened) → belongs in command output.
2. **Feature explanation** (caveats, rationale, taxonomy, how-to) →
   belongs in the reference docs, stated once. Moving it there is the
   fix — not deleting the fact.
3. **Teaching belongs in empty states** — the one place the operator
   actually asks "so what do I do?": an empty listing that names the
   file to write and the command to run is good UX, the same sentence
   on a full listing is noise.
4. **Per-event disclosures stay** (clipped lines, hidden rows, a
   queued message handed back): they are actionable at the moment
   they appear.
5. Help is a **map, not a manual**: one line per item, aligned, blank
   lines between sections, no rationale — and never hand-wrap
   sentences in the source, because authored line breaks become
   half-width wrapping on wide terminals.
6. Exits deserve a **receipt, not a lecture**: the last lines in the
   scrollback should answer "how do I get back" (resume command) and
   "what did this cost" — two lines, only when something happened.
7. **Design references never reach the screen.** `(ADR-0074)` in a
   banner note, or a clause explaining why a rule exists, is the
   implementer talking to themselves; the operator gains nothing. The
   habit returns with every feature written from the ADR, so close it
   structurally: an AST test over the operator- and model-facing
   packages that fails on any string literal citing an ADR number.
8. **Read the labels through before a release, collected.** Strings
   scattered over forty files cannot be read as the operator reads them
   — one screen at a time, nothing else at hand. Generate one document
   (the ja/en catalog side by side with format verbs filled with sample
   values, the notes/errors/flag help, the `--help` pages) and have a
   reader who did not write the change go through it with the rubric:
   a fact and the next command, no design reference, no reason, ja and
   en say the same, the sample renders sensibly. A diff review cannot
   do this; it sees the changed lines, never the screen.

### "Update the docs in the same commit" names no document — route by change kind, and check the whole-system documents mechanically

**Symptom:** Under a convention that every behaviour change updates the
docs in the same commit, every commit did update docs — and the
architecture reference still missed five internal packages across three
ADRs, the configuration reference missed a subcommand, and the
specification's security-design section described a model two ADRs old.
The documents updated were the ones the feature's name led to (the
approval reference for approval behaviour, the tool reference for the
tool); the ones describing the whole were never reached. Most of the
structural changes had landed as `fix:` commits from review rounds, which
updated the ADR and the agent briefing file only.

**Why:** The rule says *when* but not *which*. A whole-system document
(architecture, spec) does not contain the new feature's name, so a grep
does not find it, and no check compared code to documents — every
existing check was a symmetry check (en/ja mirror, ADR index). A rule
with no routing and no detector is satisfied by updating whatever is
nearest.

**How to apply:**
- Keep a **change kind → documents** table in the agent-facing briefing
  file (`AGENTS.md`): new package → architecture map; new callback →
  the UI-contract paragraph; new subcommand / flag / key → the
  configuration table, the example config, the README usage block;
  approval / trust / sandbox behaviour → the approval reference, the
  architecture's approval section, the spec's gating table and security
  design; new record or state file → the sessions reference and an
  *Amended by* note on the layout ADR; a change to what an earlier ADR
  states → an *Amended by* line under that ADR.
- **A `fix:` that changes structure takes the same rows as a `feat:`.**
- Make the routable rows **mechanical** in the docs check: every
  `internal/` directory named in the architecture reference; every
  exported func field of the agent's options struct named there; every
  cobra `Use:` in the configuration table. The check found two more
  omissions from older ADRs on its first run.
- Symmetry checks (en ↔ ja, ADR ↔ index) are necessary and cannot see
  this class; do not read their green as "docs are current".


### Archived state lives only on GitHub — a local scan will grab dead repos

**Symptom:** Counting from local Makefiles gave "63 repositories ship a Linux
build", and 21 of them were selected as the work list. **Three were archived on
GitHub**, and therefore read-only. One of them turned out to hold a real defect
(a shutdown path that does not wait for in-flight export goroutines, so audit
telemetry is silently dropped) that could not be fixed, because the repository
rejects pushes. The same survey found the org's only two Apache-2.0 projects
were also archived repositories.

**Why:** Whether a repository is alive is a remote attribute, and the working
tree carries no trace of it. Resolving it through a `gh` call fails offline and
fails silently whenever someone forgets to make the call; recording it as an
"(archived)" marker in a catalog is a text rule, and text rules drift.

**How to apply:**
- **Separate archived projects into their own umbrella, keeping the originating
  series as a directory level** (`archive-series/<series>/<project>`). Then `ls`
  answers both "is this alive?" and "what was it?" — no network call, no marker
  to maintain.
- Add a check that **fails** when an archived repository is registered in an
  active umbrella. Naming the misfiling, rather than skipping the repo as a
  special case, makes the structure maintain itself.
- Once a work list for a sweep exists, verify archived state before starting.
  Local files cannot answer the question.
- A defect found in an archived repository is **knowledge, not a task**. It cannot
  be fixed; generalise it into the knowledge base or let it rest.
- When moving catalog rows, **move them verbatim rather than rewriting them**. The
  successor's name and the reason for archiving are exactly what gets read after
  archiving, and they are the first things a summary drops.


### When you archive a tool, sweep the documents that refer to it too — add a dated note to design records instead of rewriting them

**Symptom:** A local-LLM translation app was archived as superseded by an on-device successor (its repository
description said so). The successor's README (both languages), CLAUDE.md and AGENTS.md nonetheless kept telling
users for about a month that the two were "coexisting lightweight siblings — use the predecessor when you want
LLM quality". It was noticed while editing the README for something else (instant-translate, 2026-09).

**Why:** Archiving feels complete inside the archived repository. The documents that refer to it — the
successor, siblings, catalogs — live in other repositories, and nothing there learns that the archive happened.

**How to apply:**
- When archiving, **search the whole organization for the name** (`grep -rn <name>`) and rewrite what users
  read — READMEs, catalogs, agent-facing CLAUDE.md / AGENTS.md — to the current relationship (predecessor,
  successor).
- **Do not rewrite design records (RFP, ADR).** They record the decision as it stood; add a dated note at the top
  ("Positioning update (YYYY-MM-DD): … the references to coexistence below record the decision as it stood then").
- **Taking a submodule out of its umbrella breaks the links that point into the umbrella.** A link written as
  `github.com/<org>/<series>/tree/main/<tool>` returns 404 once the submodule is gone (measured, 2026-11, archiving
  a Wails desktop app: four links in an MCP server's README, English and Japanese; the old URL was fetched after
  the removal and returned 404). Besides searching for the name, point links of this form at the repository's own
  URL.
- **Setup guides (getting-started, installation steps) slip through a name search.** The same sweep found three
  tools archived earlier (a local-LLM CLI, a transcription CLI, an MCP proxy) still listed in the guides as tools to
  install; each of those archives had fixed only the READMEs and the catalogs. A guide tells readers what to install
  now, so fix it like a catalog.
- **"Used by" lists and reference projects in the conventions are part of the same surface.** Archiving the last
  user of a framework can leave it with no active project. Do not just drop the example; say that no active project
  uses it.
- Related: "Archived state lives only on GitHub — a local scan will grab dead repos"; testing, "A withdrawn
  mechanism disappears from the code, not from the prose".

### An embedded `.git` inside a submodule only bites when you remove it

**Symptom:** Removing an archived submodule from its umbrella stopped with
`fatal: could not migrate git directory ...: Directory not empty`. A sweep found
**nine submodules whose `.git` was a directory rather than a file** — a
standalone clone sitting at the submodule's path. Two of them also had a
five-month-old leftover in the umbrella's `.git/modules/<name>`, so the
destination was occupied.

**Why:** A healthy submodule's `.git` is a one-line **file**,
`gitdir: ../.git/modules/<name>`, with the repository itself living in the
umbrella. Clone directly into the submodule's path and git records the gitlink
and accepts it, so **everyday commit / push / status all work normally. It is
broken and says nothing.** The only operations that surface it are `deinit` and
`rm`, which first try to absorb the embedded git dir into the umbrella and abort
when the destination is not empty — so it is discovered midway through a bulk
migration, which is the worst possible moment.

**How to apply:**
- Detection is one question: is `<submodule>/.git` a directory? **Sweep every
  submodule before any bulk operation.**
- Repair with `git submodule absorbgitdirs`. It changes no tracked file, so
  **there is no commit**, and HEAD and branch are untouched.
- Where the destination holds a leftover, move it aside first. **Comparing the
  leftover's HEAD and mtime against the working copy** settles which is live in
  seconds. Move it, do not recursively delete it; a person removes it afterwards.
- Confirm every target is clean and pushed before starting.
- Verify four things afterwards: `.git` is a file, HEAD is unchanged,
  `git submodule status` reports no `+`/`-`, and a real `fetch` works.


### Moving a tool between umbrellas: a submodule's `git rm` also deletes gitignored data

**Symptom:** Promoting a tool from lab-series to cli-series, a look at the working
copy before `git rm <sub>` in the old umbrella found 2.9 GB of measurement results
(the bench's `_results/`) and build outputs under gitignore. `git status` was clean
and `main...origin/main` matched — every sign of "pushed" was there. `git rm` then
stopped with `the following file has local modifications`, which was not a content
change: the checkout was simply at a newer commit than the pointer the umbrella had
recorded.

**Why:** "Clean" and "pushed" are questions about tracked files; they say nothing
about ignored ones. A submodule's `git rm -f` removes the whole working tree, ignored
files included (measured: the `dist/` left behind went with the directory). And a
moved pointer is reported by `git rm` in the same words as a content change.

**How to apply:**
- Before removing from the old umbrella, count the ignored files with
  `git -C <sub> status --short --ignored` and size them with `du -sh`. Move anything
  that cannot be regenerated (measurement results) with `mv` into the checkout
  already added to the new umbrella — on the same volume that is a rename.
- If `git rm` stops on `local modifications`, confirm that `git diff <sub>` shows only
  the `Subproject commit` change before adding `-f`. Anything else: stop.
- It is a whole-directory deletion; list what remains and have a person confirm it.
- Grep the org's scripts for the tool named by its `<series>/<tool>` path. Here the
  org check script named the old path, and it warns and skips the comparison for a
  path it cannot find, so the check would have gone quiet after the move (known from
  reading the script; fixed before the move, so the skip itself was not observed).


### `git add -u` in an umbrella silently sweeps up submodule pointers

**Symptom:** A sweep removing a stale build instruction from every series'
CLAUDE.md and README staged each umbrella with `git add -u`. The tool
repositories had just been pushed, so **every submodule pointer that had moved
landed in the same commit**. Five umbrellas ended up with a commit whose
message says "documentation fix" and which also carries one to four unrelated
tool bumps. They were already pushed and buried in history, so splitting them
was not worth it.

**Why:** A submodule pointer is a gitlink (mode `160000`) — a **tracked file** —
and `-u` takes every tracked modification without distinction. It looks like a
directory in the working tree, yet `git status --short` prints a single
`M <tool>` line that is **indistinguishable from a documentation edit**. In an
umbrella this diff appears the moment a tool is pushed, so a bulk edit walks
into it almost every time.

**How to apply:**
- In an umbrella, never `git add -u` or `git add -A`; **name the paths**.
- Read `git diff --cached --stat` before committing. A gitlink wears the face of
  a one-line file change, so look for tool names that do not belong.
- Keep pointer bumps in their own commit. The `chore: bump <tool> to vX.Y.Z`
  convention exists so the umbrella's history answers "when did this tool
  arrive?" — mixing erases that index.
- **Splitting is only practical before the push.** Once buried it takes a rebase
  and a force-push, which commit hygiene alone does not justify. Record it and
  do better next time.


### An umbrella's `git fetch` writes into its submodules too — fetch in parallel with `--no-recurse-submodules`

**Symptom:** An umbrella and all of its submodules were to be fetched 8 at a time. Checked with
local stand-in repositories, the umbrella's fetch also fetched every submodule whose pointer moved
in the umbrella commits it brought in. With that submodule's own fetch running in another process
at the same moment, two processes write one repository.

**Why:** `fetch.recurseSubmodules` defaults to `on-demand`: a superproject's fetch also fetches the
submodules whose recorded commit changed. A submodule's repository lives under the umbrella's
`.git/modules/`, and both fetches write there.

**How to apply:**
- When every repository is listed and fetched in parallel, pass `--no-recurse-submodules` to each
  fetch so it writes its own repository only. Nothing is missed: each submodule is fetched by its
  own entry.
- The test can be deterministic: advance a submodule in a stand-in origin, record the new commit in
  the umbrella's origin, fetch the umbrella alone, and check that the submodule's `origin/main`
  did not move.
- Set `protocol.file.allow=always` for that test (through `GIT_CONFIG_COUNT` /
  `GIT_CONFIG_KEY_<n>` / `GIT_CONFIG_VALUE_<n>` when the script calls plain git). By default the
  file protocol is refused through a submodule, the recursive fetch fails for that reason alone,
  and the test passes even without the flag.
- The recursion happens only when the fetched umbrella commits move a pointer, so an ordinary run
  does not reproduce the race. Build the situation in stand-in repositories rather than waiting
  for it in the real ones.

### A report is not a control — when the remedy for a hazard is "print it at startup", suspect an indulgence

**Symptom:** In a CLI agent (2026-09), the first draft of an MCP tool-exclusion
mechanism wanted to print a one-line drift report per server at every start.
The operator's verdict: "an indulgence — print it and anything is permitted.
So what?" Counting the existing banner turned up 28 candidate rows, and they
were nobody's design: **anything written to stderr during startup became a
banner row** (stderr was tee'd into the startup notes). The repository's own
AGENTS.md already recorded that "four releases shipped explanatory banners —
nobody looked at the whole of it in one place". The resolution was an ADR with
a one-sentence rule: **a line earns a place at startup only if nothing else
will say it**. 28 rows became 3. The drift report was dropped with its
mechanism; the existing approval gate already covered the hazard.

**Why:** A status line shown every time is read no time (the same skip-training
as "Status output is not documentation" in this document). On top of that,
**offering a report as the remedy for a hazard** covers the fact that no control
was designed. A control stops, takes effect, can be measured; a report does
none of these. And where wiring exists that raises a wall without anyone
deciding to, the next feature adds its row through the same path — the draft
was doing exactly that.

**How to apply:**
1. When you propose "display it" as the remedy for a hazard, ask yourself
   **control or indulgence?** If it is not a control, redo the design: if an
   existing gate covers the hazard the report is unnecessary, and if none does
   the report is insufficient.
2. A startup line is allowed only if it meets all three: **a change, not a
   state; the next action is named; it rarely appears**. State is answered where
   it is asked (a settings panel, a listing command). Check first whether an
   on-demand view already exists.
3. **Make the banner a package closed by a type of facts**: limit what the
   banner may know to the fields of a struct, so a feature that wants a row has
   to add a field and answer why nothing else says it. Cut "write it and it
   appears" wiring such as the stderr tee. Render the assembled banner at the
   top of the operator-text read-through — a list of fragments cannot show the
   first screen.
4. Beware the over-correction — silence while the operator is **waiting** on
   work reads as a hang. What is forbidden is unconditional status display, not
   notification of work in progress.


### Reuse a "reload" path only when the granularity of the change matches the granularity of the reload

**Symptom:** In a CLI agent (2026-09), turning one MCP server or one of its
functions on or off in the settings panel called the existing whole-set
reconnect (the `/reload` path). Every server's process was killed,
respawned and asked for `tools/list`, synchronously inside the TUI's event
loop, so on a machine with 25 servers an arrow key took seconds and the
keys typed meanwhile queued up and landed at once. Found by an operator
after release. The fix reconnects one server (a running one is re-listed
only; off stops it, on starts it, the rest are not touched). The
pre-release review of that fix found one more: the server's tools were
removed by **name prefix**, so toggling `foo` silently took the live tools
of a neighbour named `foo__bar`, and a name truncated at the 64-character
cap was missed and then failed every re-registration. The prefix match had
been documented as "an edge we can live with" — for transcript
attribution; the moment it drove removal, it was an edge nobody could
live with.

**Why:** An existing reload path buys correctness by redoing everything.
For an operation aimed at the whole (an explicit reload) that price is
right; reused for an operation that changes one unit, the price scales
with the number of units and blocks the UI's event loop. And an edge
recorded as "bounded, acceptable" for one use **needs re-review the moment
the same primitive gets a stronger caller (removal, refusal)** — a
documented allowance comes with its use, it is not a property of the
primitive.

**How to apply:**
- Before calling an existing reload path from an interactive control,
  **compare the granularity of the change (one row) with that of the
  path (everything)**. If they differ, build a one-unit path and keep the
  whole-set path for the explicit command.
- Pin what the one-unit path does *not* touch with tests: the neighbour is
  neither closed nor re-listed and keeps its tools under the same names
  (count spawns, lists and closes).
- Re-review every prefix or approximate match documented as "a bounded
  edge" in the commit that changes its caller. A one-unit removal records
  the set of names that unit registered (finite, known) and removes
  exactly those.
- Measure the synchronous remainder before deciding on it: if one unit's
  respawn (1–3 s) is still blocking, making it asynchronous (with an
  "applying" state) is the next decision, not something to fold into the
  granularity fix.

### A change that funnels call sites into one helper is enumerated by behaviour, not by grep

**Symptom:** An operator reported that in a CLI's TUI, a submitted line
left no trace in the scrollback. Turns, shell escapes and skill expansions
all printed `"\n" + "> " + input`; only the slash-command branch printed
its answer bare, and since the input box clears on submit, the output
began flush against the previous one and named nothing. The fix funnelled
everything through one helper — five existing sites included. The
pre-release review then found a **seventh branch**: the sibling early
return directly above the skill-expansion success path
(`errMsg != "" { return ... }`) still had the original defect.

**Why:** The tool used to enumerate the sites was **grep, over the string
literal being replaced**. Grep returns only the places that already have
the code. **The place that needs fixing is the one that does not.** The
miss is structural: it lands on the error return next to the success path
inside the same `if` block, because the eye follows the success path and
an early return looks like "something else". And the documentation written
after the funnelling claimed universally that "every submitted line is
echoed", which is false for a line that never runs (a refusal while a turn
is in flight, an empty command) and for a case whose answer is a panel
rather than scrollback. Funnelling is not proof of coverage, but having
funnelled invites the universal claim.

**How to apply:**
- Define the target set **by behaviour and count it** ("the branches of
  submit that produce an answer"), then walk the function's branches
  against that definition. Grep over the literal is a helper, not the
  enumeration. Say the count out loud before editing.
- **Read every early return paired with its success path.** An
  `if err != nil` / `if errMsg != ""` inside the same conditional block is
  a peer exit and needs the same treatment.
- Before writing a universal claim after a funnelling change, **spend a
  minute looking for a counter-example**. If you find one, lower the
  predicate until it is true ("every submitted line" → "a line that runs",
  plus the exception, named).
- Close it with a table test over the branches. A regression test for one
  path will never look at the branch that was missed.

Related: "Changing a boundary invariant means dispositioning every
consumer" — that one is the shape where grepping an identifier works;
this is the shape where it cannot.

### "The spec has no X" is unverified without a primary-source citation — an implementation's comment is not evidence about the spec

**Symptom:** The assertion "the MCP protocol has no cancellation notification" sat
in an ADR and in this knowledge base for four months, until an independent review
on another project found it false. The spec had defined that notification since
its first published version.

**Why:** The ADR cited no spec URL, schema or chapter — only a code comment in
the in-house client ("the only way to unblock a blocked read is to kill"). An
implementation constraint was mistaken for an absence in the specification;
the memory of "having checked" survived while what was checked did not. A
negative assertion is verified less often than a positive one — establishing
that something is absent requires reading the primary source, and without a
trace of that reading nobody re-verifies.

**How to apply:**
- When writing "X has no Y" in an ADR or a knowledge entry, always give **where
  in the primary source** (spec version, schema path, chapter). If you cannot,
  write "unverified".
- Comments and behaviour of in-house code are evidence about in-house code, not
  about an upstream specification or product. Keep the two in separate sentences.
- Correct a wrong rationale even when the design decision built on it was
  right. The same conclusion with a different "why" changes which conditions
  matter next time.
- **When a publisher releases its technical documents as a set, open the whole
  set before saying something is absent.** Designing a skill that reads a
  national weather agency's forecast JSON, we wrote "the weather-code name
  table is not in the official documents" and "the warning-type names are
  unpublished" (2026-10). Only the two code tables on the technical-documents
  page had been opened, not the explanatory document set on the same page
  (the name table in its appendix, the temperature slots defined in its
  text). The warning names were in a code table already downloaded, under a
  search term we had not used. The first error led straight to a design that
  read "today 00:00" as the morning low, which that morning's 05:00 release
  showed to be a maximum (an independent review caught all of it). Count the
  page's links and write "unverified" while any remain unopened; zero search
  hits only show that it is not written in those words.

### A mechanism two sibling products share is not fixed when only one of them is fixed

**Symptom:** Two runtimes derived from one design (one the porting source of the other) both received a change that moved the credential-read boundary into the kernel. The two defects a later independent review found in it existed **identically in both**, so each fix had to be written twice. Worse, the porting target's tool descriptions went on declaring, a release later, a behaviour the source had already withdrawn. The ADRs said "porting source, not upstream" and listed the features deliberately not reproduced — but neither document said anything about **the code the two genuinely share**.

**Why:** Documents about a porting relationship exist to decide what to carry over and what not to. Code that is already in both falls outside that question. The result is that someone working in one repository gets no signal that a sibling exists at all — the source's own AGENTS.md never mentioned the target — and a fix to a shared mechanism stops at one side. That it stopped is invisible until somebody hits the same defect again.

**How to apply:**
- Make "a defect or design change in a mechanism both products have is fixed in both, in the same piece of work" an explicit rule, and write it in **both** products' agent-facing documents (`AGENTS.md`). Writing it in one does not reach the person working in the other.
- **Name the shared mechanisms.** "The common parts" means a different set to every reader.
- Say what the rule is **not**: it is not a rule to port features, and it does not change what the porting ADRs decide.
- If you deliberately change only one side, record the reason in the commit message and in the ADR. A divergence nobody wrote down reads as an oversight to the next person, and gets "fixed" the wrong way.

### A formatter target exists only once its configuration is pinned and it has been run

**Symptom:** Running `make fmt` as a finishing step after a three-file change in a Swift repository rewrote all 39 Swift files, about 4,700 lines. The target called `swift format --in-place --recursive` with absolute paths, so the recursive-rewrite guard (which refuses relative paths) let it through. The repository had no `.swift-format`, so the tool's defaults (2-space) were applied to a 4-space codebase. The target had been put there at scaffold time and never run. (nvme-lens, 2026-09)

**Why:** A formatter's output is a function of the tool *and* its configuration. A formatter hook with no pinned configuration hands the result to the tool's defaults and its version. And **a target being in the `Makefile` is not evidence that it is safe to use** — a target that has never been run is unverified code.

Adding a configuration afterwards does not necessarily rescue it. Measured across the same organization's 18 Swift repositories (583 files): every one is consistently 4-space, yet a configuration that only fixes the indentation still changes 451 files, about 13,700 diff lines. Line length is the largest contributor, and relaxing it still does not reach zero, because the pretty-printer re-lays-out line breaks and that part is not configurable. **Hand-formatted code cannot always be reproduced by configuring a formatter.**

Command guards do not help either. Through `make`, the guard sees only `make fmt`, and an absolute path is the correct usage it is designed to allow. "Rewrote the wrong place" and "never checked what it does" are different classes of accident.

**How to apply:**
- Land a formatter target **in the same commit as the formatter's configuration**, run it on a clean checkout, and commit it only when it produces **no diff**. Tools with no configuration, like `go fmt`, are exempt.
- A new project is free to adopt a formatter with its configuration from day one: code written under it stays at zero diff.
- **Before adding one to an existing codebase, measure the diff first** (run it on a scratch copy and count `diff -r`). If there is a diff, either land the one-time `style:` commit that brings the tree in line together with the target, or do not add it.
- Do not format reflexively as a finishing step. Target only the files you touched, and look at the diff first.
- If it has already run: restore, by explicit path, only the files that were clean in the `git status` taken before the run. For files carrying your own edits, restore them and re-apply the edits, then confirm identity by checking that the rebuilt artifact's hash matches the one you had verified.
- **Size the remedy to the measured scope.** Here exactly one formatter hook in the whole organization was affected. Count before adding checks or guard rules — for one occurrence, deleting that target and adding one item to the scaffold checklist is the smallest correct fix.

## Verification & review

### Bound an independent pass before it starts — and since the author's fix is where the next defect is, review the fix diff once

**Symptom:** a fix for a record that went wrong after a failed write was blocked by review as
worse than the shipped code; its replacement was blocked again, on a path the first review had
made visible; the third design held. Both withdrawn fixes had tests, passing, and both commit
messages stated the opposite of what the code did. None of it was found by the author, who had
read the code, run the suite and mutated it.

**How to apply:** give the release candidate to a reviewer that has not seen the reasoning.
Before the pass starts, decide what is checked against what (the implementation against the
detailed design; the design against the requirements), how many passes, and when to stop. The
default is one pass before release and one pass over the *fix* diff only. The reviewer may attack
the work, but against the contract the design states. A third pass needs the maintainer's
go-ahead and a reason. A high finding in the fix-diff pass sends the work back to the design, not
into another round of patches. Triage every finding against the code before acting —
non-conformance (fix), design gap (a design change request), out of scope (record) — and write
down the ones you decline and why.

**Correction (2026-11):** this entry used to say "instruct the reviewer to break it, and judge
convergence by severity across rounds". Made the default with no design to compare against, it
let a mail-dissection tool run six rounds without converging — the open question "is there a
hole?" always had an answer, and each answer became design and the surface of the next round
("Do not go from the RFP straight to code";
[ADR-029](https://github.com/nlink-jp/.github/blob/main/adr/029-design-before-implementation.md)).
The case below, "the second round's severity was lower, so the passes stopped there", still
stands as a bounded pass.

**Another case (2026-11, before the first release of a library that reads attacker-composed mail):** four passes split by
area found about 45 issues (memory not bounded by the limits, content that could be hidden, misleading values). After
fixing all of them, a fresh reviewer given **only the fix diff** found 10, two of them regressions the fixes introduced
(converting 8-bit values before parsing reopened address injection; a stricter detector rejected ordinary minimal
mail). The author's tests and fuzzing passed both. The second round's severity was lower (nothing high), so the passes
stopped there, and the record says the second round's fixes were checked by tests and fuzzing only.

### Before fixing an audit finding, ask whose act makes it happen and whether the behaviour is specified

An audit rated as high that piped stdin without `-p` runs as typed input, `!` commands included. It was implemented as a breaking refusal and taken through two reviews before the question was asked of it: this was the specification, recorded in an ADR, and it happened only when the operator composed the pipe themselves, the shape of `curl … | bash`. It was withdrawn and documented instead. The same audit's finding that an unasked sandbox lane could write what approved builds trust needed nobody's act and broke a recorded guarantee, and fixing it was right.

**How to apply:** before proposing a fix, answer two questions: does this happen unasked, or does the operator have to compose it, and is there a decision record for the behaviour? When the operator's own act is required, the default is to state the behaviour where it is read and record the residual. When offering choices, include "this is not a defect", not only ways to fix it.

### "Out of scope" in a verification bounds the question; it is not a reason to leave a defect that was found

**What happened:** A pre-release independent verification reported three defects outside the question it was
asked (an infinite loop that predated the change, a config value that overflowed, a screen's colours left
stale). They were left unfixed as "older than this change", "not a realistic value" and "outside the design",
the release went out, and they were listed at the end of the report as remaining. The owner's response: leaving
a defect you know of, or a potential one, is a wrong.
Fixing them turned up one more while looking into the first three (a `NaN` in the config classified nothing),
and the next verification, asked also to "list any other defect you notice", listed seven (a misspelt config key
skipped without a word, a false warning on every call after a fresh install, and so on).

**Why:** Narrowing the question put to a verifier to "conformance to the design" is what makes verification
converge. That line had been reread as permission to ship defects that had been found. Shipping with the defect
located is worse than shipping without knowing.

**How to apply:**
- Keep the question to the verifier narrow, and **ask separately for "any defect noticed in what you read, one
  line each"**. Defects outside the question then arrive without being mixed into the findings.
- A defect that is listed is **reproduced, fixed and tested within that piece of work** and goes into the same
  release.
- What may be left is what is not a defect (a request to change the design, a preference). What is to be
  accepted as a design residual is written into the design with its reason and an upper bound on its size, and
  put to the owner. Do not decide "accepted" yourself.
- The discipline of not widening scope is about **features and design**. It does not apply to fixing defects.

### Lay out every line the feature prints before a release, and read each in every state that prints it — check the manual's statements against the code

Just before releasing a new question dialog — after a design verification and several implementation reviews — a reader was asked to read only the operator-facing text. Eight findings: a word the manual does not use, a notice untrue in some of its states (the "directory is gone" notice was also printed when the directory had been replaced, and when only the body file had been removed), a notice that does not say what to do next, and text that existed in one language only. A second reader then checked the manual's statements against the code and found more.

- The manual said "in the line-by-line conversation you answer by a word". Another chapter defines that name as "input connected to a pipe", and in that mode the question is never asked. The word is taken when only the output is piped.
- The manual said "when a skill is not loaded, the model is told not to read it by other means". Two outcomes went through the error path and did not carry that sentence. One of them is the case where content nobody compared sits at the skill's path. The test already held an exception that let exactly that case through.
- The Japanese label was three columns off when padded with `%-8s`. `%-Ns` counts characters, not display width.

**Why:** a code review asks whether the behaviour is right. Whether a sentence is true in every state that prints it shows only when the sentence is the subject of the reading. A manual records its author's understanding, so the author's misunderstanding goes in with it.

**How to apply:**

- Before a release, list the text the feature prints. For each line, have someone who did not implement it name every state that prints it and check: is it true in each, does it say what to do next, is it the manual's word, is it there in every language.
- For each sentence of the manual that describes behaviour, have the reader point at the code. Check terms against the manual's own definitions.
- Put every sentence returned to the model — refusals and errors alike — in one test, and require the common clauses of all of them. A test's "except in this case" is a record of a defect.
- Pad by display width.

Origin: the release of the use-time skill compare in two agent runtimes (2026-11).

### When a design changes how work is structured, list what the old structure held without saying so — do not judge it by equal output alone

**Symptom:** Two agent runtimes rebuilt a file search's single sequential loop as a walker goroutine, a pool of workers and an ordered stream (2026-11). The design promised byte-for-byte equal output and judged the change with a characterization test whose references were the old output. Every test passed, and still the review before release found five issues. A directory swapped for a FIFO held the call past an interrupt, in process. Results waiting in order held whole files. Descriptors grew with depth. A root rotated mid-walk kept being read. The random test rarely crossed a block edge. The FIFO one was a class swept out earlier — an open that waits — come back through a new open.

**Why:** The old loop held many unwritten properties because it was one loop in the calling goroutine. Every open did not wait, memory was one file, descriptors were a few, every open resolved from the current root, and only counted files were read. The design restated one of them, the output, and the rest changed silently. The findings were not five accidents; each was a row of that list. Finding them by more review rounds means having the list discovered row by row from outside, which does not converge.

**How to apply:**
- In a design that changes structure (sequential to concurrent, in process to a child process, synchronous to asynchronous, one loop to a pipeline), list at design time what the old structure held without saying so. Give each row "same / fixed / accepted (why)" and how it is held. Look at waiting, cancellation, memory, descriptors, binding to state or roots, what is read (or written), permission checks, confinement, panics, goroutine lifetime.
- Hold a row a later edit can bring back with a test of the code's shape, not of behaviour. Here, "opens do not wait" became a test that walks the syntax tree, counts open-like calls, and rejects any outside the fixed shapes and a list with reasons. Check that it fails on the shape that nearly shipped.
- After the fixes, run one verification pass that asks only "is anything missing from the list?" and "is each row really held?", with its stopping rule (a serious finding goes back to design) fixed before it starts.

### When sorting against a table of decisions, read each row's handling column as written — do not infer it from the kind column and the default rule

**Symptom:** Merging two agent runtimes, every difference went into a settlement table with a kind (conflict, one side only, same) and a handling, under the default "on a conflict, one side wins". When the moved tests were sorted against the table, a row whose kind was conflict and whose handling was "apply both checks" was classified by the sorting sub-agent as "conflict, so the winning side wins", and the record took that as it came. The other side's check never went in. A later test, which turned each row into what must be present in the code, found it only as a missing field.

**Why:** The default rule applies where a row says nothing; a row's decision overrides it. The kind column says why a decision was needed, not what was decided. Whoever does the sorting can derive an answer from the short column (kind) and the default, and never read the long column (handling).

**How to apply:**
- In the sorting instructions, require quoting each row's handling column before classifying it. Do not accept a classification without the quote.
- When a result says "one side wins", reread that row's handling column yourself before accepting it.
- Where the table can be compared by machine, list per row what must and must not be present and test the code against that. A miss in prose sorting is caught there.

Source: reconciling tests while merging two agent runtimes (2026-11).
