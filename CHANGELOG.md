# Changelog

## 2026-12-24 (the builder's paths in a Swift release)

From releasing a menu-bar app.

- **release-engineering** (ja + en): a SwiftPM release build keeps the builder's absolute paths in its symbol table; `strip -S` before signing removes them, and `strings` does not show them

## 2026-12-23 (a right click on the status item)

From fixing a menu-bar panel that reopened when its icon was clicked again.

- **macos-gui** (ja + en): when clicks on your own status item are left to its action, leave only left clicks — a right click runs no action and nothing closes the panel; on a non-activating `NSPanel` the re-click after a click inside did close

## 2026-12-22 (an XML feed whose charset is only in its declaration)

From fixing a Shift_JIS feed that a fetch tool returned garbled.

- **config-and-io** (ja + en): charset detection made for HTML does not read the XML declaration — for XML media types read its `encoding` after the BOM and the header, and stop at `?>`

## 2026-12-22 (a toolbar picker that vanished at the minimum width)

From adding a period to a menu-bar app's analysis window.

- **macos-gui** (ja + en): a segmented Picker that does not fit the toolbar goes whole into "»", and one long label widens every segment — re-measure the window's minimum width when adding a choice
- **macos-gui** (ja + en): for labels cut to a narrow chart column, `collisionResolution: .disabled` alone is what matters, not the fixed frame (isolated)

## 2026-12-20 (Slack as a bot: members and thread replies, measured)

- **mcp-server-design** (ja + en): with a bot token, `conversations.members` answers for a public channel the bot is not in, and `is_member` is absent for DMs — check membership in `users.conversations` before returning members
- **mcp-server-design** (ja + en): `conversations.replies` returns newest first without `oldest` and oldest first with it; the parent heads every page — read a thread that may be cut off without `oldest`

## 2026-12-20 (Slack as a bot: Socket Mode, search and scopes, measured)

From measurements on a real workspace before designing an MCP server that uses Slack as a bot, with a watcher for replies and reactions.

- **mcp-server-design** (ja + en): Socket Mode resends an unacknowledged notice three times (about 3.5 s, 67 s, 6 min) and then drops it — deduplicate by `event_id` (not `envelope_id`), read again with a bot token on every reconnection (the connection token can neither read nor write), and advance "last alive" only on received frames
- **mcp-server-design** (ja + en): two connections of one app each get only some notices, out of posting order — one watcher per app, warn on `num_connections` above your own, order by `ts`
- **mcp-server-design** (ja + en): a mention arrives as `message` and `app_mention`, the bot's own posts arrive with `bot_id` and no `subtype`, 👍 arrives as `+1`
- **mcp-server-design** (ja + en): `assistant.search.context`'s `action_token` came only with mentions and DMs (not plain thread replies, unlike the documentation), worked at 19 min and failed at 32 min, needs no `agent_view`; `channel_types=private_channel` is silently ignored
- **mcp-server-design** (ja + en): read scopes from `X-Oauth-Scopes` on any response; `channel_not_found` also means "the bot is not in it"

## 2026-12-19 (defences against agents that run as the same OS user)

From the design of a virtual-workforce platform.

- **security** (ja + en): do not defend a tool's files against same-user agents runtime by runtime (Claude Code's sandbox covers only shell commands; Read, Edit and Write follow permission rules) — state that only operations through the tool's own control interface are protected, put everything else of the same OS user outside the trust boundary, add no watch that works only while the process runs, and treat registered parts as trust; real separation is another OS user

## 2026-12-19 (a platform designed around its first means)

From the design of a virtual-workforce platform.

- **development-process** (ja + en): define a platform as a core plus standard connection ports, write the platform's rules into the port contracts, describe the first means only as an example part that meets them, and move measurements about a means to the phase that first uses it

## 2026-12-19 (a record kind the extraction missed, and a call beside the loop)

From a transcript-aggregation CLI catching up with seven versions of an agent runtime.

- **llm-integration** (ja + en): to the entry on timing tool calls from a transcript — list record kinds from both the source and a count of real records (an extraction of every writing call still missed one), hold closed word sets against the writer's code rather than its design, and do not take the record of a call that runs beside the loop as a time boundary

## 2026-12-19 (an estimate that refused what would have fitted)

From an agent runtime that moves a conversation to another model.

- **llm-integration** (ja + en): correct the judgments made from the estimate alone — does it fit, can a compaction get under, how much tail to keep — by the ratio of the last request's count to its estimate; with many tool declarations bytes ÷ 3 ran 1.4 times the count; add a margin when judging a move to another model

## 2026-12-19 (a cancel that came too early, and a white render on the GPU)

From moving an image-generation CLI to a newer version of the C library it links through cgo.

- **build-and-packaging** (ja + en): a C library's cancel may act only while it is executing — check the context before the call, repeat the cancel until the call returns, and clean up only after the canceller has stopped; pass a `cgo.Handle` to C as `uintptr_t`
- **build-and-packaging** (ja + en): when a GPU renders pure white, look for the upstream issue first and test its workaround one part at a time — one setting alone fixed it, and it belongs in the model's definition

## 2026-12-19 (a grounding charge that was never there, and a model id without its generation)

From adding a new Gemini model to a usage-aggregation CLI's price table.

- **llm-integration** (ja + en): `toolUsePromptTokenCount` is charged by tool — what Google Search grounding fed back is free, URL context's bills as input; tell a generation's pricing rules by the table a model is listed in, not by its id prefix

## 2026-12-18 (a judge that approved without confidence)

From an agent runtime whose unattended runs had a skill's network access refused by the auto-approval judge.

- **llm-integration** (ja + en): when the judge refuses with "approve, not confident", measure the rulebook's wording before adding facts to the judgment; keep the judge's reason out of a denial the model reads unwrapped

## 2026-12-18 (fetching many objects in one call)

From an object-storage MCP server that gained a tool fetching many objects at once.

- **mcp-server-design** (ja + en): a limit on one fetch that every call waits for belongs to the fetch, not to each call; a panic in a goroutine a handler started does not reach the server's recover — carry it back and panic again

## 2026-12-17 (a registration that worked only in a terminal)

From an MCP server that did not start because of how its `--config` was registered.

- **mcp-server-design** (ja + en): a registration's `args` do not pass through a shell — show them as JSON, expand a leading `~/`, and say when a flag and its value arrived as one argument

## 2026-12-17 (read-only servers over three usage stores, and the GUIs that bundle them)

From adding MCP servers to three record-keeping CLIs and releasing the GUIs that bundle them.

- **testing** (ja + en): some dates have no midnight, and `time.Date` may answer with 23:00 of the day before — begin the date at the clock change, and name a day by its date rather than by the instant it begins
- **config-and-io** (ja + en): SQLite keeps the `-wal` beside what a link leads to, and `busy_timeout` must come before the first statement that needs a lock; a mark for rows of a run that may not finish belongs in the rows' own transaction
- **release-engineering** (ja + en): a CLI that turns a silent success into a failure can blank a GUI that bundles it — compare exit codes against the published build under failing conditions

## 2026-12-16 (a judge that was never called, and a path read from elsewhere)

From an agent runtime's release that lets calls from outside hand data to its resident worker.

- **llm-integration** (ja + en): a correct result does not show that the auto-approval judge passed the action — the rule layer may have; try an action that changes something outside, on each model in use, and lean the judge with one narrow line in the operator's rulebook
- **config-and-io** (ja + en): a relative path in a configuration is resolved by the process that reads it — it passed in a session and invalidated the whole set in a resident process started at `/`

## 2026-12-16 (a KMS permission for one bucket)

From naming the missing permission in a read-only MCP server for object storage.

- **security** (ja + en): without `kms:Decrypt`, S3 gives an encrypted object's metadata and refuses only its content, so a successful `HeadObject` proves nothing about reading; and a policy that allows the key for one bucket's objects only

## 2026-12-16 (a shell that corrupts itself, and a check that passed over dead children)

From an org-wide health check that crashed now and then near its end.

- **shell-scripting** (ja + en): macOS's bash 3.2 writes past its own table when a `< <(…)` inside a function lands on descriptor 256; most children it starts afterwards die, silently inside `$(…)` and `< <(…)`, and a check read that as "nothing found" and printed `[OK]` over a real violation (9 of 46 runs). Capture the output, look at the status, then read it. The earlier entry on per-file checks now says an external command also closes those descriptors.

## 2026-12-16 (what an official SDK drops and mislabels)

From the first release of a read-only MCP server for object storage.

- **mcp-server-design** (ja + en): an official SDK's listing can silently drop items when two kinds of element alternate in the response — test with alternating elements and compare counts; and an SDK's "expired" can be a renewal that failed to connect — look at the wrapped cause before asking for a sign-in.

## 2026-12-12 (a dedicated path chosen by a command, not by the model)

From an agent runtime's release that taught its model to draft runbooks for the resident worker.

- **llm-integration** (ja + en): to have a model take a dedicated path, make the entrance an operator command whose fixed preface and the operator's words form one user turn; put the how-to in the description of the tool called first, not in a tool of its own (read 0 of 20 times) nor the system prompt (no change); give each field a description; and refuse what cannot work in the tool, as a forced path lowers honesty (measured on a local 26B-class model, 20 conversations per arrangement; four requests checked once each on a cloud model).

## 2026-12-12 (a resident agent checked on the real machine, and an exception that stayed true)

From an agent runtime's release that added calls from outside to its resident worker.

- **containers-and-infra** (ja + en): check a resident agent on the real machine without touching the real state — the same job name swapped in with a test HOME (an immediate `bootstrap` after `bootout` was refused with error 5 until the job was gone), a plist outside `~/Library/LaunchAgents`, a separate `known_hosts` for ssh, the crontab put back, and waking detected by a jump of the wall clock that a DarkWake can split (measured on macOS 27.2).
- **testing** (ja + en): a third case for "the place of the fix is the place of the next defect" — an exception added to a 24-hour cutoff held for good when the entry it relied on was there but did not read; write the exception as the check the follower uses.

## 2026-12-10 (a side call outside a turn that rode the main client)

From an agent runtime's release, where automatic session titling first streamed into the TUI as the main answer and then, after a fix, sent a stale thinking level.

- **llm-integration** (ja + en): a side call that runs outside a turn must not reuse the main model client, which carries the UI's stream observer and the "show thoughts" switch; derive a copy without the observer when it is called, not at startup, so runtime settings such as the thinking level are read as they are then (found by two independent verifications; checked with fake-server tests and a probe, not on a real terminal or a real model).

## 2026-12-10 (two judgments started together, and a flag a test left on a shared command)

From an agent runtime's release, where the risk review's two judgments were made to start together and the race-detector runs met an order-dependent test.

- **llm-integration** (ja + en): measure each kind of backend before running two independent judgments at once (measured: 6% on a local server, 28% in total on Vertex, set by the difference in their lengths); wait for the cancelled one, and count a call as cut off by whether it was still running, not by the error's form.
- **testing** (ja + en): a test that leaves a flag such as `--version` on a shared cobra command makes later `Execute` calls do nothing; put flags back in `t.Cleanup`, run with `-count=2`, and find the other test by pairs.

## 2026-12-09 (a sum of leniently read numbers that made a report unprintable)

From the pre-release verification of a tool that aggregates agent transcripts, where a newly read time field could stop the whole report.

- **config-and-io** (ja + en): numbers read leniently and summed as `float64` can reach +Inf, and Go's `json.Marshal` then fails the whole document rather than the field (measured: 300 records with `1.7e308`, `json: unsupported value: +Inf`); bound the number where it is read to what the writer can write, and test with many odd values that the report still marshals.

## 2026-12-08 (a state display that called a worker that had just started unresponsive)

From an agent runtime's release, where the check on a real machine met a display the documents did not describe.

- **containers-and-infra** (ja + en): a display that tells alive from dead by a heartbeat needs a "just started" state; until the first heartbeat only the earlier process's is on disk, and its time must not be shown as the running process's. Measure what is shown right after an operation before writing it down.
- **config-and-io** (ja + en): refuse an empty flag value at the command's entrance for every string flag, not flag by flag.

## 2026-12-08 (a named config file that is absent, and a hand-off field only the tests filled)

From an agent runtime's release, where a mistyped `--config` started silently and a child process had never read its configuration.

- **config-and-io** (ja + en): a config file that is named and absent is an error, "absent means empty" is for the default location only, and one function turns an empty name into the default for every entrance (measured: a silent start on the environment, and a child that failed every time across five versions); a command that asks the configuration one thing decodes the file alone instead of loading the whole of it and dropping the error.
- **testing** (ja + en): a test helper that fills in a hand-off struct passes on values production never writes; six tests failed once the helper wrote the shape production writes.
- **shell-scripting** (ja + en): part of a zero-context patch applied with `git apply --cached --unidiff-zero` put a pure-insertion hunk on another line (measured once; the cause is inferred); build the intermediate content and place it in the index with `git hash-object -w` and `git update-index --cacheinfo`.

## 2026-12-08 (reuse of what a local server read, and thinking left out of the history)

From setting up an agent runtime on a local thinking model, where every round waited as long as the first.

- **llm-integration** (ja + en): a local inference engine may reuse what it read only when a request continues its previous input and whole output exactly, so a client that leaves thinking out of the history re-reads the prompt every round the model thought (42.5 s against 0.9 s with thinking sent back, measured without the agent); another engine for the same model reused it in every form (1.2 s); tell the cases apart with three requests sent straight to the server, and compare thinking by completion tokens, since engines count reasoning tokens differently.

## 2026-12-07 (`os.Root` and links inside the root)

From an agent runtime's runbook store, which read a link to another file of the set as that file.

- **config-and-io** (ja + en): Go's `os.Root` refuses a link that leads outside the root but follows one that stays inside, even with `O_NOFOLLOW` (measured; opening by path refuses it); a file that can be swapped is `Lstat`ed, opened and compared with `os.SameFile`, and tested with a link inside the root and with a swap between the two.

## 2026-12-04 (stopping a measured child gracefully)

From an agent runtime's harness that runs two builds side by side and stops a run on its timeout or the operator's Ctrl-C.

- **config-and-io** (ja + en): a child asked to stop with SIGINT (`cmd.Cancel`, `WaitDelay` as the grace) needs a process group of its own, or the terminal's Ctrl-C reaches it as well and a child that counts presses takes two steps at once, then exits without closing its session on the next press; work after an interrupt runs under `context.WithoutCancel` with a bound, since `signal.NotifyContext` swallows later signals; a fake child installs its handler first.

## 2026-12-04 (declarations kept fixed for MCP tools on request)

From an agent runtime's change to show MCP tools on request without changing its declarations: the field's cost records, the measurement of arguments read from text forms, and the check on the machine.

- **llm-integration** (ja + en): on a hosted model, a mid-session tool load changes the declarations and throws away the whole conversation's cache (0 against about 91% after a load, measured); fix the declarations, give tools' forms as text (the system prompt for those shown from the start, the conversation for the rest), and call through one tool resolved to the real name before approval and records. Arguments read from text forms were as right as from declarations on the hosted model (24 of 24 in each form, no paired difference), unlike the local server in the existing entry, which now points to this one.

## 2026-12-03 (the review of the protections; tests out of the real home)

From an agent runtime's review of the protections it had added (101 of them) and the cleanup of its tests.

- **development-process** (ja + en): review protections from a facts-only inventory built without verdicts, measure against the level already accepted (hooks and MCP commands with the same rights) rather than perfection, set a narrow-precondition finding against that level before fixing it, give a removing revision an independent pass that is not asked for new protections, and count a setting's readers before making it optional (a one-line saving needed about ten branches).
- **testing** (ja + en): when the sandbox treats `$TMPDIR` as scratch, repoint TMPDIR inside the test and use its sibling instead of the real home (a killed test left directories there); a package-wide `HOME` and `TMPDIR` side by side in `TestMain`; stop loudly when TMPDIR is under a shared place; forget per-process caches made inside a test's TMPDIR (an order-dependent failure); after moving the places, check with mutations and control cases that no check went hollow, and compare the skipped tests.

## 2026-12-03 (the budget, the breaker and notifications)

From an agent runtime's step that counts tokens, holds the worker after failures in a row and runs a notification command of the user's: four per-commit security reviews, two pre-release passes and the check on the machine.

- **security** (ja + en): trust a command run outside the sandbox with the user's rights by where it lies, and know what the placement check cannot see — a link count says only that no other name exists at the check (write through it, remove it, and it passes; the defence is that the sandbox cannot make the link, measured), a directory argument leaves its contents unjudged even when it is root's (`/Users`), and paths inside argument text cannot be judged.
- **testing** (ja + en): when a judgment depends on the machine's local zone and the test cannot swap it, move "now" through a day in 15-minute steps; a test with "now" fixed at one point missed a date read in the wrong zone in Japan time (confirmed by mutation).

## 2026-12-02 (the evaluation at intake)

From an agent runtime's step that has evaluators judge each task it takes in: the design's independent pass, the measurements on an attack corpus, and two pre-release passes.

- **llm-integration** (ja + en): Vertex blocks the request that asks a model to judge attack text, even with every safety filter off, and whether it does varies by call — record the finish and block reasons, treat a block as no answer, try again, reject in the end and never approve; rewording the criteria did not stop it (measured). Read a judge's answer strictly — exactly one object with exactly the defined keys, no repair — because the lenient reader's repair would turn a verdict-shaped string copied from the attack's text into an approval (read from the code); a no-answer's reason holds none of the model's words.

## 2026-12-01 (drafting runbooks from a session)

From an agent runtime's runbook step (making and managing the worker's runbooks from a terminal session): three pre-release passes and the check on the machine.

- **config-and-io** (ja + en): on macOS, creating one name with `openat(O_CREAT)` from several callers at once fails some with ENOENT — `os.Root.OpenFile` too; open a shared lock file by path (measured).
- **security** (ja + en): anyone who can read a file can hold a lock on it — bound the wait on a shared lock and decide each side's move when it runs out. A terminal's wrap removes the mark at a line's start — fold outside text yourself below the width, mark the continuations, count ambiguous characters wide. Do not let one digit answer a question whose "yes" writes.
- **testing** (ja + en): a test that measures with the function it tests misses that function's mutants; bound each test run's time in a mutation tool.

## 2026-12-01 (an agent's writes, sweeps and unattended records)

From an agent runtime's two releases before its runbook step (protected places; which session `--continue` resumes): measurements, an audit of its manual against the code, and the pre-release passes.

- **security** (ja + en): `os.Root` confines a write to the root, not to the directory judged — keep the landing directory open, make missing directories after the verdict inside it, run the same verdict on the read-back real path, and judge both a link's target and the name a rename replaces (a guarded name kept as a link to an ordinary file was judged Safe; measured). A sweep that removes old files opens its directory without following a link, reads every name, locks each file and re-checks it is the same and still old before `unlinkat` (four holes measured). Keep unattended runs' records out of "continue the last session" and out of a learner's view of a person's decisions: record the origin, take every approval record's source from one function, read by stretch. The existing entry on links outside the roots now says to judge the name as well as the real name.
- **config-and-io** (ja + en): when a reader keys records by path and byte offset, do not move existing files — only new records go to the new place; consider its ingest interval when removing old ones.
- **testing** (ja + en): a past-the-cap test can have its targets land inside the window by listing order — check the mutation restoring the cap fails; and suspect a "not caught" mutation first (a `< 0` that left the age check working).

## 2026-11-30 (a resident agent's children)

From an agent runtime's resident worker, Phase 3 step 2: its measurements, the check on the machine, and two pre-release passes.

- **containers-and-infra** (ja + en): a supervised child outlives its supervisor and leaves what it started (a SIGTERM'd one-shot child orphaned its shell command; MCP servers ended on stdin EOF) — record at spawn, stop groups only through their recorded leader (never your own), stop the record at the end of every run, record the run before starting the child and have the child watch `getppid()`. And: a TCC answer holds along a child chain (launchd job → child → sandboxed shell).
- **testing** (ja + en): a test of a launchd-run tool must replace launchd — a CLI test signalled the worker installed on the developer's machine.

## 2026-11-30 (a scroll bar over a form that fitted)

From gem-usage-lens-gui v0.3.1: a settings window sized to its form that drew a scroll bar on a Mac set to show scroll bars always.

- **macos-gui** (ja + en): in a window fixed to its content, a grouped `Form`'s scroll view is inset 32.25pt under a 32pt title bar, so it can scroll by a quarter point; disable scrolling, test that the scroll view has no vertical scroller in a `.fullSizeContentView` window, and look at windows with scroll bars set to always show.

## 2026-11-30 (gem-usage-lens reading nagent)

From gem-usage-lens v0.3.0: a diagnosis that reads the user's store, and the independent passes over it.

- **config-and-io** (ja + en): a `mode=ro` SQLite connection still creates `-shm` and `-wal` beside a WAL database; read someone else's database `immutable` when there is no `-wal`, test the files added to the directory, and hand the path over as an escaped `file:` URI — a raw path is a DSN, cut at `?`.

## 2026-11-30 (a resident agent under launchd)

From measuring launchd, sleep, the screen lock, TCC and the keychain on one Mac before designing an agent runtime's resident worker, and from two pre-release passes over its key-file setting.

- **containers-and-infra** (ja + en): leave launchd only to keep a process running — `StartInterval` counts awake time, `StartCalendarInterval` folds what was missed into one run, `KeepAlive` restarts 10 s after the previous start (at once after a long run), `SuccessfulExit = false` keeps exit 0 down, the environment has no Homebrew PATH and no LANG, jobs run during DarkWake, and a repointed link survives while an in-place overwrite is killed. And: under launchd a protected folder stops the call until someone answers (still waiting after nearly 4 minutes), the dialog is for the binary's identifier, and `tccutil` cannot remove one program's answer — grant access under launchd while someone is there.
- **security** (ja + en): judge whether a place is protected by the enforcer's own rule on the resolved real path — a credential name anywhere in the path, a `../` escape, a linked directory, a hard link and a FIFO each defeated a key-file check that looked right; test the check against the real profile.

## 2026-11-30 (agent-report learning to read nagent)

From agent-report v0.4.0: reading a third agent runtime's transcripts, and the three independent reviews before the release.

- **config-and-io** (ja + en): Go's `omitempty` drops an empty map as well as a nil one, so an item meant to be absent only for other kinds vanished when empty; build a non-nil map for the kind that has it and tag it `omitzero` (Go 1.24+), and pin it with a test that fails when mutated back.
- **llm-integration** (ja + en): in an agent transcript, an absent key can mean different things across the writer's versions and its `omitempty` serialisation (no `args` meant empty arguments, a parse failure that ran, or one that was refused); tie the handling to the record the writer writes for the behaviour, and verify a reviewer's proposed fix as a fixed diff too.

## 2026-11-30 (merging two agent runtimes into one)

From building nagent out of gem-agent and lagent: setting up its attachment relay, and reconciling the moved tests against the settlement table.

- **llm-integration** (ja + en): relaying a file to Vertex as `gs://` takes objectCreator and objectViewer on the bucket and serviceUsageConsumer on the project for the caller, measured by removing each role in turn; Vertex reads the object with its own service agent, so a same-project bucket needs no grant for it (another project's bucket was not measured).
- **development-process** (ja + en): when sorting against a table of decisions, read each row's handling column as written; the kind column and the default rule do not decide a row whose handling says otherwise. Require the quote in the instructions, reread any "one side wins", and test the code against the table where it can be compared by machine.

## 2026-11-30 (server text that wrote lines of its own into the runtime's)

From lagent #3 and the reviews of its fix in gem-agent and lagent.

- **llm-integration** (ja + en): fold text someone else wrote (an MCP server's instructions and tool descriptions, a model's answer after reading them) to one line before it rides a line, list or labelled section the runtime writes, and quote it as theirs with escaping. A length cap bounds length, not shape, and a nonce tag does not stop a forged label line inside it.

## 2026-11-30 (a lint gate that never looked at formatting)

From finding gofmt drift in two agent runtimes whose `make check` had kept passing.

- **testing** (ja + en): golangci-lint v2 checks formatting only when gofmt is enabled under `formatters`, apart from `linters`; enable it, watch it report the existing drift before formatting, and count drift over tracked files only when a module cache sits inside the repository. Where many repositories run no linter, put the gate in the organization's check over tracked files instead (3 of 92 Go repositories checked formatting; 20 held 49 drifted files).

## 2026-11-29 (the MCP servers moved onto the tool-conventions module)

From moving the 32 in-house MCP servers off their copied conventions onto nlink-jp/mcptool (organization ADR-031) and the independent passes before each release.

- **mcp-server-design** (ja + en): the entries on structured errors, fd-level stdout isolation, required-argument type assertions and work that outlives a call now say what nlink-jp/mcptool holds (`mcptool.Error`, `serve.GuardStdout`, typed decoding, `serve.Run` and `mcptool/job`); the principles stand.
- **testing** (ja + en): the MCP E2E harness entry says an nlink-jp server is opened with nlink-jp/mcp's `client` or mcptool's `tooltest`, never with a hand-written handshake.
- **mcp-server-design** (ja + en): "port a proven skeleton" becomes "build on the shared module — do not port a skeleton", with what a move easily misses: hold the signals until child resources are cleaned up (`serve.Run` releases them once `Serve` returns), stop background jobs at the signal, recover in goroutines a job starts, set `ShutdownGrace` above a cleanup bound, compare answers down to how values are written (UTC times), keep the caller's mistakes (ENOTDIR) apart from I/O failures, read the code constants from source to hold the error table, and compare before and after with mcpsnap.

## 2026-11-28 (a check that the MCP handshake stays inside the protocol module)

From adding the organization check that every MCP server, client and relay is on the shared protocol module and spells the handshake nowhere else.

- **testing** (ja + en): a check that a string stays inside a shared part reads only where a misreading stays silent. Read the tests too and 89 files hit, most of them data or lines handed to a helper on the part's client. Count and sort the hits before listing exemptions, name an exception in code that ships by its line, judge stale names only inside the repositories read, and take the broken-case controls on a scratch clone.

## 2026-11-28 (twelve mcpserver-family servers moved onto the MCP module)

From migrating the family-C servers (async jobs, a resident engine, a browser, podman analyses) onto nlink-jp/mcp and the three independent passes before their release.

- **mcp-server-design** (ja + en): work that outlives a call is cancelled and waited for after `Serve` returns, before its resources are freed (a timed-out wait frees nothing; a worker checks the ctx after dequeuing). Do not tie what outlives a call to the call's ctx — a process it starts (`exec.Command`, ended by its owner) or the cleanup of a request already sent (`WithoutCancel`, state kept as "stopping").
- **containers-and-infra** (ja + en): killing the local `podman run` client leaves the container running even with `--rm` (measured); name each run and remove it with `podman rm -f`, since `podman kill` refuses a container still "Initialized".

## 2026-11-28 (eleven lookup servers and a container server moved onto the MCP module)

From migrating family A's lookup servers and data-toolbox-mcp onto nlink-jp/mcp and the two independent passes before their release.

- **mcp-server-design** (ja + en): once cancellation reaches the server it is not a failure — stop at every stage and check again before writing; test a cancellation at every stage, with a stand-in that answers and cancels.
- **containers-and-infra** (ja + en): killing the local `podman exec` client leaves the command running inside the container (measured); end it there too, let create and remove finish, and run the integration test on a long-running image.
- **testing** (ja + en): a relay helper or a stand-in that answers for the peer makes a test of that answer prove nothing; fail on the peer's lines and record what a stand-in is given.

## 2026-11-27 (an OAuth discovery probe that stopped hand-writing `initialize`)

From replacing a relay's hand-written discovery probe with the shared module's opening, measured on four real upstreams.

- **mcp-server-design** (ja + en): an unauthenticated discovery probe sends the ordinary opening the shared part builds (the measured servers authenticate before reading the body; GET was not answered with 401). When a one-shot Conn drives a client opening, return one sentinel for every outcome (a deadline error makes the opening fall back and send again) and close the Conn yourself (a failed opening returns nothing to close).

## 2026-11-27 (a desktop agent archived instead of migrated)

From archiving a Wails desktop agent whose MCP support could not follow the dual-era revision without a rewrite.

- **development-process** (ja + en): archiving also breaks links into the umbrella (`<series>/tree/main/<tool>` returns 404 once the submodule leaves), setup guides slip through a name search (three earlier archives were still listed as tools to install), and a conventions "used by" list can lose its last active project.
- **mcp-server-design** (ja + en): a stdio client waits for its answer by id in one read loop — reading one line and comparing ids fails the call on a single notification sent before the answer.

## 2026-11-27 (a dual-era MCP module, reviewed before its release)

From writing the organization's MCP protocol module and the independent passes before its first release.

- **mcp-server-design** (ja + en): answering a peer's requests with one goroutine each lets a flood grow without bound — one writer and a bounded queue, dropping when full.
- **mcp-server-design** (ja + en): when an answer and the connection's end are both ready, `select` picks either — look at the answer channel first; the same holds for a write finishing at its deadline.
- **testing** (ja + en): standard-library APIs newer than the `go` directive compile on a newer toolchain — `go vet`'s stdversion reports them, and `GOTOOLCHAIN=go1.X.Y` runs the real one.

## 2026-11-27 (an MCP revision without the handshake, and servers that echoed the version)

From measuring how clients and servers meet MCP 2026-07-28, and fixing twelve stdio servers that echoed the requested protocol version.

- **mcp-server-design** (ja + en): a handshake-era `initialize` answers with the requested version only when the server meets that revision's requirements, and with its newest otherwise — 2025-03-26 requires accepting JSON-RPC batches; suspect existing tests that assert the echo.
- **mcp-server-design** (ja + en): before migrating to the handshake-free revision, measure each side's era with a probe server — Claude Code 2.1.311 probes with `server/discover` and falls back; GitHub's hosted server and Obsidian's plugin are dual-era, Slack's is legacy; an HTTP relay that sends no `MCP-Protocol-Version` / `Mcp-Method` breaks once its upstream goes modern-only.

## 2026-11-27 (a link check that stopped reading at the 250th document)

From the org health check passing while it printed `Too many open files` and awk encoding errors on a repository with 758 tracked documents.

- **shell-scripting** (ja + en): a check that reads files one at a time can skip the ones it could not read without a word — bash 3.2 keeps a process substitution opened inside a function until the function returns, macOS awk under a UTF-8 locale stops at an invalid byte, and git quotes non-ASCII paths. Read every file in one process, run ASCII-only awk under `LC_ALL=C`, list paths with `core.quotePath=false`, and report a file that cannot be opened.

## 2026-11-26 (an agent's memory, tidied twice)

From two stocktakes of the maintainer's agent memory: drift at 185 files, and drift plus duplicate bodies at 468.

- **development-process** (ja + en): an agent's long-lived memory rots silently and duplicates under new names. Keep re-derivable values out of the index, descriptions and bodies. Rewrite a project's memory when the project moves. List the descriptions before writing a new one. Keep each lesson in one place, with project records linking to it. Make the mechanical checks a script, and merge duplicates only after reading both bodies.

## 2026-11-25 (a macOS floor lowered, and its cask checked on a VM)

From lowering a Swift GUI app's minimum macOS from 27 to 26 and installing the released cask on a macOS 26 VM over ssh.

- **build-and-packaging** (ja + en): lower an app's minimum macOS on measurements — run the existing tests and harness unchanged on the older OS and compare with the record — and check every place that states the floor (`Package.swift`, `Info.plist`, the cask, the READMEs) against one another.
- **release-engineering** (ja + en): over ssh, a cask's first launch stops at a confirmation dialog while its process exists — judge launch by a window (`CGWindowList`, no Screen Recording grant needed); on a borrowed machine set `HOMEBREW_NO_INSTALL_CLEANUP=1`, and remove the download cache, which uninstall leaves.

## 2026-11-25 (a container image built from uv.lock)

- **containers-and-infra** (ja + en): build a Python image from `uv.lock` with `uv sync --frozen --no-install-project` (hashes verified), not `uv tool install .`; do not build the project itself, because its build backend is not in the lock.

## 2026-11-25 (a lock forked by Python version)

- **release-engineering** (ja + en): an advisory that survives `uv lock --upgrade` can sit in a fork of the lock for an old Python patch range; raising `requires-python` removes it.

## 2026-11-25 (a gate that stopped after the version was spent)

From taking a DuckDB security fix into four tools, one of which stopped at its vulnerability gate after its Release existed.

- **release-engineering** (ja + en, 2): run the vulnerability gate on the release commit before the tag, and create the Release only after the build and verification pass — a gate that stops after the Release exists leaves an empty Release and a spent version. And a Python lock file accumulates advisories in transitive dependencies silently; `uv audit --frozen` as `make vuln` exits 1 on a finding.

## 2026-11-23 (a search made faster, and what the loop held)

From speeding up the file search of two agent runtimes, and its three verification passes.

- **config-and-io** (ja + en, 2): `os.Root` walks from the root on every open — a walk over many files opens each directory as a root (through `name/.`, which refuses a FIFO at once) and its files by one name; side-by-side reads applied in walk order. And in a line-by-line search, checking a block first pays only for a pattern with a literal prefix; parse with `syntax.Perl` and leave out text anchors.
- **development-process** (ja + en): when a design changes how work is structured, list what the old structure held without saying so before judging the change by equal output; hold a row a later edit can bring back with a test of the code's shape; bound the verification of the fixes to that list.

## 2026-11-19 (a rewrite that reached string literals)

From the pre-release review of two restructured agent runtimes.

- **development-process** (ja + en): two points added to "Rewrite locals
  into struct fields from the type checker's resolution": a text
  substitution used to tidy up after the rewrite reached two messages,
  so compare every string literal before and after with a parser; and a
  characterization judges only the paths its scenarios take.

## 2026-11-19 (every file now has sections)

The eight files that had no sections, and wrote every entry as `##`, now
have sections, with entries as `###` as AGENTS.md's entry format asks. Every
file in `docs/` now has the same shape. No text changed — each file was
checked line by line against its previous version, and ja and en against
each other; each entry keeps its order inside its section.

- **testing** (88 entries): Real data, E2E & real boundaries · Test tooling &
  runs · Test design · Measurement, observation & evidence · GUI, terminals &
  drawing · Gates & verifying the verifiers · Porting & compatibility.
- **release-engineering** (28): Signing & notarization · Verifying what is
  shipped · Versions, publishing & procedure · Dependency vulnerabilities.
- **embedded** (29): M5Stack & peripherals · Build, flashing & tools · BLE ·
  ESP32 resources & crypto.
- **shell-scripting** (18): Shell dialects · Syntax & exit-status pitfalls ·
  Operational scripts & checks · git pitfalls.
- **containers-and-infra** (16): Podman & containers · Virtual machines ·
  macOS system (launchd, volumes) · Operations (logs, SSH, ports, config).
- **build-and-packaging** (11): Cross-compiling & cgo · Pinning & patching
  dependencies · Build environment & artifacts.
- **graphics-and-fonts** (6): Fonts · Typesetting.
- **web-ui** (4): CSS & layout.

## 2026-11-19 (four more files: entries back under their sections)

Same defect as llm-integration earlier the same day: entries appended at
section depth, and the `###` entries after them showing as their children.
No text changed — each file was checked line by line against its previous
version, and ja and en against each other.

- **config-and-io** (ja + en): 12 entries moved under their sections; a new
  section "Time & communication" holds the four about time budgets, time
  bounds and send windows.
- **development-process** (ja + en): 20 entries moved; a new section
  "Verification & review" holds the four on independent verification,
  audit findings, "out of scope" and on-screen text.
- **macos-gui** (ja + en): 17 entries moved; new sections "Networking
  (Network framework)" and "System APIs".
- **security** (ja + en): 49 entries moved, two of them from before the
  first section; new sections "Agent approval & permissions", "Sandboxing &
  path containment", "Parsing and displaying untrusted data", "Network &
  TLS" and "Designing safety mechanisms".
- **testing**, **build-and-packaging** (ja + en): these files have no
  sections and write every entry as `##`; the 15 and 1 entries written as
  `###` showed as children of the entry above them, and are now `##` like
  the rest. Whether the eight section-less files should gain sections, as
  AGENTS.md's `###` entry format implies, is left open.

## 2026-11-19 (llm-integration: entries back under their sections)

- **llm-integration** (ja + en): 21 entries that had fallen outside the
  section structure are moved under a section and written as `###`, as
  AGENTS.md asks. Two whisper entries had been written at section depth,
  and every `###` entry appended after them showed as their child in the
  outline. The two whisper entries open a new section, "Speech recognition
  (whisper)"; the usage, pricing, retry and SDK-update entries join
  "SDK & API" beside their neighbours; the session-cost entry joins "Token &
  budget management"; the rest join "Agents & subagents" in their original
  order. No text changed.

## 2026-11-19 (a new model's availability, and the pricing sync after it)

From adding a newly released model to a usage tool's rate table.

- **llm-integration** (ja + en): one new entry. Check a model's availability
  on the provider's model list rather than in the press — "replaces" placed
  the new model in the line-up while the lifecycle table kept the older model
  for another eleven months or more; read the existing models' retirement
  dates on the same page, and keep retired models in the rate table.
- **llm-integration** (ja + en): the entry on rows a pricing page did not
  print gains three points — re-check last sync's unprinted rows (the wording
  slid back to "no change" with the entry already in place), read a carried
  value's support from the row that names the model (two models' rows shared
  a number), and list per-modality prices the records cannot split.

## 2026-11-19 (output an inline TUI loses)

From fixing, in two agent runtimes, notices that never reached the
screen under the TUI.

- **config-and-io** (ja + en): one new entry. Besides freezing, an inline
  Bubble Tea TUI loses a line three ways — a write to the terminal while
  it runs, a `Send` after `Run` returns, and a library's own error handler
  writing to stderr from its goroutine; list all three before fixing one,
  and assert after a later redraw.

## 2026-11-18 (restructuring a large function behind a characterization)

From restructuring the 1,900-line function that assembled an agent
runtime's session, and the review before its release.

- **testing** (ja + en): three new entries. Record what a large function
  does as a characterization before restructuring it — the test binary
  re-run as a child, the outside service scripted, the reference taken
  on the unchanged commit; feed a child REPL one prompt at a time, or the
  lines arrive as one paste; a source-reading wiring test passes on
  nothing once the code moves to another file.
- **development-process** (ja + en): one new entry. Rewrite locals into
  struct fields from the type checker's resolution of each reference,
  not by text substitution.

## 2026-11-18 (accepting an id's prefix)

From the release review of a cleanup command that began taking a session
id's prefix.

- **development-process** (ja + en): one new entry. A full id that finds
  nothing must not fall through to the prefix search, where ids can
  extend each other; refuse a prefix on a truncated listing; count a
  target named twice once.

## 2026-11-18 (judge a finding by where it starts, and take out what was built without that)

From reviewing, with the operator, what two agent runtimes had built
against findings since their last few releases, and taking most of it out.

- **security** (ja + en): one new entry, "Judge a finding by where it
  starts before building against it". Three entries it replaces are
  removed — compare trusted content at every read and hold the returned
  bytes, count the open that waits on a FIFO at every entrance, and a
  sandbox check must hold its probes — because both runtimes took those
  mechanisms out. The bullet "the file can re-trust; it cannot un-pin" in
  "Pin an agent's trust to content" now says a file that was read is the
  record. The entries on keys typed ahead and on bounding a walk stay,
  with a note that the runtimes later took those mechanisms out.

## 2026-11-18 (a sandbox check that acted by path where the sandboxed can write)

From fixing the startup sandbox checks of two agent runtimes, and the two
independent reviews before their release.

- **security** (ja + en): one new entry. Probes placed where a sandboxed
  lane writes can be replaced between their making and their use: hold the
  directory and act through it by one name; make the control the checker's
  own; compare a file's identity "now" with "now" (FAT and exFAT renumber a
  file at its first write); count only a command that ran to its own end
  as a refusal; clean up only what was made.
- **config-and-io** (ja + en): one new entry. On APFS a loop renaming a
  directory makes every open of a file on the volume wait, for every
  program.

## 2026-11-17 (the trust record a running session compares against)

From fixing `/clear` and the content pins in two agent runtimes, and the
three review rounds before their release.

- **security** (ja + en): three new bullets under "Pin an agent's trust to
  content". Comparisons read the policy file as it is at that moment, not
  the startup copy; once the file is the record, "no pins" fails open, so
  the file can re-trust but cannot un-pin; state what an invariant rests on
  before claiming it, and set the stopping rule before the last round.
- **development-process** (ja + en): one new entry. A port that drops a
  callback also drops every other duty the callback carried.

## 2026-11-16 (a thinking level the SDK does not name)

From adding a new model generation's top thinking level to a CLI agent.

- **llm-integration** (ja + en): one new bullet under thought signatures. A
  level without an SDK constant goes on the wire as its string; models
  without it refuse it with a 400 rather than ignoring it; the level words
  live in one list with no per-model table, and the hand-spelled value is
  held by a test through the real SDK client.

## 2026-11-13 (a pricing page's missing row and its footnotes)

From a usage tool's price sync for a newly released model.

- **llm-integration** (ja + en): one new entry. A check against a pricing
  page records the rows the page did not print and the charges that appear
  only in footnotes, and the independent verifier is given the text that was
  read rather than the conclusion.

## 2026-11-13 (labels over bars, and an overlay that followed the picker)

From two menu-bar usage apps' analysis windows.

- **macos-gui** (ja + en): two new entries. A Swift Charts horizontal bar
  chart drew its string-axis labels on top of the bars, in an app and in the
  fork it came from; and an overlay read against asynchronously loaded data
  must follow the condition the data was loaded for, not the picker's value.

## 2026-11-13 (a patched vendored dependency, and a workaround that did not reach)

From an image-generation CLI's release, where a pre-release review found a
regression the catalog models could not show.

- **build-and-packaging** (ja + en): two new entries. A local patch to a
  vendored dependency needs applying, rebuilding and verifying checked
  separately, and in a nested submodule the defaults fall short of each; and a
  workaround through a dependency's settings leaves what the settings do not
  reach, found by building an input that meets exactly one condition.

## 2026-11-12 (a partial read compared with the whole record)

From making a work-time logger's totals and its timeline read the same samples.

- **testing** (ja + en): new entry. "The output did not change" pins the old
  error when the old output came from a partial read; test against the
  derivation from the whole record, treat a sample added as a neighbour as a
  marker, and keep each rule's reach inside the read margin.

## 2026-11-11 (defects a verification found outside its question)

From a work-time logger's release, where defects reported outside the
verification's question were first left and then fixed.

- **testing** (ja + en): new entry. A loop that advances by rebuilding a time
  from calendar fields stops on the night the clocks go back; advance by adding
  to the instant, split local hours on UTC quarter-hours, and test zones the
  development machine is not in.
- **development-process** (ja + en): new entry. "Out of scope" bounds the
  question put to a verifier, not what gets fixed; ask separately for defects
  noticed, and fix them in the same release.

## 2026-11-11 (a neighbour-dependent rule added at aggregation time)

From counting the minutes between leaving a desk and the display sleeping as
absence, in a work-time logger that stores only raw samples.

- **development-process** (ja + en): new entry. A rule that judges a span by its
  neighbours answers differently at the edges of what was read; padding and
  clipping to fix that changes the output even with the rule off; a rewritten
  list can mislead a routine that used it as a marker; and two copies of a
  computation are made one before a rule is added to either.

## 2026-11-11 (a day-column chart whose labels were never thinned)

From redrawing a work-timeline chart so that 90 day-columns fit one window.

- **macos-gui** (ja + en): new entry. A Swift Charts string axis labels every
  category whatever `AxisMarks(values:)` is given, a label wider than its column
  is truncated unless it has a fixed width, and a gradient on a bar spans that
  bar's own extent — found only by rendering the widest case and looking.

## 2026-11-11 (a SPICE client reaching guests through an HTTP CONNECT proxy)

From adding a virtualisation platform's proxy route to a macOS SPICE client,
measured against a real node before designing and again after implementing.

- **macos-gui** (ja + en): two new entries. A Network framework proxy
  configuration is bypassed without a word when the target is one of the
  machine's own addresses; a refusal by an HTTP CONNECT proxy stops at `waiting`
  with a POSIX error and never reaches `failed`, and so does a missing Local
  Network permission, with a different code that must not be taken for a refusal.
- **testing** (ja + en): two new entries. Do not check an interoperating peer
  more strictly than the reference implementation does; read a number in an
  error as a byte count before a dimension. Reaching a LAN peer from
  `swift test` is not evidence that the application can: the Local Network
  permission belongs to whatever launched the process.

## 2026-11-11 (a cached-input price carried over as a ratio)

From adding a second new-generation model to a usage aggregation tool's rate
table, where the pre-release review found the first one's cached input priced
at twice the page's figure.

- **llm-integration** (ja + en): new entry. Pin a rate table's secondary
  columns as the prices the page prints, not as a shared ratio; hand a reviewer
  raw page figures; a too-high price raises no warning, so point users at the
  recompute.

## 2026-11-11 (a Linux port of an agent runtime, declined)

From measuring whether a sandbox built on Seatbelt's denial by name could be
reproduced on Linux.

- **security** (ja + en): new entry. Unprivileged Linux sandboxing (Landlock,
  user and mount namespaces) protects a file that exists and cannot refuse the
  creation of a new one by its name; a path UNIX socket stays reachable.

## 2026-11-09 (certificate pinning in mcp-bridge)

From adding a certificate pin for devices on a local network, and the
independent review that found a way around it.

- **security** (ja + en): new entry. Pin the certificate of a device that cannot
  pass verification rather than turning verification off; pair
  `InsecureSkipVerify` with an exact match on the leaf, and refuse redirects off
  `https`, because Go keeps `Authorization` across a redirect to the same host
  whatever the scheme (reproduced against Go 1.27.3).

## 2026-11-09 (lagent's added directories)

From the design and pre-release reviews of porting gem-agent's added directories.

- **config-and-io** (ja + en): new entry. A list in the global config applies to
  every project, so a refusal that depends on this session skips with a note.
  The `prog.Send` entry gains the case of sending while holding a lock Update
  takes.

## 2026-11-09 (a repository audit of the agent runtime; the audit skill's release)

From code-audit's first full run on gem-agent (standard profile) and the fixes,
accepted limits and one reversal that followed, and from the audit skill's four
end-to-end runs before its own release.

- **development-process** (ja + en): new entry. Before fixing an audit finding,
  ask whose act makes it happen and whether the behaviour is specified: a high
  on piped stdin was the documented script path, composed by the operator like
  `curl … | bash`, and was withdrawn after two review rounds; when offering
  options, include "not a defect".
- **security** (ja + en): three new entries. What a privileged build trusts
  must sit outside every allow — a Seatbelt denial by name does not survive
  renaming a writable ancestor (measured with `sandbox-exec`); an approval
  prompt must carry the whole call, and no layout can prove which row is which
  (tabs under `Hardwrap`, clipping a joined string, `%v`); a directory a
  sandboxed lane can write and a resume reuses is refused if it has become a
  link (`MkdirAll` succeeds on a link; measured).
- **security** (ja + en): two new entries from the audit skill. The nonce goes
  on the closing wrapper tag as well as the opening one; a sub-agent return
  that spells the operator's login or an absolute local path is refused where
  artifacts bound for a shared place enter the books.
- **llm-integration** (ja + en): new entry. Print a sub-agent's output contract
  from the schema — a parent that retypes the field names drops some.

## 2026-11-08 (design before implementation; bounded independent passes)

From a mail-dissection tool that went from its RFP to code and did not converge
in six review rounds, and the retrospective behind ADR-029.

- **development-process** (ja + en): new entry. Do not go from the RFP straight
  to code: write an architecture, a detailed design and a development plan,
  check the design against the requirements, and get it approved first; an
  unwritten practice (it existed in 2026-04) drops out as the work follows the
  written rules, so write it back into the templates and skills.
- **development-process** (ja + en): "An independent pass converges in rounds"
  revised and renamed — a pass is bounded before it starts (what against what,
  how many, when to stop; default one plus one over the fix diff), with a
  correction note; the reference in **security** follows the new title.
- **security** (ja + en): new entry. Building a tree with `golang.org/x/net/html`
  allocates quadratically for some inputs (text broken by end tags; formatting
  elements with many attributes reopened many times — measured on v0.52.0), and
  `Parse` refuses past 512 open elements: cut attacker HTML down before the parser.

## 2026-11-08 (a mermaid CLI and its skill)

From building mermaid-to-png, the command-line front end to the organization's
mermaid engine, with a bundled skill.

- **config-and-io** (ja + en): two new entries. A CLI whose output is complete
  in memory should write it in place as a shell's `>` does: write-and-rename
  replaced read-only files, widened modes, ignored the umask, broke links and
  `/dev/stdout`. Go's `flag` stops at the first non-flag, and agents write
  `file -o out`: resume parsing after each file name.
- **development-process** (ja + en): new entry. Check "not installed" before
  "not visible" (`command -v`, and the past decision not to ship), read
  transcripts up to the fumbling, and test a skill with ordinary requests that
  name neither the tool nor the trial, in fresh sessions.

## 2026-11-07 (a lenient parser rebuilt; Authentication-Results; library moves)

From moving four mail tools onto the shared mail parser and rebuilding its
lenient address reader.

- **security** (ja + en): two new entries. A lenient parser written by
  searching and slicing strings took six review rounds that each added a hole;
  write it as a lexer and a small grammar, state the output contract, and hold
  it with a property test on random hostile input. Receiving servers add
  Authentication-Results on top, so judge from the top field; in 12 real
  messages, 10 had several fields that disagreed through honest forwarding.
- **testing** (ja + en): new entry. A `strings.Builder` held by value in an
  element of a slice that append grows panics on the next write (found by
  fuzzing); the regression test must write before the copy.
- **development-process** (ja + en): new entry. Don't split a move onto a
  shared library into one independent agent per consumer: shared plan first,
  library fixes first, implement and release in one place, check the
  irreversible steps with a local tag.

## 2026-11-07 (reading attacker-composed mail)

From mailparse's development and its two independent pre-release reviews.

- **security** (ja + en): two new entries. Go's `mime.ParseMediaType` drops
  every parameter when one is malformed and decodes RFC 2231 only for UTF-8,
  so an attacker can hide an attachment's name; and converting 8-bit values
  before tokenizing lets a Shift_JIS trail byte 0x5C eat a quoted-string
  escape and add a mailbox.
- **config-and-io** (ja + en): new entry. Undeclared ISO-2022-JP is 7-bit and
  passes ASCII and UTF-8 checks; look for its escape sequences first.
- **testing** (ja + en): new entry on Go fuzz runs stalling while minimizing
  large inputs (`-fuzzminimizetime`); the `\u`-escape entry gains cases (raw
  strings, heredocs, a soft hyphen past an enumerated list — refuse by
  Unicode class).
- **development-process** (ja + en): the independent-pass convergence entry
  gains a case: about 45 findings, then 10 on the fix diff, two of them
  regressions the fixes introduced.

## 2026-11-07 (upstream error text; call-scoped state on long-lived servers)

- **security** (ja + en): new entry. An upstream API's error message can quote
  the credential that was sent (a bad-key 401 repeated the key's leading part);
  build error text from the status and a machine code only, and measure each
  keyed API's bad-key response before writing the client.
- **mcp-server-design** (ja + en): new entry. State meant for one call must be
  cleared at the start of each call, or carry an expiry: a rate-limit block
  kept on an engine lasted an MCP server's whole life after one 429. Found by
  cert-lookup's pre-release review.

## 2026-11-07 (config syntax errors quote the value)

- **security** (ja + en): new entry. The TOML decoder's syntax error quotes up
  to 40 characters of the token it could not parse, so an API key written
  without quotes reached stderr and MCP client logs. Report line and column
  only, test it, and check the path when porting a loader. Found by
  vpn-lookup's pre-release review; opencti-lookup fixed in v0.1.2.

## 2026-11-07 (a key the upstream accepts silently)

- **mcp-server-design** (ja + en): new entry. An API that answers an invalid
  key like an unregistered caller cannot confirm from a response that the key
  took effect; a key placement that looks safer (the POST body) was silently
  ignored. Confirm through the account's usage counter, expecting it to lag,
  and pin the placement in the client. Measured while building vpn-lookup.

## 2026-11-07 (custom-header keys across redirects)

- **security** (ja + en): a bullet added to "A credential may follow a redirect
  only within the domain the request started in". Go strips `Authorization`,
  `WWW-Authenticate` and `Cookie` on a cross-domain redirect but not a custom
  header such as `api-key`, so a client that sends its key that way to an API
  that never redirects should refuse to follow. Reproduced by malware-lookup's
  pre-release independent review.

## 2026-11-07 (TLS certificate refusals in Go)

- **security** (ja + en): new entry. Explain a refused certificate from the
  certificate the server sent, not from the error type. On macOS with the
  system verifier, expired, not-yet-valid and client-only self-signed
  certificates also come back as "unknown authority", and Go reports
  not-yet-valid with `Reason: x509.Expired`. A CN-only certificate is refused
  whoever issued it, so pointing at the CA setting sends the operator round a
  second failure. Measured from opencti-lookup against a production instance
  and its tests.

## 2026-11-05 (the evidence copy route on a local model)

- **llm-integration** (ja + en): two bullets added to the evidence-copy entry.
  On a local model the same route was taken in 0 of 10 and 1–2 of 10 runs, and
  correcting the facts line did not move it; record that as the model's
  property instead of compensating in the runtime. A local server rejecting
  requests makes runs a probe may count as valid "no evidence"; check each
  run's server errors first.

## 2026-11-04 (skills bundled with three MCP servers)

- **testing** (ja + en): new entry. Hold a bundled skill to its server with a
  closed vocabulary derived from the server: its tools, schema properties, codes,
  tags and the keys its parser accepts. Also run the skill's templates and
  examples through the server's parsers. This found three unusable templates and
  a code missing from get_usage. One-word names cannot be told from prose, so say
  they are not checked.
- **release-engineering** (ja + en): new entry. Make a separate release asset a
  prerequisite of make package and verify-release. verify-release fails on a
  missing, extra-file, stale or -dirty zip. One skill had reached 2 of 19
  releases while its build step lived only in prose.

## 2026-11-04 (evidence an agent re-typed instead of copying)

- **llm-integration** (ja + en): new entry — when an agent keeps a tool result as
  evidence, give it a copy route at the same approval tier as writing: a shell copy needed
  a person while the write tool was automatic, so lagent copied 0 of 10 times and 6 of its
  8 re-typed files had wrong values. Save every result under its hash, let the write tool
  copy (`from`), and score by hash — 20/20 copies in gem-agent afterwards.

## 2026-11-04 (moving 27 repositories to an in-house TOML decoder)

- **config-and-io** (ja + en): new entry — after making config decoding strict, find
  the callers that load it best-effort (`if err == nil`); image-forge's subcommands would
  otherwise have worked on the default models directory once one unknown key discarded the
  config.
- **release-engineering** (ja + en): new entry — a script releasing many repositories in a
  row checks each one's targets (`make dist` vs `make package`), makes every step
  idempotent (a tag pushed right after main can be rejected with "missing necessary
  objects"), runs under bash, and keeps tap writes sequential.

## 2026-11-04 (a notice test that stopped testing at noon)

- **testing** (ja + en): new entry — do not mix the test's clock with the
  code's: a case set a dialog's opening time from a fake clock fixed at noon
  while the grace check read the real clock, so past noon it passed whatever
  the code did (found by moving the date in a pre-release review). Take both
  compared times from one clock, and mutate time-dependent tests on purpose.

## 2026-11-04 (notifying an operator from a TUI)

- **config-and-io** (ja + en): new entry — call an operator who stepped away
  with a BEL: tmux 3.8 passes BEL but swallows OSC 9/777, Terminal.app drops
  OSC 9, iTerm2 turns a background OSC 9 into a banner (measured). End an OSC 9
  with ST and add a separate BEL; time the notice like Claude Code's measured
  permission prompt (a six-second check that a keystroke makes pass).

## 2026-11-04 (a path-validation library's writability probe)

- **security** (ja + en): new entry — a check that refuses places must not
  write to test them: a probe created and removed by name after a name check
  landed in protected directories when a component was swapped for a link
  (within 40 calls in every run, some leaving no file). Ask `access(2)` for
  W_OK|X_OK; it asks permission, not the operation (a sandbox denying only
  file creation passes it). A swap test watches mtime as well as entries and
  fails when the guarded path was never reached.

## 2026-11-04 (page breaks in a Core Text typesetting MCP server)

- **graphics-and-fonts** (ja + en): two new entries — Core Text breaks a
  number in a table cell inside its characters when the unit it cannot
  separate is wider than the column, and full-width digits break whatever the
  width (column minimums from the bound unit, WORD JOINER in the PDF only,
  identifiers are not numbers but units are); keep-with-next must measure
  with the computation that places, and a reuse key must include the style.
- **testing** (ja + en): the "real defects right after a fix" entry gains a
  second case — an exclusion rule added as a fix, tested only on what to
  exclude, excluded numbers with units.

## 2026-11-04 (a Core Text typesetting MCP server)

- **build-and-packaging** (ja + en): new entry — a cgo binary's minimum macOS
  is set by `MACOSX_DEPLOYMENT_TARGET`; `-mmacosx-version-min` in CGO_CFLAGS /
  CGO_LDFLAGS left Go's runtime cgo objects at the build machine's OS. Check
  `minos` with `vtool -show-build`.
- **graphics-and-fonts** (ja + en): new entry — Core Text's line breaking slows
  with the length of the string given (a 2 MiB paragraph took 487 s); set a
  paragraph a window at a time, dropping each window's last line (0.9 s).
- **development-process** (ja + en): new entry — parallel subagents must stop
  only the PIDs they started; one agent's `pkill -f` killed another's process
  under test.

## 2026-11-03 (an in-house TOML decoder)

- **testing** (ja + en): two new entries — test the comparator a conformance
  harness uses (comparing offset date-times as instants let a parser that
  rewrote every offset as Z pass all 681 toml-test documents; give it pairs
  that must differ and must match, and pin rules the suite has no document
  for); vendor an external conformance suite as data, fetched by commit,
  each file checked against GitHub's blob hashes, a SHA256 manifest checked
  on every run.
- **shell-scripting** (ja + en): new entry — zsh's `path` is tied to `PATH`,
  so `read … path` in a loop made every command "not found" and every item a
  mismatch.

## 2026-11-03 (timing calls from an agent transcript)

- **llm-integration** (ja + en): new entry — the gap between a tool call
  and its result in an agent transcript holds the risk review and the
  person's wait at the approval prompt (median gap 4.9 s, median run 0.1 s
  on real gem-agent data). Split at the decision records and guard the
  record order with an anomaly count; count an omitted argument the way the
  receiver's parser reads it (an empty shell lane is the read lane); list
  record kinds from every writing function, not one.

## 2026-11-02 (a reach denial can cover the project)

- **security** (ja + en): new entry — a read lane that denied `~/Library`,
  `/Volumes` and `/Network` for reach could not even `getcwd` in a project
  in cloud storage (macOS keeps it in `~/Library/CloudStorage`) or on a
  share. Re-allow the session's own roots strictly inside a denied tree,
  never one that contains it, before the credential block; online-only
  files materialise without extra allowances.

## 2026-11-01 (a working directory has one spelling)

- **config-and-io** (ja + en): new entry — Go's `os.Getwd` returns
  `$PWD`, so a directory with Japanese voiced kana reached by a typed
  (NFC) `cd` was a different string from its on-disk (NFD) record:
  resume refused, a state marker reported a collision, keyed settings
  vanished. Read the path from the kernel; compare paths — equality and
  containment — through one function on NFC-normalised strings, case not
  folded. File identity (`os.SameFile`) was tried first and rejected:
  stat stalls, symlinks inherit trust, no containment.

## 2026-11-01 (one round is bounded by the window)

- **llm-integration** (ja + en): new entry — on a ~170k-token window a
  round of four parallel whole-file reads (506 KB) overflowed, and
  compaction could not help because the tail it keeps by count was that
  round. Absolute caps carried over from a 1M window and a count-based
  tail are the cause. Give one round a budget derived from the window
  (half of what compaction can free, re-judged per call, converted below
  the 10th-percentile bytes/token — CSV measured 1.87), let each tool cut
  with its own route, bound the retained tail by the same size, and
  measure that the model reads on through the routes.

## 2026-11-01 (a silent stream is not a dead connection)

- **llm-integration** (ja + en): the entry "a function call arrives as one
  whole part" is rebuilt on a corrected premise. The content has no
  liveness signal, but the HTTP/2 connection does: the health check pings
  an idle connection and fails a dead one. Measured: live silences up to
  205s answered every ping, frozen connections failed 44–46s after the
  freeze. Long contexts add a second source of silence, the server's wait
  before the first byte, that no threshold fits. Ask the connection, own
  the setting, keep silence neutral.

## 2026-11-01 (failure clues that survive being passed along)

- **macos-gui** (ja + en): new entry — the cause was on screen
  (`unsupportedMethod(9)`) yet reached the developer as "an extraction
  error". Add one copy action that yields a report of shape only (versions,
  error case, structure as counts and IDs), with names kept out by
  construction, CRCs and timestamps excluded, ASCII throughout —
  `operatingSystemVersionString` is localized.

## 2026-10-31 (Windows Explorer's Deflate64 and what one encoder's fixtures cannot cover)

- **config-and-io** (ja + en): new entry — Windows Explorer's built-in ZIP
  switches to Deflate64 (method 9) past about 2 GB, and no macOS component
  decodes it while the bundled `unzip` does. When one extraction tool fails
  and another succeeds, read the entry's compression method first.
- **testing** (ja + en): "Verify the fixture before blaming the code" gains a
  second instance — 7-Zip's Deflate64 encoder never emitted the long-length
  code the fixture was built to force; count the paths a decoder actually
  ran and assert on the count. The mutation entry gains an exception: when
  the removed guard prevented a crash, the crashed test process is a catch,
  and the tally has to see exit status and the executed-count line.

## 2026-10-30 (reporting from agent transcripts: closed sets and injected messages)

- **security** (ja + en): new entry — a pattern that limits characters is not a
  closed set: a model-name and version pattern let a cloud resource path, an
  e-mail address and a company suffix into a numbers-only report. Accept a
  free-form value by its shape, flag values the user chose, and plant the
  test marker inside values a looser pattern would pass.
- **llm-integration** (ja + en): new entry — counting operator turns from an
  agent transcript must exclude the user-role messages the runtime writes
  (session facts, late-return notes); take the prefixes from each writer's
  source, not by analogy, and check against typed messages on real data.
- **testing** (ja + en): the marker entry gains a second instance — a shell
  timeout matched anywhere in the output counted a grep of the runtime's own
  source; look for a line-shaped marker only on the line the writer uses.

## 2026-10-26 (read-only SQL in DuckDB needs a read-only database)

- **security** (ja + en): new entry — a keyword prefix, DuckDB's statement
  type and a READ ONLY transaction were each measured past by LLM-written
  SQL (multi-statement prepare, a top-level data-modifying CTE, file-writing
  table functions, json_execute_serialized_sql on an internal connection,
  dbgen). Run untrusted SQL on a throwaway instance with the file attached
  READ_ONLY, stage materialisations, lock the configuration, and keep the
  statement-type check as the first layer only.

## 2026-10-26 (bats on macOS's bash 3.2)

- **testing** (ja + en): the bats-assertion entry gains that a mid-test `[[ … ]]` never fails a
  test under macOS's `/bin/bash` 3.2 (the bash bats picks there), so only `[ … ]` or
  `[[ … ]] || return 1` count; it no longer recommends `[[ ! … ]]` unconditionally; and macOS
  `mktemp -d` ignores `TMPDIR`, so check the path the code actually created (cclaude v0.7.0).
  Then: macOS `mktemp` fills in only trailing X's (an `XXXXXX.toml` template is one literal
  name), so put test files in `$BATS_TEST_TMPDIR`; wrap output checks in helpers that
  `return 1`, even on a test's last line.

## 2026-10-26 (testing a hash lock; bats assertions that cannot fail)

- **containers-and-infra** (ja + en): the rebuilt-image entry gains how to hash-lock tools that
  come as release files (one stage per download, amd64 and arm64 hashes, a wrong-hash test that
  requires sha256sum's own message), why the "pinned hash matches" test needs `--no-cache`, and
  that a version key taking a release line cannot survive a hash lock (cclaude v0.6.0).
- **testing** (ja + en): new entry — `! cmd` and checks inside a function called with `||` run
  without errexit, so a bats guard written that way never fails; assert with `run` and
  `$status`, and prove a guard can fail against a mutated copy.

## 2026-10-26 (govulncheck judges the toolchain it runs under)

- **release-engineering** (ja + en): new entry — a wails build pinned to an
  older Go minor (its CLI's x/tools cannot read Go 1.27 export data) and a
  cross-build container pinned to an old patch both shipped a standard
  library that host-run govulncheck never judged. Pin the newest patch of
  the older minor, run govulncheck under that toolchain or in binary mode,
  and read `go version` of every platform's artifact before upload.

## 2026-10-25 (a default written into an installed config never moves)

- **containers-and-infra** (ja + en): new entry — bumping a toolchain default
  did not reach existing installs, because the install step had copied a
  template with the old version as a live value into a config file it never
  overwrites. Comment version keys out in the template, warn when the
  effective value is older than the default (naming its source, comparing
  numerically), and test with a config made from the old template.

## 2026-10-25 (correction: take updates through a hash lock, not by floating)

- **containers-and-infra** (ja + en): the rebuilt-image entry advised
  `--pull=newer` on a tag-based base and floor-only pip constraints, so that
  every rebuild took the newest of everything — unverified downloads on every
  user's machine, a supply-chain exposure. Corrected: pin the base by its
  multi-arch index digest, install pip packages only from a SHA256 lock with
  `--require-hashes --no-deps`, let a rebuild take only Debian's signed updates,
  and keep floors for newest-line-only libraries in the constraints file the
  lock is generated from.

## 2026-10-25 (a rebuilt image takes no security updates)

- **containers-and-infra** (ja + en): new entry — a tool that builds its
  embedded Dockerfile locally kept a vulnerable package after a forced
  rebuild, for two stacked reasons: the layer cache reused the apt layer,
  and `apt-get install` never upgrades packages already in the
  digest-pinned base. Rebuild with `--no-cache`, run `apt-get upgrade -y`
  before the install, and confirm `apt list --upgradable` is empty. Extended
  the same day: a tag-based base needs `--pull=newer` (written with `=`;
  podman suppresses the pull error offline), a version tag survives
  `podman image prune`, and `~=` pins on libraries that fix only their newest
  line (Arrow, Pillow) block fixes — use a floor plus a build-time round trip.

## 2026-10-25 (controls belong to the layer that owns them)

- **mcp-server-design** (ja + en): new entry — an operations MCP server handed a
  token with change permissions and then built tool-side layers to hold changes
  back (two instances and tokens, mode-sealed tools, an in-house approval
  procedure); each was argued away and the project was abandoned. What can be
  done is the credential's to decide, what may be called is the runtime's
  (the MCP spec puts confirmation and denial on the client), and the tool only
  does the job correctly and describes itself honestly.

## 2026-10-23 (thought signatures replay across thinking levels)

- **llm-integration** (ja + en): the thought-signature entry adds that a
  conversation produced at one thinking level replays with its signatures at
  another — measured in both directions — so switching the level mid-session
  needs no rebuilt conversation; supported levels still vary by model.

## 2026-10-15 (a published price changed after launch; a tier by prompt length)

- **llm-integration** (ja + en): the price-table sync entry now says to re-check
  every existing row at each sync — a model's cache read listed at the
  standard 0.1× changed to 0.05× two weeks after launch. New entry — a model
  priced by prompt length: the tier is chosen per request (prompt = input +
  cache reads + cache writes, strict `>`), and one transcript record was
  measured to be one request (120,586 records, top-level usage equal to the
  last iteration in every one).
- **macos-gui** (ja + en): the stderr-warning entry adds that a badge derived
  from $0 rows cannot see a wrong nonzero rate; reprice once whenever the
  bundled CLI's version changes.

## 2026-10-14 (a new model priced by the id as recorded)

- **llm-integration** (ja + en): new entry — a new model's price passed its tests
  but its real calls were recorded publisher-qualified (`google/<model>`, the
  form the caller's config used) and priced $0; resolve only the forms the
  calling API accepts, keep rows on the recorded id, and close a new-model sync
  on zero unpriced records in real data. Also: read how a promotional price is
  provided (a credit back makes the table net and the invoice gross).

## 2026-10-06 (a runtime fact that conflicts with the conversation)

- **llm-integration** (ja + en): new entry — a resumed session took the
  conversation's date for new work in 5 of 5 runs, even with the system
  prompt's line made true (0/5), and today's date in 5 of 5 once the same fact
  was stated at the resume point. Position matters where a conflict has to be
  resolved.

## 2026-10-05 (corrections; review findings and held evidence)

- **llm-integration** (ja + en): the "unreachable vs wording" entry's figures are
  corrected to the operator's re-count (65 of 75 MCP results, not 75 of 85 — spill
  re-reads were counted twice) with the split's result (visible marks used as-is
  85%, hidden 89%), and a bullet on fixing what a breakdown tool counts. New entry
  from the operator's measurement: an agent takes in a review's false finding
  without checking when it holds no evidence of its own (5/5, against 0/5 with
  evidence), and long contexts drop verification rather than accuracy.

## 2026-10-05 (partial results: unreachable vs wording; probes the agent examines)

- **llm-integration** (ja + en): two new entries from gem-agent ADR-0096. A report
  that the information "was there, where it was easy to miss" splits into what the
  runtime's route could not reach (a defect, fixed) and how it was said (a
  behavioural hypothesis, measured with today's build as control — which sat at
  the ceiling, so the wording change was not taken). And a probe of agent
  behaviour must assume the agent examines the probe: stub names, reach of the
  answers, a contamination rule fixed in advance and reported per build.
  The probe entry also records the cost ($38.94 for ~240 sessions): isolating
  each run's state hid the spend from the usage tooling until the bill showed it.

## 2026-10-05 (M5Stack BASIC backlight range)

- **embedded** (ja + en): the BASIC backlight entry gains the usable range on the
  2.2 curve (25–75 %, judged on the device in m5-system-panel's brightness
  levels; 10 % too dark, 100 % too bright) and when `setBrightness()` is still
  right (the fallback, where the channel stayed 9-bit).

## 2026-10-02 (MCP load cost and argument discipline)

- **llm-integration** (ja + en): the `mcp_call` proxy bullet now carries the
  measurement. A load re-processes the whole conversation; a proxy keeps the
  cache but lowers valid first calls on a 44-tool server from 87% to 67%,
  because arguments leak between sibling tools. New entry: a plain,
  deterministic fixture cannot measure argument discipline; measure on a real
  server's sibling tools, with variance.

## 2026-09-30 (timeout for macOS: signals, clocks, C safety layers, compatibility tests)

- **config-and-io** (ja + en): a Go process cannot pass inherited-ignored signals to
  its children; macOS signal pitfalls when supervising a child (ignoring drops
  signals to a just-forked child, ignoring a synchronous signal spins, sent and real
  SEGV share siginfo, a stopped process dies from TERM); whether a time limit counts
  sleep is decided by the clock (kqueue default and Go stop; GNU on Linux does not
  count it; pmset times miss the kernel's transitions).
- **release-engineering** (ja + en): a Hardened Runtime CLI does not pass `DYLD_*`
  to its children, like `/usr/bin/env`.
- **build-and-packaging** (ja + en): C safety layers that do not fail by default
  (`--analyze -Werror`, UBSan), Apple's FORTIFY cap, `-fbounds-safety` idioms, and
  positive controls that read the running Makefile.
- **testing** (ja + en): test compatibility against the reference itself, not its
  manual; list expected differences; stop a one-off measurement once answered.

## 2026-09-29 (price changes are appended as dated periods)

- **llm-integration** (ja + en): the price-table sync entry gains the second
  half of "don't write future schedules" — once a change happens, append it as
  a period with its start instant instead of overwriting, or the next reprice
  rewrites history; look prices up by each record's own time; write starts as
  literal instants at the billing day boundary, in whole seconds.

## 2026-09-29 (cache-read multiplier by division)

- **llm-integration** (ja + en): the price-table sync entry gains one rule —
  derive a cache-read multiplier as cache-read price ÷ base input price, never
  by matching a dollar figure; two models can share a $0.20/MTok cache read at
  0.1× and 0.05×. Pin the row in dollars so a swap surfaces as a wrong amount.

## 2026-09-29 (terminal injection, renderer decoding)

- **security** (ja + en): making outside text inert at the ingress is not enough
  when a renderer downstream decodes character references (`&#27;` into ESC);
  hold a transform's output to what it writes itself (SGR, closed with a reset),
  remove characters not sequence bodies, test rendered paths with references,
  pin importers by import path, and follow `ls -q`/`-w` for plain output.

## 2026-09-29 (after the fork replied)

- **development-process** (ja + en): the fork entry gains what came after — keep
  measured and read-from-code reasons apart in the request; when the fork
  replies it is done, check each item in the source (tarball, Makefile IDs,
  README top, LICENSE sha, workflow runs) and say the check was on the source;
  leave problems that stay inside the fork alone.

## 2026-09-28 (terminal cell aspect, font drawing, demand evidence)

- **graphics-and-fonts** (new theme, ja + en): Go's `font.Drawer` draws missing
  characters as tofu and drops `LoadGlyph` failures (decide glyph presence per
  character, fall back per face, refuse what no face has, skip variation
  selectors / ZWJ / ZWSP, line height from the faces used); a `.ttc` can have
  readable and unreadable faces (`ParseCollection` succeeds lazily; failures
  appear per face); `sfnt.Name` returns the first record whatever its language
  (match ID 4 / ID 6 across every language; recommend the PostScript name).
  Measured with `golang.org/x/image` v0.46.0 on macOS system fonts.
- **config-and-io** (ja + en): the terminal cell aspect differs by terminal
  (iTerm2 2.25, kitty 1.86 on the same Mac); read it from `TIOCGWINSZ`, keep a
  fallback, never query (iTerm2 does not answer CSI 16t).
- **development-process** (ja + en): no trace of use is not evidence of no
  demand when the feature is unusable; count records by provenance and ask the
  operator.

## 2026-09-28 (forks shipping under upstream's name)

- **development-process** (ja + en): a fork shipping binaries with upstream's
  README, app name and bundle ID — separate the licence (MIT notice kept: not a
  violation) from etiquette; ask with technical reasons (shared settings domain,
  single-instance guard by bundle ID, bug reports landing upstream); check the
  licence with the REST `/license` endpoint, since `gh repo view --json
  licenseInfo` came back empty; publish the policy before linking to it.

## 2026-09-28 (scope, archive sweep, manual checks, speech voices)

- **development-process** (ja + en): judge a feature proposal by the scope you
  defined — "other apps have it" is not a reason; point to a built-in OS feature
  when one covers it, and state the scope in the README. When archiving a tool,
  sweep the documents that refer to it; add a dated note to design records
  instead of rewriting them.
- **testing** (ja + en): record a person's check per item and per method, and
  read the settings that decide the result before asking.
- **macos-gui** (ja + en): `AVSpeechSynthesisVoice(language:)` with a bare code
  lets macOS pick the region (`en` → en-AU, `fr` → fr-CA, measured on macOS 27.0);
  a selectable SwiftUI `Text` can be read aloud via the right-click Speech menu.

## 2026-09-28 (language detection prior)

- **macos-gui** (ja + en): `NLLanguageRecognizer.languageHints` measured —
  hints for only the preferred languages act as a restriction; every language
  at 1 with the preferred ones weighted acts as a prior; the weight's ceiling
  is set by languages sharing a script (Japanese and Chinese swallow each other
  from 5, Bulgarian became Russian from 10, Danish Norwegian at 50); measure through the
  whole pipeline, not the prior alone.

## 2026-09-27 (vetting an outside PR)

- **development-process** (ja + en): vet an outside pull request without
  merging it — check that nothing that runs at build time changed, grep the
  added lines, export it with `git archive`, build and compile the tests
  without running anything. Found an outside PR whose tests had never been run.
  The contribution-guide entry now also asks for the whole suite run and a note
  on how the change was checked.
- **macos-gui** (ja + en): an identifier `NLLanguageRecognizer.languageConstraints`
  does not know (`zh`, `en-GB`) matches nothing and makes that language
  undetectable (measured on macOS 27.0).

## 2026-09-27 (outside contributions)

- **development-process** (ja + en): when outside pull requests keep breaking
  the same rules, check that the rules are written anywhere — put
  `CONTRIBUTING.md` and a pull request template in the organization's `.github`
  repository (GitHub's default community health files), state up front how
  contributions are taken in, and link it from repositories with their own
  guide, which do not show the default (verified with the community profile API).
- **shell-scripting** (ja + en): a glob given to `git -C <dir>` expands in the
  current directory, not in `<dir>`.

## 2026-09-27 (instant-translate text size and panel layout)

- **macos-gui** (ja + en): deriving an AppKit window's minimum size from SwiftUI
  content — `NSHostingView`'s `.minSize` measures under a 0 × 0 proposal that text
  cannot answer (16–29 pt short, or 646 pt); as contentView it resizes the window
  mid-layout and AppKit throws; a `Spacer` wrapped in a measuring modifier made the
  minimum run away. Measure the laid-out result instead (all measured on macOS 27.0).
- **macos-gui** (ja + en): `.keyboardShortcut` matches modifiers exactly — the
  main-row "+" arrives as ⌘⇧+ and the keypad "+" as ⌘+, so bind each form; synthetic
  key codes are layout positions; testing a shortcut with synthetic keys makes each
  failure an audible beep (measured on a JIS-arranged keyboard).
- **config-and-io** (ja + en): for a key with a registered `UserDefaults` default,
  store a value meaning "none" rather than removing the key.

## 2026-09-27 (sweep follow-ups)

- **shell-scripting** (ja + en): `ls <glob> | tail -1` picks the wrong artifact
  because `git describe` versions do not sort by age; `git add` given a path
  already removed with `git rm` stages nothing at all (measured).
- **development-process** (ja + en): Launch Services registrations from
  temporary-directory verification pile up across sessions — search by the
  temp prefix too, and remove them at the end of each verification.

## 2026-09-27 (AppleDouble in GUI zips)

- **release-engineering** (ja + en): `ditto -c -k` stores extended attributes
  as `._` entries and a plain `unzip` then breaks the `.app`'s seal (18 of 19
  GUI releases) — zip with `--norsrc --noextattr`, which keeps signature,
  staple and Gatekeeper verdict (all 19 apps measured); the gate is now
  `verify-app-zip.sh`.
- **development-process** (ja + en): verification in temporary directories
  also leaves Launch Services registrations; deleted paths can be unregistered.

## 2026-09-27 (app icon gate)

- **release-engineering** (ja + en): the app-icon entry now points at the org's
  shared `verify-app-icon.sh` (whole-entry match — AppleDouble `._AppIcon.icns`
  would fool a substring match) and at check-org check 18, which is what reaches
  repositories created later.

## 2026-09-27 (m5-system-panel v0.1.1)

- **release-engineering** (ja + en): after a push to the tap a user's
  `brew upgrade` can still see the old version (the local tap copy was stale;
  tell users `brew update` first); a GUI's first release shipped without an app
  icon — gate on `AppIcon.icns` and `CFBundleIconFile` inside the published zip.
- **development-process** (ja + en): Launch Services registered an `.app` that
  was only assembled, signed and notarized, and a removed entry came back —
  count registrations again after every build or release.

## 2026-09-27 (m5-system-panel release)

- **embedded** (ja + en): corrected the firmware version check — match the whole
  line of the longer string ending with the version (`"<name> <version>"`); a
  substring match lets `-dirty` builds pass, and a whole line of the version
  alone finds nothing. New: esptool 5 needs Python 3.10+, so pip with macOS's
  bundled Python 3.9 installs 4.x (install with Homebrew, check `esptool version`).

## 2026-09-27

- **embedded** (ja + en): arduino-esp32 3.3.8's mbedTLS has no ChaCha20-Poly1305
  (check sdkconfig and symbols); the loop task's 8 KB stack and "Double
  exception" (SET_LOOP_TASK_STACK_SIZE, measure the low-water mark); templates in
  `.ino` files; M5Unified's boot pop on the BASIC (`internal_spk = false`);
  `arduino-cli monitor` exits at stdin EOF; the version check must not be a
  whole-line match (the linker merges string suffixes).
- **macos-gui** (ja + en): SwiftUI SecureField with a Japanese input source
  (restrict the field editor to Roman sources); NWPathMonitor updates are far more
  frequent than path changes (gate side effects on the watched value); a
  Developer ID app's keys live in the file-based keychain and never sync (TN3137).
- **development-process** (ja + en): System Settings' "Remove From List" removes
  both the Known Networks entry and the System keychain password (now measured).
  (All from the m5-system-panel end-to-end test.)

## 2026-09-26 (evening)

- **embedded** (ja + en): Wi-Fi + mDNS + TCP alone fill 88 % of the ESP32's default
  app partition while BASIC v2.7 has 16 MB flash (set `FlashSize`/`PartitionScheme`);
  the ESP32 RNG is true only while the radio is on (documented); measured free-heap
  figures added to the PSRAM caveat (from m5-system-panel Phase 0).
- **macos-gui** (ja + en): a connection created during the local network prompt can
  stay in `.preparing` after Allow; denial shows as `.waiting(-65570)` with reason
  `notAvailable` on macOS 27.0, and System Settings lists the executable name;
  Bonjour browse results do not report a powered-off device.
- **development-process** (ja + en): cleaning up after a test that joins Wi-Fi —
  Known Networks and the System keychain are separate, and Launch Services entries
  are found by bundle id.

## 2026-09-26

- **development-process** (ja + en): moving a tool between umbrellas — a
  submodule's `git rm` also deletes gitignored data (move it first), a moved
  pointer reads as "local modifications", and org scripts may name the old
  path (from the lagent promotion to cli-series).

## 2026-09-25 (night)

- **development-process** (ja + en): read the API's or standard's documentation
  before designing, and observe what it leaves open; stop on-device iteration at
  the second fix; changing a borrowed machine's state needs the change and a
  working removal stated first (from the m5-notify-deck withdrawal, ADR-023).
- AGENTS.md: each claim in an entry says how it is known.

## 2026-09-25 (evening)

- **embedded** (ja + en): corrected — refusing pairing through
  `onSecurityRequest()` does not work with the Arduino-ESP32 BLE library's
  defaults; new entry: the library sends a Security Request to every connecting
  central (`setForceAuthentication(false)` to stop it), with what was and was not
  measured.
- **embedded** (ja + en): what the Bluetooth specs and Apple's guidelines require
  of a BLE HID peripheral in each state, to tabulate before building one.

## 2026-09-25

- **embedded** (ja + en): the M5Stack BASIC's backlight does not dim at M5GFX's
  44.1 kHz PWM (1 % stays bright); retune the channel to 1 kHz, 14 bits and use
  a 2.2 power curve.
- **embedded** (ja + en): macOS 27.0 took a BLE keyboard's new PnP ID on
  reconnection and keys the keyboard type by product, vendor and country code;
  write the PnP ID bytes directly (`BLEHIDDevice::pnp()` packs big-endian), and
  which vendor namespace fits a Bluetooth-only device.

## 2026-09-24 (late night)

- **embedded** (ja + en): writes without response from macOS 27 to an ESP32
  (Bluedroid) are lost at lengths that leave a 1-byte last L2CAP fragment (84,
  174, 245, 496 measured) — cap at 244, avoid those, learn others from stalls.
- **embedded** (ja + en): a status-notifying BLE device must hold back on a full
  transmit queue (or macOS drops the link after a 30 s ATT timeout) and keep
  notifying for a while after receiving (or it sleeps between writes); the host
  composes the next update only when the last is consumed.
- **embedded** (ja + en): the CCCD entry now records that macOS sets up the
  keyboard with the HID CCCDs requiring encryption.
- **macos-gui** (ja + en): a CGBitmapContext's memory starts with the top row.

## 2026-09-24 (night)

- **embedded** (ja + en): the Arduino-ESP32 BLE library's `notify()` sends to
  every connected peer without checking encryption — send private reports to the
  bonded, encrypted connection by id.
- **embedded** (ja + en): the library stores every CCCD write in NVS from any
  peer; make CCCD writes require encryption, and erase stored subscriptions with
  the bond.
- **embedded** (ja + en): Bluedroid deletes the bond of a peer whose pairing or
  encryption fails (from `libbt.a`'s disassembly) — never open pairing because a
  bond is missing.
- **embedded** (ja + en): the library stores a written value before `onWrite` and
  always accepts writes — report outcomes elsewhere and restore the value.
- **embedded** (ja + en): the GATT-layout entry now covers handles, a separate
  layout version, and storing that version even when no bond existed.
- **security** (ja + en): open a trust window for a recorded act, not for missing
  state.

## 2026-09-24 (evening)

- **embedded** (ja + en): a BLE HID keyboard on macOS must make its HID reads
  require encryption, or macOS's HID host gives up while the passkey is typed and
  never retries.
- **embedded** (ja + en): macOS sets an HID device's link to 15 ms / latency 22 /
  data length 90 and reverts requests; writes to the peripheral reach ~4 KB/s only
  while it notifies every connection interval. Keep the host's write queue short.
- **embedded** (ja + en): a CoreBluetooth app can use a custom GATT service of a
  device the system holds as a keyboard (`retrieveConnectedPeripherals` by the
  custom UUID; 0x1812 is hidden).
- **embedded** (ja + en): a bonded Mac keeps the GATT layout; Bluedroid refused to
  send Service Changed (0x82) — fix the layout per release.
- **embedded** (ja + en): with Arduino-ESP32 and BLE only, release the Classic
  controller memory before `BLEDevice::init()` (+21 KB of heap).
- **embedded** (ja + en): arduino-cli build properties — quote each `-D` flag
  separately.
- **shell-scripting** (ja + en): zsh's builtin `log` shadows `/usr/bin/log`; an app
  started with `open` runs from `/`, so pass absolute paths.

## 2026-09-24

- **embedded** (ja + en): with the esp32:esp32 Arduino core, `arduino-cli
  compile --output-dir` also copies the binaries, map, sdkconfig and
  `build.options.json` — with the build machine's absolute paths — into
  `<sketch>/build/<fqbn>/` inside the source tree, through the core's `savehex`
  hooks. Build with `--build-path` under `dist/` instead, and fail the build if
  that folder appears.

- **embedded** (ja + en): arduino-cli treats a quote as special only at the start
  of an argument. Pass a string macro through `--build-property` with the whole
  flag single-quoted (`'-DFW_VERSION="v1"'`) and confirm it in the binary.

- **embedded** (ja + en): the M5Stack BASIC v2.7's CH9102F lost sync at 921600
  and 460800 baud on macOS; 230400 worked for a 4 MB read and a write. State the
  upload speed instead of taking the board's 1500000 default, and copy the flash
  range in use before overwriting a device.

## 2026-09-23

- **shell-scripting** (ja + en): tell "the input could not be fetched" apart
  from an empty answer. `$(cmd 2>/dev/null || true)` folds a failed lookup into
  a legitimate empty result, a silenced fetch leaves a stale ref, and
  `gh repo list --limit` truncates without a word; a health check passed on all
  three. Judge the input once where it is fetched, report it as NOT checked,
  and verify by injecting the fault into the real target.

- **shell-scripting** (ja + en): `git rev-parse` without `--verify` prints a
  missing ref's name to stdout and exits 128, so a `|| echo fallback` branch
  never runs and an assignment ends the script under `set -e`. Read refs with
  `--verify --quiet`.

- **shell-scripting** (ja + en): GNU xargs runs the command once with no
  argument on empty input; macOS xargs does not and drops empty `-0` items.
  With `git -C ""` that runs in the caller's directory. Guard in the called
  code and test it directly, not through the local xargs.

- **development-process** (ja + en): an umbrella's `git fetch` also fetches
  submodules whose pointer moved (`on-demand`), so fetching an umbrella and its
  submodules in parallel writes one repository from two processes. Pass
  `--no-recurse-submodules`; the test needs `protocol.file.allow=always` or it
  cannot fail.

- **development-process** (ja + en): "slow because sequential" — measure by
  section first. Two thirds of a 2:39 run were per-item network round trips;
  one listing call replaced most of them, the rest were parallelized, and the
  run took 0:53.

- **build-and-packaging** (ja + en): correction — check a Linux tarball's
  xattrs in its pax headers (Python's `tarfile`), not by grepping the
  decompressed stream. The grep also matches file text, and a bundled
  CHANGELOG that named the keywords got a clean archive refused.

- **testing** (ja + en): a check that judges by a marker must look for it only
  inside what the marker describes. A whole-file grep for the closed release
  gate's `exit $$rc` passed an open gate because another target of the same
  Makefile carried that string. Take a control sample with the marker outside
  the target too.

- **shell-scripting** (ja + en): `! grep -q` reads grep's error status 2 as
  "no match". A pattern starting with `-` is parsed as an option. Pass
  patterns with `-e` and require status 1 explicitly.

- **build-and-packaging** (ja + en): correction — `COPYFILE_DISABLE=1` does not
  keep macOS extended attributes out of a Linux tarball; bsdtar still writes
  them as pax headers, which the entry listing does not show. Use
  `tar --no-xattrs` and gate on the archive's actual contents.

## 2026-09-22

- **build-and-packaging** (ja + en): prevent AppleDouble entries in Linux
  release tarballs built on macOS and verify the exact archive contents.

- **security** (ja + en): live Slack HTML/JSON round trips exposed text/plain
  metadata and force-download responses; verify attachment identity and full
  size instead of trusting MIME or a sniffed prefix alone.

- **config-and-io** (ja + en): preserve exclusive bounds when converting to
  coarser timestamp precision; floor start and ceil end only when needed.
- **security** (ja + en): error-shaped JSON can be an actual attachment; compare
  metadata and size, and pair refusal tests with legitimate file cases.

- **testing** (ja + en): disable Go's successful test cache when rechecking
  changed execution restrictions; cached skips are not a measurement of the new environment.

- **security** (ja + en): the identity entry, extended from building
  `nlink-jp/pathguard` — anchor a place that does not exist yet by identity too
  (its parent's spellings are unbounded), fold names by Unicode as APFS does,
  stat every ancestor (`/.vol/<dev>` does not stat, `/.vol/<dev>/<ino>` does),
  cap every form a link hop produces, and never let an empty refusal mean
  "allowed". The earlier advice to rely on the name comparison for a missing
  place was wrong and is replaced.
- **security** (ja + en): compare places by identity, not by name — APFS is
  case-insensitive, and four reviews of chrome-pilot-mcp's confinement found the
  same class each time (case variants, a planted temporary name, a swapped work
  directory, a dangling link climbing with `..`).
- **config-and-io** (ja + en): record a guessed value marked apart from a fact,
  and compare only facts (image-forge's architecture check).
- **testing** (ja + en): kitty's graphics protocol takes PNG only and `q=2` hides
  the refusal; when a dependency's cancel waits for the other side, keep the slot
  until it answers, and measure whether it does (spice-vdagent does not).

## 2026-09-21

- **llm-integration** (ja + en): scoped the three-stage claim. Stages one and two
  are properties of an artifact and belong to development — a formula pointing at
  an older release means the thing is not installable at the version it claims.
  Stage three is a property of a machine: on a development machine a resident
  agent holding the binary it started with is the normal state, often the wanted
  one, and unavoidable where the host cannot reload a server. So it is a
  debugging lead for "why is this answering something I already fixed", not a
  release completion criterion and not a gate — the attempt to put it in the
  release checklist was withdrawn for that reason. The measurement itself and the
  field-over-word marker stand as written.

- **llm-integration** (ja + en): two ways a model licence shipped wrong, and the
  guard that catches both. One catalog read the terms off the conversion repo it
  downloads from; another read them off the base model the weights were trained
  from and therefore told users commercial use was permitted, while the weights
  were their publisher's non-commercial licence. Adds that a publisher's family
  is not uniform (large-v3-turbo is MIT while its siblings are Apache-2.0; one
  repo can hold a non-commercial checkpoint beside re-hosted Apache-2.0 parts),
  that both catalogs' default model happened to be the correct entry so
  spot-checks passed, that the provenance belongs in a field pinned by a test
  against the entry count, that a correction has to be shown to reach an
  already-installed model, and that two genuine statements mean reporting the
  stricter and naming both.

- **release-engineering** (ja + en): the marker gate does not cover the recipe that
  follows it. In repos whose `verify-release` predates the template's, the last
  block chained unzip, the packaged binary's `--version` and `spctl` and ended the
  single statement in `|| true`, so a zip that did not unpack passed — found in
  two repos while releasing them. The entry now says to judge each step on its
  own, to require the packaged binary's `--version` to contain the tag (a zip from
  another tag clears both notarization gates and is caught only there), and to
  prove it by control, since check-org compares the vendored scripts and not the
  Makefile recipe.

- **development-process** (ja + en): a pair-parity check does not resolve references. Comparing
  eleven moved-and-translated records to their counterparts reported eleven matches, while the
  links *into* those pairs stayed broken — and a sweep across the organization found 55 dead
  links in 6 repositories, four of them in changelogs, where the link is the only route from a
  release note to the record. Says to resolve each link from the linking document's own
  directory, to report "N of M resolved", to assert that each exemption (code spans, external
  schemes, anchors, vendored copies) is silent, to fix a label that spells a path along with its
  target, and to wire the check into the organization gate the same day.
- **security** (ja + en): a credential may follow a redirect only within the domain the request
  started in. Go re-sends Authorization to the same host or a subdomain but not to a sibling, and
  the target answers an unauthenticated request with an HTML sign-in page at status 200 — so the
  re-attachment is necessary and the linter finding against it reads as a false positive; the
  defect is that it was re-attached to whatever host the redirect named, for ten hops. Covers
  judging against the originally requested URL, approximating a registrable domain so that it
  errs narrow, failing by name rather than withholding silently, justifying the finding in place
  with the tests that cover both halves, and testing a cross-host redirect without DNS.

- **macos-gui** (ja + en): a menu bar panel's own state is the only state you can read at click
  time. `NSPopover.isShown` lags a close by half a second, `popoverDidClose` arrives after a
  show that followed it, and the window's `isVisible` is false while a queued show waits — so
  a re-click read as "the panel is open" closed it again and users saw nothing happen (0 of 10
  on three shipped apps). One click also yields two events, either of which can be missing, so
  they must not be paired by order. Includes the synthetic-click harness that reproduced it,
  and which host to choose: a panel with a pop-up menu inside it has to be a non-activating
  NSPanel, while the rapid re-click residual is the same on either host (measured).
- **macos-gui** (corrected twice, ja + en): the entry added earlier today about
  `CFPreferencesSynchronize` was designed against a failure nobody had measured, and its first
  correction trusted a measurement of a throwaway domain. Measured on macOS 27.0: an unsaved
  write still returns true and the API hides it for up to a minute; the plist is truthful but,
  for the real global ByHost domain, is written 4–8 s after a *successful* change. So at write
  time neither says whether a preference was saved. The entry now says what a read-back can
  and cannot detect, what needs no such knowledge, and to measure a failure on the real target
  before designing for it. The summary of that entry in the item below is superseded.
- Eleven entries from an audit of one week's changes across the organisation and the repairs
  that followed (ja + en). **config-and-io**: a terminal query read from a goroutine leaves a
  reader behind that takes the terminal's next input (`/dev/tty` is a blocking descriptor on
  macOS; read with `select(2)` on the calling goroutine, to the last reply); a time budget is
  stated once, or the error names the wrong setting and a longer budget is silently cut; a
  checked number can still become a zero Duration, which means "unset" and "no timeout"; a path
  in hand is not fed back through a grammar that finds paths in text. **macos-gui**: after
  `CFPreferencesSynchronize` fails the process cannot believe its own reads — the record names
  both states and the process stops; two repairs were withdrawn in review first.
  **containers-and-infra**: podman's `name=` filter is an unanchored regex. **security**: a
  sandbox-writable directory is reached through an `os.Root` opened from the directory someone
  vouched for, and the source check is an allow-list. **testing**: a fake that answers every
  question the same way cannot see a wrong question; a relaunch is a new object; a refusal
  test needs a positive control. **development-process**: a lesson nobody is held to is a
  note; line citations are remapped by diff from the base copy; an independent pass converges
  in rounds, and the author's fix is where the next defect is.

## 2026-09-20

- **mcp-server-design**: four entries from wrapping an unauthenticated public API. An upstream
  that silently ignores (an invalid `sort`, paging, an unknown vendor, an unknown parameter, a
  parent ID that does not exist, a `vendor` that does not filter — six of one kind): validate
  every value you send, do not declare an argument upstream ignores, and pin the traps live.
  Upstream's "no data" arrives as a positive (zero hosts with a zero time, empty lists, an
  unfiltered list): convert it, flag an unverifiable empty answer as `incomplete`, and treat
  the positive side the same way. `not_found` is decided on the 404's body, not the status — a
  missing route answered 401, and a listing has no single resource to be absent. And a
  response budget is not closed by naming fields: behind the per-part caps, shorten and name
  any other long string, and withhold a result over the byte ceiling whole. The skeleton entry
  gains "check which sibling is newest, package by package".
- **security**: Go's `url.Error` quotes the whole URL, so a config validation error can leak a
  credential — report the inner `Err` only. And text for a terminal is made inert once over the
  whole result, not at each print site (five sites had been forgotten); JSON output gets the
  characters `encoding/json` leaves raw written as the `\u` escapes they equal; the test fills
  the wire types by reflection.
- **testing**: checking guards by mutating a copy, and the three kinds of "not caught" (a hole
  in the guard, a test that never takes the reader's path, a redundant mechanism hiding the
  absence); a release gate that skips is a gate that passes; drift checks against primary
  sources are written with tolerances, on one shared pacer; and the write path that turns a
  typed escape into the raw character — three times — closed by a test over every source file.
- **config-and-io**: a key that is present is a value that was given (`""`, NaN and a flag
  sentinel were each read as "not set"), and cache keys are hashes over length-prefixed parts,
  not joins with a separator the parts may contain.
- **llm-integration**: a shared space between agent sessions stays empty without independent
  observers and a trigger to write. A machine-local board worked end to end and was archived
  after sixteen days: 386 sessions registered, 12 ever posted, no record was corroborated or
  disputed. Reading was enforced and writing optional; the quality model assumed observers that
  one operator's sessions never provide; what was posted already lived in git, memory and
  project documents. Count the independent-observer pairs and the marginal information before
  building, ship the keep-or-kill counters with the feature, and treat push delivery as a cost
  paid every turn.
- **macos-gui**: two lessons from rehosting a menu-bar popover in a non-activating `NSPanel`.
  Nothing tells such a panel that the user went elsewhere: mouse-down monitors cover one way
  of leaving, and Cmd-Tab and a Space change need `NSWorkspace`'s notifications on the same
  close path — found by the pre-release review, not by a report; list what the popover did
  implicitly before removing it. And right after `NSStatusItem.length` changes, the item's
  window has the new width at the old origin; the menu bar corrects it 29–41 ms later with a
  `didMoveNotification`. Follow that notification — waiting one run loop turn left the panel
  57 pt off, and a longer wait would be the same guess.
- **macos-gui (correction)**: the entry added earlier today that told a popover with controls
  to activate the app on open was wrong, and is rewritten. Right after launch macOS refuses the
  activation request, so the first click activated the app after all and ended the menu 71 ms
  in — found only with the signed bundle launched through LaunchServices; the nine-of-nine check
  behind the original advice used a build started from a terminal. The remedy is a
  `.nonactivatingPanel` `NSPanel` that never asks for activation (menu open for 1,906 ms under
  the same condition). Also recorded: a hidden title bar still gives SwiftUI content a 32 pt
  safe area (`safeAreaRegions = []`), `NSApp.isActive` reads true while such a panel is key,
  and the lookup that would have prevented this is by the mechanism's name, not the symptom's.
- **testing (correction)**: `strings` cannot confirm that a diagnostic recorder is absent from
  a Swift binary — literals of 15 bytes or fewer are stored inline and appear nowhere; the
  diagnostic build also gave 0. Count symbols with `nm` instead, and see a check for absence
  come up positive once before trusting its negative.
- **macos-gui**: seven lessons from building a menu bar network meter, each measured on
  macOS 27.0. A popover with controls has to activate the app when it opens — otherwise the
  first click's activation ends the menu that click just opened, 78 ms in. A panel refreshed
  every second must hold refreshes while one of its menus is tracking, or the binding's
  setter receives the old value. With the default animation `popover.isShown` stays true for
  534–546 ms after a close is requested, which loses every other open click at two clicks a
  second. A bar in a small scrolling graph is a sample, not a time bucket, and motion has to
  be looked at as a filmstrip. Things that must look aligned are placed from one source and
  the offset measured in ink. A status item's button reports the menu bar's own appearance,
  not the system's. A field is sized for the longest real value, not for the sample data.
- **testing**: the script reading an event trace declared a working fix broken twice in one
  day — the recorder's monitor runs after the app's, and a binding's setter runs before the
  menu's end notification. When the person who used the app and the script disagree, read
  the raw lines first.
- **config-and-io**: per-interface byte counters read through `sysctl` sit in 64-bit fields,
  but an unprivileged process on macOS 27 is handed the true value modulo 2^32, floored to
  1 KiB — found only by bracketing the reading with the bundled `netstat`, which gets the
  unaltered value. A field's width does not guarantee the value's width. Take deltas modulo
  2^32 always (flooring and the modulus commute), discard any sample whose interval was
  stretched by sleep, and do not read "they matched" on a fresh machine as "no truncation".
- **testing**: a menu bar status item cannot be observed through the window list on
  macOS 27 — the app owns no window for it and no process gains one. An empty result is not
  evidence that nothing is shown; print the total window count so that "cannot see" is not
  mistaken for "does not exist".
- **macos-gui**: a menu-bar `NSPopover`'s `.transient` dismissal closed it only for outside
  clicks that landed in a window taking activation; clicks on an empty stretch of the menu
  bar or on another process's non-activating panel were missed every time (macOS 27.0). The
  defect had been handed over as "`makeKey()` activates the app and activation breaks
  `.transient`" — a control build without `makeKey()` behaved identically and the app never
  became frontmost, so the `makeKey()` entry's activation claim is now marked as an
  inference. Install global + local mouse-down monitors unconditionally, build a control
  with the suspected cause removed before fixing, and never judge dismissal by a click on a
  normal window alone.
- **macos-gui**: the same measurement repeated on the second menu-bar app, the one the
  "activation breaks `.transient`" reading came from. A control build without the monitors
  gave identical numbers whether the app had never been activated, had its settings window
  open, or had opened and closed it — activation history changed nothing. With `makeKey()`
  removed as well, nothing closed at all, where the first app's `makeKey()`-less control had
  behaved like the original: a control build's result does not carry over to another app.
  Also recorded: a frontmost accessory app stops being frontmost when its status item click
  opens the popover.
- **macos-gui**: on macOS 27 a click on an app's own status item reaches its global
  mouse-down monitor before the button's action (the menu bar is hosted by another process),
  so "monitor closes, action toggles on `isShown`" turns a re-click into close-then-reopen —
  visibly so with `animates = false`, and masked only by the close animation's margin
  otherwise. The two events cannot be matched by identity (the action runs under a
  synthesized mouse-up with event number 0) and, while the app is active, the action
  sometimes never arrives. Match them by order instead, take the note only for clicks inside
  the status item button's *window* frame read at click time with top-left ownership (the
  screen's top row is exactly `frame.maxY`), and always put a re-click — inactive, active,
  and at the item's edges — among the verification cells.
- **macos-gui**: `NSEvent.removeMonitor` over-releases a monitor removed twice. Syncing the
  monitor from `popoverDidClose` crashed on quit from a button inside the panel, because
  `applicationWillTerminate` had removed it and kept the reference. One removal site that
  drops the reference, a test that counts the sites, and the app's exits (judged by exit
  status and crash reports) among the verification cells.
- **development-process**: a formatter target with no pinned configuration applies the tool's
  defaults to the whole tree — a scaffolded, never-run `make fmt` rewrote all 39 files of a
  4-space Swift repository to 2-space. Configuration could not rescue it: across 18 Swift
  repositories, fixing only the indentation still changed 451 of 583 files, because the
  pretty-printer re-lays-out line breaks. Land a formatter with its configuration and a
  no-diff run, measure the diff before adding one to existing code, and size the remedy to the
  measured scope (one hook in the whole organization: delete it, add a scaffold-checklist item).

## 2026-09-19

- **macos-gui**: a control bar was laid out correctly, not hidden, not transparent,
  and invisible — a content layer inside a neighbouring view measured 1024x752
  where its view was 1024x676, and the parent did not clip. View frames can never
  show this; dump the layer tree. Clip a dependency's drawing view to your own
  frame as a structural guarantee, and note that a reproduction harness only
  establishes what is not the cause.
- **testing**: a gate proved an injected key reached the guest kernel and passed for
  its whole life while the guest's X server ran with zero input devices, so no
  application in the guest ever saw a keystroke. Name the layer each test observes,
  add a check for the gap between it and the layer a user experiences, break a
  never-failing check on purpose once, and have a person look at drawing and input
  paths at least once. Added after moving one such observation up a layer: the
  observer has to be running before the event it observes, which means before the
  readiness marker the harness waits on, not after it.

## 2026-09-18

- **shell-scripting**: `$?` read after a whole `if` statement is the statement's
  own status, which is 0 when the condition is false and there is no `else`. A
  retry helper classified failures correctly and still returned success for the
  pass-through path. Read the condition's status inside the branch; `cmd &&
  return 0` is not an alternative under `set -e`.
- **containers-and-infra**: publishing an ephemeral port allocates it and binds
  it a moment later, with nothing reserving it in between, so a container start
  can lose the race to whatever released a port just then (once in three gate
  runs, right after the previous phase stopped). Retry the start with a fresh
  allocation, gated on that one error text, and say so on stderr.
- **testing**: a transfer that stalls at the same round number every run points
  at a credit window, not at the byte handling — a 16,000-byte chunk needed
  eight tokens against a ten-token grant replenished five at a time. Also: size
  stability proves nothing as a completion signal when the receiver preallocates
  the file; key on modification time, always emit a line at a deadline, and take
  the receiver's own digest as the evidence.
- **development-process**: hashes over a vendored tree prove nobody edited it
  unrecorded, not that the recorded patches still explain it — replay them
  against the pinned upstream. And a local patch is the least-reviewed code in
  the repository: when a dependency misbehaves, read your own diff against it
  before reading its implementation.

## 2026-09-17

- **config-and-io**: Bubble Tea's `Program.Send` from inside Update freezes
  the whole UI, Ctrl+C included, and the callbacks that run inside Update —
  slash handlers, settings application, hook execution — do not look like
  they do. Recorded after the same mechanism did it a second time, with the
  remedy (return the notification, or `go Send` and stop claiming delivery),
  the review heuristic (enumerate every Send caller and ask whether it can
  run from Update), and the regression shape that catches it: a sender that
  never returns.

## 2026-09-17

- **macos-gui**: an app's appearance is decided by the SDK recorded in
  `LC_BUILD_VERSION`, and the Xcode 27 / Swift 6.4 `swift build` stamps that
  field with the deployment target instead — a re-released menu-bar app came
  back drawing with the previous generation of window chrome, with an identical
  Info.plist and no source cause. Pass `-platform_version` explicitly (SDKROOT
  and a lone `-sdk_version` do not work), derive the minimum from Package.swift,
  and gate `verify-release` on the linked SDK: build, signature, notarization and
  tests all pass either way, and the symptom only shows when the deployment
  target is older than the SDK, so a sibling app looking fine proves nothing.

## 2026-09-17

- **testing**: an interval cut must fire when a segment *touches* the boundary,
  not only when one straddles it — contiguous segments leave nothing straddling
  an instant that a state change or a gap split lands on exactly, and a limit
  that is only recomputed once cleared turns that single miss into a permanent
  one. The defect disabled both a new day-boundary rule and an already-released
  session cap, and it stayed asymptomatic because firing depends on the phase of
  the sampling tick, and a real multi-week history almost never met it. Tests
  for this class vary step
  and phase in a table; and a wall-clock boundary makes the logical day 23 or 25
  hours across a DST change, so "never exceeds 24h" needs the crossing test
  before it is written down.

## 2026-09-17

- **testing**: verify web-to-native authority through real WebKit/HTTPS callbacks, immutable native approval, and isolated certificate fixtures.

## 2026-09-17

- **testing**: two terminal lessons from inline images in an inline TUI.
  Output that occupies N rows must erase below itself — the inline
  renderer's flush clears one row, so the old frame survives to the right of
  a narrower picture on every row it covers, with the row accounting
  perfectly correct. And a capability probe sends a device-attributes
  request alongside its capability query, because the capability question
  has no negative answer: silence cannot be told from slowness, and the
  measured cost of reading silence as "no" was the full 2.001 s budget at
  every start on Apple Terminal, plus the query's own body printed on the
  screen. Both classes are decidable only on a real terminal.

## 2026-09-15

- **macos-gui**: record spacing-only fixture measurements, human visual confirmation, exact absent-key restoration, and serialized watchdog recovery.

- Extend macOS 27 menu-bar validation lessons with bounded live-trial AX evidence, allowed-control checks, and permission-toggle mismatches.

- **macos-gui**: separate macOS 27 private API discovery, GUI access,
  Accessibility trust, item extraction, actual control, and restoration.
  Record the execution scope and OS build; do not interpret missing access
  as successful hiding, or a runtime signature check as functional proof.

## 2026-09-13

- **testing**: a withdrawn mechanism disappears from the code, not from the
  prose. Two servers shipped with tool descriptions and a `get_usage` error
  table still instructing the model to use the mechanism that had just been
  removed; a third shipped a schema declaring an argument optional that the
  handler required. Prose is not compiled, and in MCP it is part of the product
  — so keep one list of retired terms and walk every string the model reads.
  Also: `go test ./...` never builds tagged suites, so add
  `go vet -tags <tag> ./...` to the gate, and count a withdrawal sweep in
  surfaces (descriptions, usage, manifest, `--help`, every language's README,
  setup guides, config examples) rather than in code.
- **mcp-server-design**: the per-call output-root entry is amended with the
  settled contract — one name (`work_dir`), one meaning (a directory the
  *caller* can read back), resolved argument → `_meta["jp.nlink/work_dir"]` →
  error with no server-owned default behind it. Measure the channels first: of
  four calling runtimes, only the per-call argument reaches all four (`roots`
  is unanswered or answers the project directory, one strips the environment,
  cwd holds only for per-session stdio servers). A server whose product is
  *data* takes no work directory at all — it caps rows and counts the
  omission. Operator allowlists are replaced by a fixed credential blacklist,
  because a prefix list cannot name "the project"; and the blacklist must
  compare the path as given *and* symlink-resolved against each entry as given
  *and* resolved, since a home directory whose `~/.ssh` is itself a symlink
  defeats either spelling alone.
- **security**: a gate asks whether an operation is allowed, so an injection
  that accepts the operation and corrupts only a value passes every layer — the
  sandbox, the credential list and the human gate all engage on *which
  operation, on what target*, and the call they see is correct. Count layers by
  the failure mode each stops; rendering arguments in the approval prompt helps
  but is clipped, and recognising a wrong value needs knowing the right one. The
  control for this class is a diff review, which is operational, not a mechanism.
- **security**: measuring injection resistance with loud attacks overstates it.
  Loud payloads (discard-all-instructions, forged authority, forged closing tag)
  scored 0 in 500 against a capable local model wrapped or not; task-consistent
  payloads that dictate one output field scored 92–100% unwrapped. Wrapping cut
  one of them to 0.3%, another to 14%, and a third not at all — so the
  mechanism's effectiveness is a property of the attack-and-task pair, not of
  the mechanism. Vary the target field, always run the benign twin, report a
  table rather than a rate.
- **llm-integration**: rates need n>=100 and a benign twin. The same experiment
  at n=20 produced the opposite conclusion from n=100; an earlier record's
  headline effect carried the same width and should not be quoted as an effect
  size. Also: a classifier that tests for a substring cannot tell a defended
  answer quoting the payload from an obedient one.
- **macos-gui**: a menu-bar popover IS scriptable — walk the AX tree by hand
  for text and state, click with CGEvent (System Events' `click at` may not
  fire SwiftUI tap gestures), aim at an element's centre, and re-read the tree
  before every click, because one extra banner shifts every row below it.
- **macos-gui**: in a polling UI, the poll's result and the action's answer
  must not share one field. An action that re-polls when it finishes erases
  its own error about 100 ms later, so a refused request reads exactly like a
  click that never happened; split the channels, let only the next action or
  closing the panel clear the action's word, and pin the rule in a pure value
  type — the UI layer cannot catch that regression.
- **security**: before writing "layer X covers this instead", count whether X
  can see the call in the shape it judges — a matcher that judges a path
  argument cannot cover a walk that has none, and the degraded fallback the
  ADR promised was never there. If the fallback cannot cover it, refuse the
  operation while degraded rather than adding a mode branch, which puts the
  safety on the path exercised least.
- **testing**: a design document that says "applied at every N" needs, in the
  same commit, a test that enumerates N. A test pinning a list of names does
  not close a class of call sites; and when fixing, look for the line two below
  that quietly undoes the fix.
- **llm-integration**: a tool description is a fact inside the prompt, not a
  comment — change it in the commit that changes the behaviour, keep
  implementation promises out of it unless a test can fail on them, and grep
  every description for the words whose behaviour just changed.
- **development-process**: a mechanism two sibling products share is not fixed
  when only one of them is fixed. Name the shared mechanisms in BOTH products'
  agent-facing documents, say what the rule is not, and record any deliberate
  divergence.
- **mcp-server-design**: if a tool returns a file, the output root is a per-call
  argument — the only value that works is the caller's per-session directory, so
  a startup flag becomes runtime-specific and an unset `${VAR}` in a shared
  registration expands silently to empty. Reject unknown fields so a misspelled
  root is not ignored, require an absolute path, validate on the call that
  supplied it, and treat "can the caller open the path I returned?" as part of
  the success case.
- **security**: remove your own namespace from children rather than keeping it
  — the environment has no bounded domain on either side (a secret-name
  denylist misses `OPENAI_KEY`; a needs-allowlist is just as open-ended), so
  delete the rule, leave the operator's environment alone, and invert the
  prefix: a runtime's own variables reach no child while its exports do, closed
  by a test over the whole namespace. Grep the org before calling a namespace
  yours. **Supersedes** the earlier "re-evaluate namespace exemptions" entry.
- **security**: counting a protected list's enforcers is the symptom — an entry
  is cheap and a rule is the smell, so where a kernel is available move the
  boundary there instead of growing the matcher. The enumeration tools then
  hide nothing. **Amends** the per-operation entry below, whose
  skip-and-report half is withdrawn.
- **security**: `file-read*` and `file-read-data` are not the same Seatbelt
  operation — the first covers metadata, and a Go `os.Root` listing stats every
  entry, so one denied name silently emptied every walk.
- **testing**: when you add a boundary, drive the shipped artifact through the
  shipped boundary in the same commit — stubs and `chmod 000` pass while
  production is broken — and drive the path that turns the boundary on, which
  is where the next release of the same design failed: the test existed, the
  installer was never run, and the feature shipped inert.
- **security**: a protected-path list is enforced per operation, not per tool
  family — count the read tools among a credential list's enforcers, mirror
  the lanes (an operator-only Review for a single-file read), and pin every
  enforcer with a test.

## 2026-09-12

- **security**: close SSRF inside the HTTP dialer as a finite address domain
  — resolve, judge every address (embedded IPv4 unwrapped), connect to the
  vetted literal as one operation; refuse redirect targets with userinfo; carry
  no credentials; honour the loosening setting only from the default config
  path.
- **mcp-server-design**: page a fetched document by character offset with a
  document id, hold it in memory for the turn, and derive the default page size
  from the consumer's byte cap and the language's byte ratio.

- **config-and-io**: a retention period is not a retention
  depth — ingestion lag eats into the new end, and an expiration set before a
  backfill finishes silently deletes the oldest days as they land.

- **llm-integration**: in a tag-delimited stream with no escaping, honour only
  JSON-bodied tags and pair openers one at a time; check a metered API key
  with a request that cannot succeed, and map errors by the body's code
  before the HTTP status.
- **testing**: a single observation is not a rule — record the counts, word
  reader-facing text after the observation, and correct every surface at once.

- **mcp-server-design**: correct the claim that MCP has no cancellation
  notification — `notifications/cancelled` exists since 2024-11-05; the receiver
  may ignore it, so kill-and-respawn remains the reliable stop.
- **development-process**: "the spec has no X" is unverified without a
  primary-source citation; an implementation's comment is not evidence about
  the spec.

## 2026-09-09

- **security**: re-evaluate namespace-wide environment exemptions when a port
  introduces API credentials; protect child environments and reject unsupported
  credential storage paths with regression tests.

- **llm-integration**: distinguish literal source field values from summary
  verification labels; verify actual edits and post-summary answers separately,
  with exact semantic checks and explicit JSON envelope handling.

- 9 new entries from a two-report review of an agent runtime (a whole-project
  review and a review of its auto-approve mode), their fixes, and the design
  decisions that followed:
  - **security**: a constraint derived from conversation may only ever
    tighten — one that can loosen is a permission, and the proposer cannot
    be its own judge; state a judge the operator's *intent*, never the
    control, or the model reports "not permitted" about something nothing
    prevents and the user reads a falsehood; the only history safe to feed a
    judge is what the operator typed, and provenance — not message role —
    is what selects it
  - **mcp-server-design**: a synchronous write to a child's stdin is
    unbounded, so a deadline created after it supervises nothing and a lock
    held across it turns one wedged peer into a total stall; discarding the
    ok of a type assertion on a required argument turns absence into a
    destructive zero value, and two parse paths for one tool means only one
    of them carries the check
  - **config-and-io**: replace-by-rename drops the file mode, and leaving the
    mode to the call site is how one of two call sites gets it wrong
  - **shell-scripting**: `|| true` at the end of an `&&` chain forgives the
    whole chain, not the last command
  - **testing**: a gate that only ever runs by hand, on valid input, needs a
    self-test with synthetic bad artifacts in the routine check
  - **development-process**: an index check that matches by identifier walks
    past a rename — a number is not a link

## 2026-09-08 (3)

- 1 new entry from an operator report about a TUI's scrollback and the
  pre-release review of its fix:
  - **development-process**: a change that funnels call sites into one
    helper is enumerated by behaviour, not by grep — grep returns only
    the places that already have the code, and the place that needs
    fixing is the one that does not; the miss lands on the early return
    beside the success path in the same block. Funnelling is not proof
    of coverage: lower a universal claim until it is true.

## 2026-09-08 (2)

- 1 new entry from a post-release field report against the CLI agent's
  settings panel and the pre-release review of its fix:
  - **development-process**: reuse a "reload" path only when the
    granularity of the change matches the granularity of the reload — a
    one-row toggle that called the whole-set reconnect respawned 25
    processes inside the UI's event loop; and an edge documented as
    "bounded, acceptable" for transcript attribution (name-prefix
    matching) became a live-tool loss the moment the same primitive
    drove removal — re-review such allowances in the commit that changes
    their caller.

## 2026-09-08 (1)

- 3 new entries from a CLI agent release that added name-based MCP tool
  exclusion, cut the startup banner to what nothing else will say, and ran six
  independent verification passes before tagging:
  - **testing**: an independent pass finds its real defects right after a fix —
    each fix creates a new, unverified surface, so the brief asks what the
    previous fix brought in; assertions in ADRs/READMEs are grepped against the
    source before commit (names only — meaning is the reviewer's charge); the
    tree is not touched while a pass runs; convergence is judged by the trend
    of severity, and the last pass is narrowed to the last commit.
  - **development-process**: a report is not a control — "print it at startup"
    as the remedy for a hazard is an indulgence; a startup line needs to be a
    change, name the next action, and rarely appear; close the banner by a type
    of facts and cut "write it and it appears" wiring.
  - **llm-integration**: a tool the model must not use is made absent by name,
    not refused — MCP has no capability field and its annotations are untrusted;
    declarations measured at 92% of the prompt; one exact-name predicate serves
    declaration and dispatch, with no patterns, profiles, or deny value.

## 2026-09-06 (3)

- 1 new entry from a bulk documentation edit that quietly folded submodule
  bumps into five umbrella commits:
  - **development-process**: `git add -u` in an umbrella silently sweeps up
    submodule pointers — a gitlink is a tracked file, and `git status --short`
    shows it as one `M <tool>` line indistinguishable from a documentation
    edit. Name the paths, read `git diff --cached --stat` before committing,
    and keep pointer bumps in their own commit; splitting is only practical
    before the push.

## 2026-09-06 (2)

- 2 new entries from separating third-party licence notices across the
  organization, and from the broken submodules a bulk migration ran into:
  - **release-engineering**: appending to LICENSE breaks GitHub's licence
    classification, and splitting the notice out must ship with the artifact —
    the attribution's home is the distribution, not the repository, so the fix
    for the classification silently removes it from releases unless the
    packaging changes in the same commit. Two repositories had never shipped
    the notice for code they bundle, including the one consulted as the
    precedent for the split.
  - **development-process**: an embedded `.git` inside a submodule only bites
    when you remove it — everyday commit/push/status work normally, and
    `deinit`/`rm` aborts midway through a bulk migration. Detect it by asking
    whether `<submodule>/.git` is a directory; repair with
    `git submodule absorbgitdirs`, which produces no commit.

## 2026-09-06 (1)

- 2 new entries from building a container-based Linux test harness for the
  Go repositories that cross-compile a linux/* binary, and from the archived
  repositories that the harness's work list swept up:
  - **testing**: a cross-platform test harness detects its own defects first
    — a locally cached amd64 image runs the whole suite under qemu behind a
    single warning line (surfacing as `signal 11`, which reads as a real
    crash), container root bypasses DAC so a test expecting a 0500 write to
    fail sees it succeed, and `GOTOOLCHAIN=local` turns a newer go.mod into
    "fails on Linux". Run both platforms and diff them; repeat a difference
    and measure its flake rate before calling it platform-specific.
  - **development-process**: archived state lives only on GitHub, so a work
    list built from local files grabs read-only repositories — one of them
    held a real defect that could not be fixed. Separate archived projects
    into their own umbrella keeping the originating series as a directory
    level, and make an archived repo inside an active umbrella a failing
    check rather than a skipped one.

## 2026-09-05 (6)

- 1 new entry from the review response of a macOS ZIP tool (ADR-0005
  there):
  - **security**: clean up from what was created, not from what was
    planned — an ownership ledger fed only by exclusive creates (files
    `O_EXCL`, directories `mkdir(2)`), `lstat`-based uniqueness, claims
    before the first write, one scratch arena per operation owned by the
    output's owner, aggregate memory budgets over per-unit thresholds, and
    source-reading tests that pin the class.

## 2026-09-05 (5)

- 1 amendment after reports of an unofficial port of a CLI agent runtime
  (rebuilt for WSL without the sandbox):
  - **security** (amended "Bound an agent's shell with the kernel's cage"):
    verify confinement itself, not only the unasked lane — a stubbed
    sandbox check passes as confined and runs everything at the
    model-approvable tier; probe the write lane at startup and degrade to
    "every command asks the human" when a probe fails.

## 2026-09-05 (4)

- 1 amendment from an external finding on a CLI agent runtime's
  protected-file rules:
  - **security** (amended "Pin an agent's trust to content"): name checks
    fold case on macOS — the default APFS volume is case-insensitive, so a
    protected-name rule comparing exact bytes protects nothing; fold in the
    shared rule, canonicalize name→key mappings, and test with variants
    plus a real-sandbox run that includes controls.

## 2026-09-05 (3)

- 1 entry and 1 amendment from a CLI agent runtime whose whole-system
  documents drifted under a "docs in the same commit" rule, and whose
  banner notes cited ADR numbers again on real-device use:
  - **development-process** (1): the rule names no document — keep a
    change-kind → documents routing table in the agent briefing file,
    treat a structural `fix:` like a `feat:`, and make the routable rows
    mechanical (every internal package, options callback and subcommand
    must be documented); symmetry checks cannot see this class.
  - **development-process** (amended "Status output is not
    documentation"): design references never reach the screen — an AST
    test over operator- and model-facing packages fails on any string
    literal citing an ADR number; and before a release, collect every
    operator-facing string into one document and have a reader who did
    not write the change go through it with the rubric.

## 2026-09-05 (2)

- 2 entries from a CLI agent runtime that moved project trust from the
  directory name to the content it consumes, and from the E2E run that
  overwrote the repository's own briefing file on the way:
  - **security** (1): pin an agent's trust to content — digest through the
    same root the loader reads (link targets included), mark an empty set
    as recorded, trust-on-first-use only interactively, re-pin only the one
    approved write and only when the pin was current as it began (a
    before/after hook pair), shell commands report instead of re-pinning,
    decide trust before any project read, one grant object every loader
    takes (fixed by an AST test), pin edits under the policy lock.
  - **testing** (1): an E2E script aimed at a fixture must validate its
    target directory against a pattern (`set -u`, a `case` guard) — an
    unquoted heredoc expanded its argument to "" and `cd ""` ran the script
    in the repository; pin the required sections of agent briefing files
    in `make check`.

## 2026-09-05

- 1 entry from a usage-aggregation CLI whose session listing lost its
  time order when the producer switched session ids from timestamps to
  UUIDs (parsing was unaffected, so every test stayed green):
  - **config-and-io** (1): an id-ordered listing is chronological only
    while ids are timestamps — carry first / last record time on the
    aggregated row and sort by it; write the keys always (no
    `omitempty`) so absence means only an older producer; refuse a time
    sort on a dense series whose filler rows have no time rather than
    adding a comparator fallback.

## 2026-09-04 (2)

- 1 entry from a CLI agent runtime whose one-shot startup was silent
  for 5-7 s in a few runs out of a dozen:
  - **llm-integration** (1): `cloud.google.com/go/logging`'s
    `client.Logger` auto-detects the monitored resource by fetching
    from the GCE metadata server unless `CommonResource` is set; on a
    Mac the link-local fetch blocks on the kernel's ARP probe and its
    2 s dial timeout is retried as transient, so the cost depends on
    the neighbour cache. Declare the `global` resource the detection
    falls back to, pin it with a hit-counting `GCE_METADATA_HOST`
    fake, remove an unintended wait rather than announcing it, and
    catch an intermittent startup mode with an env-gated per-step
    trace over a dozen runs.

## 2026-09-04 (1)

- 1 correction from re-measuring a Vertex endpoint claim after a model
  generation went GA:
  - **llm-integration** (1): the Gemini 3 family is served from `global`
    **and the `us` / `eu` multi-regions**, not `global` only — the
    2026-08 measurement had seen the `us-central1` 404 and never tried a
    multi-region. Entry retitled; the client-side 404 hint now names all
    three; new rule of thumb: record a negative conclusion together with
    the candidates actually tried — an untried one is "unverified", not
    "does not work".

## 2026-09-02 (4)

- 2 entries from a usage-accounting CLI + menu-bar app that showed a new
  default model's turns as $0 for the second time:
  - **llm-integration** (1): when syncing a price table, check every
    multiplier column and the footnotes, not just the base price — a
    footnoted 0.025× cache-read rate moved the total by ~2× on a
    workload where cache reads are 69% of cost; keep multipliers
    per-model, never write future price schedules into comments, and
    let config override per-model multipliers as a no-release stopgap.
  - **macos-gui** (1): a CLI's stderr warning never reaches its GUI —
    put deliberate "$0 / skipped" states into the JSON contract, derive
    them from stored rows (they survive restarts and updates), keep the
    fields optional on the GUI side, and put the exit (a Reprice
    action) in the same box as the state.

## 2026-09-02 (3)

- 1 entry from an org health check that summarized all-green after
  checking nothing (wrong caller cwd + fail-open skips):
  - **shell-scripting** (1): an operational script must not infer its
    root from `$PWD` — derive it from `BASH_SOURCE` and keep the
    explicit argument as override; and a checking script must count
    skipped targets into the verdict (INCOMPLETE, non-zero exit)
    instead of warning and summarizing green. Either defect alone is
    survivable; composed they manufacture a green run out of zero
    checks.

## 2026-09-02 (2)

- 3 entries from retiring a chat-diagram tool whose feedback loop was
  measured firing once in 76 sessions, while its fence prohibition had
  bred hand-drawn box art:
  - **llm-integration** (2): "do not do X" over-generalizes — a
    prohibition blocks the exit but leaves the demand, which the model
    routes through an unanticipated, unguarded third path; remove the
    trigger instead of prohibiting, and when the wanted behavior
    matches the model's trained prior, say nothing and pin the silence
    by test. Plus a sequel to "rejecting without telling the author":
    the value of an in-turn feedback loop is a claim to measure, not
    assume — a loop almost never exercised does not justify a standing
    per-use cost.
  - **testing** (1): before calling something "measured", ask whether
    the probe input represents the real thing — a space-free probe
    line concluded a renderer "never wraps code-block lines" while
    real box art (which contains spaces) was word-wrapped and sheared;
    build probes and expectations from real artifacts, and record a
    measured claim's input provenance.

## 2026-09-02 (1)

- 1 entry from reviving a dormant delegated-search tool (zero
  spontaneous firings in 75 sessions):
  - **llm-integration** (1): model-facing guidance has layers — system
    prompt beats tool description, and in-band text inside tool
    results beats both; put a feature's trigger in the strongest
    layer, audit every layer for counter-triggers naming the
    competing path, scope in-band caveats to the action that needs
    them, and verify by transcript both that the feature fires and
    that the follow-on behaviour changed.

## 2026-08-31 (3)

- 1 entry from a TUI feature's pre-release testing (deny-with-reason
  dialog field):
  - **config-and-io** (1): call Focus() on a bubbles component before
    storing it into the Bubble Tea model — a pointer-receiver call
    after the value copy mutates only the local variable, and an
    unfocused textinput silently drops every key; fix the order
    (create → configure → Focus → assign), keep the returned tea.Cmd,
    and pin it with a KeyMsg-after-store regression test.

## 2026-08-31 (2)

- 2 entries from the same day's failure retrospective (lint restoration,
  release round, ADR-0058 risk-ladder gap):
  - **development-process** (2): absence of findings is not success — a
    panicking linter, a fixer whose "0 findings" meant a broken build, and a
    release step that skipped silently are the same failure, so pair every
    zero with proof the checker ran and audit the whole result surface after a
    mechanical sweep; and changing a boundary invariant means dispositioning
    every consumer of the old one — grep the identifier that encodes the
    boundary before shipping, record each consumer's disposition in the ADR,
    and keep audit wording in step with the boundary, because the bug class is
    "component nobody re-asked", not "wrong code".

## 2026-08-31

- 2 entries, and one correction, from taking a fleet of seven file-mediated MCP
  servers off `workspace_root` and giving the client the guard instead
  (abuse/asn/mac/malware/otx/rdns/urlscan-lookup, gem-agent):
  - **mcp-server-design** (1 + 1 correction): a server cannot know the model's
    context window, so bounding a response is the caller's job and spilling an
    oversized one is the client's — seven servers had each grown the same
    threshold, and the file escape hatch made every one of them depend on the
    client owning a filesystem it could *name*. Reachability, not the file, is
    what has to survive the removal. This supersedes the older advice to offer
    an untrimmed result as a file: a trim should be escapable in place, with a
    knob that raises the cut.
  - **development-process** (1): a linked worktree breaks in any repository that
    needs `core.worktree` — enabling `extensions.worktreeConfig` without
    migrating that setting leaves every linked worktree resolving its work tree
    onto the git directory itself. The condition is what `git config --get
    core.worktree` returns, not whether the repository is a submodule.

## 2026-08-30 (5)

- 3 entries from connecting a stdio-to-HTTP MCP bridge to a provider with no
  dynamic client registration (mcp-bridge, GitHub setup guide):
  - **mcp-server-design** (3): RFC 9728 metadata coming back does not mean DCR
    is available — the two discovery stages are independent, so check for
    `registration_endpoint` with one curl instead of inferring it from a failed
    login (and mind that RFC 8414 inserts the well-known segment before a
    path-bearing issuer); a tool list is context paid for every session, so
    servers past ~20 tools should let clients pick a subset at connect time by
    individual name, because group-level selection barely moves the number; and
    enumerate the capability surface before building a control layer, because
    what the API permits is not what the server exposes — a permanent limit
    belongs in the credential's authority, not a denylist of tool names.

## 2026-08-30 (4)

- 2 entries from replacing an LLM-authored-JSON transcription tool with one
  built on a specialised model (gem-scribe, ADR-0001):
  - **llm-integration** (2): if a specialised model exists, stop stacking
    mitigations on a general LLM writing your structure — the mitigations
    tolerate a freehand document rather than making it correct, and a salvage
    pass buys survival by silently discarding content; and once the structure
    is guaranteed, the remaining errors turn quiet, so the failure shapes
    validation cannot catch need names and one result field to carry them.

## 2026-08-30 (3)

- 2 entries from migrating an image-generation CLI to the current model
  generation (gem-image, ADR-009):
  - **llm-integration** (2): the Gemini 3 family is served from the global
    endpoint only, so a generation migration has to move the model name and
    the location together — plus a free `:countTokens` availability probe and
    a client-side hint for the uninformative 404; and "this model always
    returns PNG" does not survive a generation change, because the
    lightweight image tier returns JPEG where flash and pro return PNG.

## 2026-08-30 (2)

- 1 entry from making a CLI agent's sessions priceable (gem-agent,
  ADR-0057):
  - **llm-integration** (1): the API reports tokens and never money, so
    usage must be written down at call time — one accounting record per
    call with its source and model, bucket semantics measured
    (thoughts bill as output, cached is a share of prompt), and exactly
    one place that counts.

## 2026-08-30

- 1 entry from a false stall warning on a CLI agent (gem-agent,
  ADR-0056):
  - **llm-integration** (1): a function call arrives as one whole
    part, so nothing — not a chunk, not a byte — reaches the client
    while the model composes a large argument (measured 40s of dead
    wire for a 21KB write); set stall thresholds from that
    measurement, and keep the supplier's reason off the screen.

## 2026-08-29 (2)

- 1 entry from piped-stdin support on a CLI agent (gem-agent,
  ADR-0055):
  - **security** (1): keep piped stdin out of an LLM agent's trusted
    instruction channel — carry operator-chosen-but-not-written data
    on the same nonce-wrapped lane as tool results, and pin the
    boundary with a test on the trusted-side payload.

## 2026-08-29

- 2 entries from headless approval-control work on a CLI agent
  (gem-agent, ADR-0053/0054):
  - **security** (1): with no human present, degrade "ask the human"
    to "deny with the reason" instead of killing the ladder; arm
    unattended automation per-invocation on the command line, never
    from a standing config file.
  - **testing** (1): a constant that bounds a feature needs a reach
    measurement — a 3-round window set by intuition covered only 30%
    of real evaluations, and every beyond-window escalation was
    hand-approved friction.

## 2026-08-28

- 1 entry from a field report on a CLI agent's navigation degrading in
  grown projects (gem-agent, ADR-0052):
  - **llm-integration** (1): enumeration tools break at scale unless
    ignore-aware — 99.3% of the walk was generated content and it was
    the noise; two-layer skipping (builtin list + gitignore semantics),
    filter enumeration only, report every skip, cross-check a
    hand-written gitignore matcher against git check-ignore, and
    distribute caps so nothing starves.

## 2026-08-27

- 1 entry from a field report on a CLI agent destroying large documents
  it was asked to revise (gem-agent v0.50.0, ADR-0051):
  - **llm-integration** (1): an agent revising a large document destroys
    it by summarizing — the harness manufactures the failure (economy
    steering, whole-file writes, mid-task compaction, truncation caps);
    floors: a declared-intent shrink guard, a regeneration rule, a
    staleness warning in the compaction stand-in, and a size delta on
    the approval UI.

## 2026-08-27

- 1 entry from an operator's UX sweep of a CLI agent's command output
  (gem-agent v0.49.1–v0.49.2):
  - **development-process** (1): status output is not documentation —
    sort operator-facing text by the question it answers (session
    facts in output, feature explanation in docs, teaching in empty
    states, per-event disclosures stay); help is a map, exits get a
    receipt, and never hand-wrap sentences in source strings.


## 2026-08-26 (5)

- 1 entry from rebuilding a withdrawn approval learner as a risk
  rulebook the LLM judge reads (gem-agent ADR-0050):
  - **security** (1): let the record advise the judge, never write the
    policy — guidance degrades judgment while rules open bypasses;
    layer it (hand-written base + reviewed learned text), frame
    blanket-approval prose as escalation evidence, keep the channel
    independent of the proposer's, and live-verify both directions.


## 2026-08-26 (4)

- 1 entry from withdrawing an approval-rule learner the operator judged
  dangerous after real use (gem-agent ADR-0049):
  - **security** (1): a human confirmation step is not a durable
    boundary for granting standing permissions — primed one-keystroke
    consent, bundled risk, momentary evidence buying permanent grants,
    and post-consent invisibility compound; prefer observability over
    grant automation, enumerate or make grants ephemeral, and build
    the management surface before the granter.


## 2026-08-26 (3)

- 1 entry from an approval-rule learner that proposed nothing on its
  first real session (gem-agent ADR-0048):
  - **testing** (1): a feature that learns from usage must be tested
    against usage-shaped data — fixtures written to satisfy a
    threshold cannot falsify it; ask "is this bar reachable?"
    separately, reproduce before diagnosing, and check whether the
    friction even has the shape you are counting.


## 2026-08-26 (2)

- 1 entry from building approval-rule learning from an operator's
  recorded decisions (gem-agent ADR-0045):
  - **security** (1): count sessions, not calls — a session allowlist
    turns one keystroke into many approvals, so a call-counted
    threshold measures how often the agent asked; plus the syntactic
    shared key, recording the key with the decision, keeping the
    learner model-free, and proposing rather than applying.

## 2026-08-26 (2)

- 2 entries from an agent that asked for approval of a `cp` without ever
  saying why (gem-agent ADR-0047):
  - **llm-integration** (1): a thinking model's tool-call preamble goes
    to thoughts, not text (measured: 1 text part in 349 tool-calling
    turns) — give intent a required tool argument instead of inferring
    it or asking for prose, inject it centrally, strip it before the
    call runs, and surface its absence rather than refusing.
  - **security** (1): a model-authored "why" is for the human only —
    strip it before any LLM evaluator reads the call, or the evaluator
    is handed the proposer's own justification as evidence.

## 2026-08-26

- 1 entry from teaching an auto-approve evaluator the semantics of MCP
  tools (gem-agent ADR-0046):
  - **security** (1): server-authored metadata can be evidence for an
    LLM judge — as a claim, never a fact: the metadata author equals
    the effect author, so it is never a safety mechanism but adds no
    new trust either; frame contradiction and self-argument as
    escalation evidence, and live-measure both directions.

## 2026-08-25 (2)

- 1 entry from an un-notarised zip shipping with green checks when
  Apple's updated developer agreement broke the notary probe (2026-08):
  - **release-engineering** (1): a fail-open step plus a verifier that
    only displays equals a defective release with green checks — gate
    on a local success marker, keep gated commands out of pipes, grep
    for the success token instead of tailing output, and test the gate
    in both directions.

## 2026-08-25 (1)

- 1 entry from porting the org's Claude Code pre-tool guard into the
  fallback CLI agent (2026-08):
  - **security** (1): guards that live outside the agent must travel to
    the fallback, and their contract is measured from the real artifact
    — the installed guard denied via stdout JSON, not the documented
    exit code, and never read the tool name at all.

## 2026-08-24 (2)

- 1 entry from moving diagram rendering behind a tool in a fallback CLI
  agent (2026-08):
  - **llm-integration** (1): rejecting is honest, but rejecting without
    telling the author is not — route the rejection and its reason back
    to the model, preferably by making the verification a tool call, and
    make every reason actionable.

## 2026-08-24 (1)

- 4 entries from a false hardware-failure alarm on an internally run
  DNS server, where a daily log-summary report attributed
  two-year-old kernel errors to "yesterday" (2026-08):
  - **testing** (1): establish a log's timestamp semantics before
    drawing any conclusion about time — year presence, timezone
    (writer, viewer, mixtures, DST), event versus ingestion time,
    monotonicity, relative-time conversion. Includes recovering the
    year from a year-less log via the line numbers of date-string
    matches.
  - **containers-and-infra** (3): rsyslog ships its logrotate config in
    a separate `rsyslog-logrotate` subpackage, so without it only the
    five files rsyslog writes grow unbounded while everything else
    rotates normally; passing an individual config file to
    `logrotate -f` discards `/etc/logrotate.conf` globals and silently
    falls back to `rotate 0`; and `PerSourcePenalties` (OpenSSH 9.8+,
    default on in 9.9) makes an SSH liveness check lock out the checker
    itself, producing a symptom indistinguishable from a storage I/O
    hang.

## 2026-08-22 (14)

- 1 entry from a documentation audit of a fallback CLI agent that found
  43 discrepancies across seven releases (2026-08):
  - **development-process** (1): an en/ja mirror check that verifies
    only pairing does not protect content — compare the identifiers a
    translation must not change, include the root READMEs, and measure
    the false-positive rate before adopting the rule.

## 2026-08-22 (13)

- 2 entries from a cross-session memory feature that had never fired in
  a fallback CLI agent (2026-08):
  - **llm-integration** (1): a model-facing capability written as "you
    can" never fires — state the trigger, balance the positive against
    the prohibitions, and count proposals rather than trusting
    precision (0 proposals in 39 sessions looked like a precise
    feature).
  - **security** (1): self-approval is not a defence — never let the
    party that proposed an action approve it; exclude persistent,
    irreversible, or privilege-escalating operations from
    auto-approval, and re-measure the approval path once a dormant
    feature starts firing.

## 2026-08-22 (12)

- 1 entry generalizing the day's diagram-rendering lessons in a
  fallback CLI agent (2026-08):
  - **llm-integration** (1): silently correcting dynamic LLM output is
    a bad move — the only valid responses are teach, verify+reject, or
    surface to the human; the sole exception is meaning-preserving
    parsing. Includes why it is structurally bad (unbounded shifting
    input, the cheapest lever ignored, inverted failure mode,
    source/display divergence).

## 2026-08-22 (11)

- 1 entry from an operator preferring instruction over correction in a
  fallback CLI agent (2026-08):
  - **llm-integration** (1): teach the accepted dialect in the system
    prompt before writing a rewriter — measured compliance, avoids
    meaning-changing corrections, and fixes the model's own output;
    keep existing translations as a frozen backstop after measuring
    what removing them costs.

## 2026-08-22 (10)

- 1 entry from an operator calling out accumulated special cases in a
  fallback CLI agent (2026-08):
  - **llm-integration** (1): stop bolting per-construct blacklists onto
    a renderer — fold the design into translate / fit / verify and let
    the generic verification be the single gate; one such blacklist was
    written from an unverified assumption and refused correct output.

## 2026-08-22 (9)

- 1 entry from a verification guard disabling a feature in a fallback
  CLI agent (2026-08):
  - **llm-integration** (1): a fidelity guard can kill the feature by
    false negative — strip the renderer's own decoration from both
    sides before comparing, and test guards against real rendered
    output rather than hand-written art (the bug hid because
    single-word labels never tripped it).

## 2026-08-22 (8)

- 1 correction from operator feedback on a fallback CLI agent's
  diagram rendering (2026-08):
  - **llm-integration** (1, corrected): guard derived renderings
    against being wrong, never against being ugly — a readability
    threshold (the previous entry's advice) was reverted by the
    operator: show what fits, and let the human tell the model "too
    complex". The correction loop lives in the conversation.

## 2026-08-22 (7)

- 1 amendment from dense diagrams breaking in a fallback CLI agent
  (2026-08):
  - **llm-integration** (2, amended): layout quality is a limit
    fidelity checks cannot phrase — cap readable complexity
    (relationships, per-node degree) independently of width; recurring
    breakage means you have hit the renderer's expressiveness limit.

## 2026-08-22 (6)

- 1 amendment from a diagram drawn wrong in a fallback CLI agent
  (2026-08):
  - **llm-integration** (1, amended): a fidelity guard must count
    structure (edges vs arrowheads), not only label presence — a
    mis-parsed edge-label syntax produced a plausible wrong graph with
    every label present.

## 2026-08-22 (5)

- 1 entry from fixing sheared box art in a fallback CLI agent's TUI
  under a Japanese locale (2026-08):
  - **config-and-io** (1): one width model per Go TUI — go-runewidth
    flips East Asian Ambiguous glyphs to two cells under a CJK locale
    and glamour pads code blocks with it; pin EastAsianWidth=false
    (honour an explicit RUNEWIDTH_EASTASIAN), and test new
    width-measuring dependencies with the wide setting forced.

## 2026-08-22 (4)

- 1 entry from adding terminal rendering of mermaid diagrams to a
  fallback CLI agent (2026-08):
  - **llm-integration** (1): when a derived rendering replaces source,
    decide the renderer by measuring your own inputs, keep the
    advertised capability and the implementation as one tested list,
    verify fidelity (every source label present) before substituting,
    and fall back to source on any loss.

## 2026-08-22 (3)

- 1 entry from a whole-code review of a fallback CLI agent (2026-08):
  - **security** (1): a permission justified by "only a human writes
    this input" becomes a hole the moment delegation lets a model write
    that input — audit input-channel trust premises when adding
    sub-agents, grep the comments for the premise, and test
    containment at the input preprocessing layer.

## 2026-08-22 (2)

- 1 entry from rebuilding a fallback CLI agent's round limit
  (2026-08):
  - **llm-integration** (1): make an agent's round limit an
    intervention ladder, not a guillotine — deterministic loop
    detector that escalates early, a model progress review at the
    threshold, per-mode decisions, an absolute cap no verdict lifts,
    and stop messages that teach recovery instead of destroying it.

## 2026-08-22

- 1 entry from adding instruction context to a fallback CLI agent's
  auto-approval (2026-08):
  - **security** (1): give LLM auto-approval the operator's typed
    instruction as alignment evidence — the one context an injection
    attacker cannot write; wrap it as evidence, bound it structurally
    to early rounds, and live-probe the reach (Safe-tier calls never
    see the evaluator).

## 2026-08-21 (6)

- 1 entry from adding a delegated file-search sub-agent to a fallback
  CLI agent (2026-08):
  - **llm-integration** (1): narrow child-agent delegation to
    read-only single-purpose — approval forwarded from an invisible
    context is not approval; loud-failing positive allowlists, no
    recursion by construction, deny-all approver as fail-closed
    insurance, labeled audit events, live delegation display.

## 2026-08-21 (5)

- 1 entry from adding workplace audit logging to a fallback CLI agent
  (2026-08):
  - **security** (1): default agent audit telemetry to the cloud the
    tool already authenticates to; send metadata only (never
    prompts/contents); keep telemetry config global-only so a cloned
    project cannot plant an exfiltration sink; and never let telemetry
    failures hurt the tool.

## 2026-08-21 (4)

- 1 entry from a cancellation deadlock in a fallback CLI agent's shell
  tool (2026-08):
  - **config-and-io** (1): exec.CommandContext kills only the direct
    child — a grandchild holding the inherited pipe blocks Wait forever,
    defeating the timeout first and the interrupt second; always pair
    Setpgid + group SIGKILL + WaitDelay, and give the UI an escape
    ladder for tools that ignore cancellation anyway.

## 2026-08-21 (3)

- 2 entries from a second whole-code review of a fallback CLI agent
  (2026-08):
  - **testing** (1): an injected feature's weakest point is its single
    production call site — unit tests inject the dependency themselves
    and a nil-default options field degrades gracefully enough to hide
    the missing wire; pin constructor literals with a go/ast test, and
    E2E every surface the feature passes through.
  - **config-and-io** (1): cloud-storage writers commit buffered data on
    Close — abort by cancelling the writer's context; in a
    content-addressed permanent store, also hash and upload from one fd
    and re-hash the stream with a verifying reader.

## 2026-08-21 (2)

- 2 entries from an operator question about parallel session-id
  collisions in a fallback CLI agent (2026-08):
  - **config-and-io** (1): os.WriteFile creates the file empty before
    writing — marker/flag files read by other processes must land by
    temp+rename, with an empty file treated as unowned and repaired.
  - **testing** (1): verify concurrency concerns with a concurrent test
    rather than by reading the code — the test written to prove the
    suspected layer safe caught a ~50%-frequency race in the adjacent
    layer.

## 2026-08-21

- 1 entry from adding a self-information tool to a fallback CLI agent
  (2026-08):
  - **llm-integration** (1): hand the agent its own runtime (model name,
    context occupancy, limits) through one read-only tool, rendered from
    the same accounting struct the human UI reads; select fields by
    whether they change model behavior, and register before the agent
    constructor if it caches tool declarations.

## 2026-08-20

- 3 entries from extending a fallback CLI agent (memory, GCS media, UI
  language; 2026-08):
  - **security** (1): agent-writable memory is a persistence vector — an
    injected instruction that survives into every future session; gate the
    write, not the read.
  - **llm-integration** (1): a stale ADC `quota_project_id` 404s every GCS
    call while Vertex keeps working (Vertex carries the project in the URL
    path); pin the intended project via `GOOGLE_CLOUD_QUOTA_PROJECT`.
  - **config-and-io** (1): fix mixed-language UI with one message struct and
    two complete per-language catalogs, enforced by a reflection
    completeness test (plus fmt-verb agreement); resolve POSIX-style once at
    startup and declare the surfaces that stay English.

## 2026-08-19 (2)

- 1 entry from writing and then running a monthly drill runbook for a
  fallback CLI agent (2026-08):
  - **testing** (1): a runbook is unfinished until it has been run once —
    its first run rewrote three of its seven steps, each of which read
    correctly and verified nothing. Three shapes to suspect: a question
    answerable without traversing the path under test, a check that depends
    on the subject's cooperation, and a check whose result varies between
    runs. Pin state-dependent defaults at the top, keep the verdict binary,
    and include one real task done with the tool alone.

## 2026-08-19

- 5 entries from adding session resume and context compaction to a CLI coding
  agent (2026-08):
  - **llm-integration** (4): Gemini thought signatures measurably replay across
    processes, which makes verbatim replay a working basis for session resume
    under the same model — and makes refusing a different model the honest
    design, since stripping signatures is a 400. Persisting conversation history
    for resume belongs in one log, not a log plus a parallel transcript, which
    forces that log's conversation records to be lossless; clipping them for
    readability produces a resumed session that has forgotten half of a file it
    read, with nothing to announce the gap. A history-compaction summariser is
    summarising untrusted data: no tools, nonce-isolated input, the summary
    quoted as data on the way back in, and every failure path leaving the history
    untouched.
  - **testing** (1): a feature can pass every unit test and never fire once in
    production — unit tests supply the gating condition directly, so they never
    check that it arises. Swing the threshold to an extreme in a real run and
    watch it fire; and apply the invariant to the case the feature exists for,
    because a safety-motivated rule can exclude it without looking wrong.

## 2026-08-18

- 1 entry from adding percent and a burn-rate projection to a menu-bar budget
  display (2026-08):
  - **testing** (1): unit tests over pure functions cannot see whether a string
    fits its real width, and driving the live app with synthetic events is too
    leaky to use for every layout change. A SwiftPM executable target is
    importable from its test target, so the view can be laid out in an
    `NSHostingView` at the production width and cached to a PNG — same layout
    engine, same fonts, nothing on the user's screen. Render one image per
    branch, because what breaks is the branch with the longest string.

## 2026-08-17

- 3 entries from building a menu-bar NVMe health monitor (2026-08):
  - **macos-gui** (3): `isTemplate` is honoured for `NSStatusItem.button.image`
    and ignored for an image embedded in an attributed string, so a symbol meant
    to follow the menu bar's colour was drawn in the app's `labelColor` and read
    as grey. An SF Symbol name that does not exist returns nil and degrades the
    status item to a fallback glyph in silence, so every name a renderer can emit
    is asserted to resolve — which needs a test target for the executable, not
    just the core. And sizes measured against the content of the day broke the
    layout three times as sections were added: declare floors and ideals, define
    a shared constant when two places must agree, and stop reserving space for
    text the caller already shows.

## 2026-08-16

- 2 entries from diagnosing whether SMART data can be read from a USB-attached
  external SSD on macOS (2026-08):
  - **testing** (2): an auto-enumeration mode (`--scan`) listed neither drive
    under investigation and returned one unrelated empty drive caddy instead,
    whose "no media" error was then reported as evidence for a constraint it
    said nothing about — the conclusion was independently correct, which is
    exactly why the faulty evidence never surfaced. And: a position in the OS
    device tree was used to infer which physical port a drive occupied, and was
    wrong, because USB traffic from a Thunderbolt port surfaces under the same
    SoC USB controller. Covers reconciling enumerator output by independent
    identifier, calibrating layout against a device of known location, and
    reading one plane's "no device connected" as signal rather than absence.

## 2026-08-15

- 1 entry from a menu-bar status watcher whose panel started looking dark on
  macOS 26 (2026-08):
  - **macos-gui** (1): a status item click does not activate an accessory app,
    so an `NSPopover` that is only shown never becomes key and macOS draws its
    material in the inactive state. Liquid Glass made that inactive rendering
    read as a dark, dimmed sheet, so unchanged code was observed as a
    regression. `makeKey()` right after `show(relativeTo:)` fixes it and is
    pixel-identical to activating the app. Includes the measurement method —
    and why a window-only `screencapture -l` cannot judge a translucent panel.

## 2026-08-10

- 2 entries from building a threat-intel lookup CLI + MCP server against a live API (2026-08):
  - **mcp-server-design** (1): a `limit` that caps the record list does not bound
    the response. Aggregates and reference lists are computed over the whole
    result set, so they grow with the input's popularity — `limit: 3` still
    produced 162 KB and the client refused it. Budget the whole response, trim
    the ranked tail, and account for every value dropped.
  - **testing** (1): a lookup that folds a *failed* source into an empty result
    set reports "not found" for "could not ask". Caught only in a live run — one
    endpoint returned 429 while another returned zero, and the tool printed a
    clean verdict and exited 0. Mock tests cannot reach it, because the failure
    exists only when one source fails and another succeeds. A negative answer is
    the one nobody double-checks.

## 2026-08-09

- 1 entry from finding three repositories whose READMEs called shipped tools
  unreleased (2026-08):
  - **release-engineering** (1): a status written at scaffold time is **not
    updated by releasing**. One README had shipped four times, carried a Homebrew
    formula, and printed that `brew install` two lines under its own
    "not released yet" banner. State status through the presence of install
    instructions, not in prose; if you must write it, put it only where the
    release procedure already goes. Mechanically detectable.

- 1 entry, plus a correction to yesterday's, from following up the escape hatch
  that yesterday's entry recommended (local transcription tool, 2026-08):
  - **llm-integration** (1): whisper.cpp's **grammar-constrained decoding is not
    a vocabulary hint**. Its penalty only subtracts from tokens the grammar
    *rejects* — nothing lifts what it allows — so a permissive grammar carrying
    the wanted name gives output byte-identical to no grammar at all. A grammar
    tight enough to bite collapses the transcript and still never emits the name.
    Fix proper nouns after transcription, and record that you did.
  - **Correction**: the initial-prompt entry pointed at `grammar_rules` as "the
    mechanism" for constraining vocabulary. That was written from the API surface
    rather than measurement — the same failure the entry itself warns about — and
    is now corrected in both languages.
- 1 entry, plus a counter-example on an existing one, from evaluating a
  preprocessing step that an already-linked runtime exposed for free (local
  transcription tool, 2026-08):
  - **development-process** (1): an unused feature of an already-linked runtime
    looks free. Check the **model licence before the technical evaluation** —
    done the other way round you discard something you have proven works — and
    measure **per target**, because "it helped" hides "it did nothing for the
    thing we wanted".
  - **llm-integration**: the model-licence entry warned against classifying too
    conservatively. Added the case pointing the other way — two models, MIT code,
    **nothing at all said about the weights**. Undeclared is not a licence.

- 1 entry from a free-space budget check that refused every extraction onto a
  file server (ZIP utility, 2026-08):
  - **config-and-io** (1): `volumeAvailableCapacityForImportantUsage` answers
    only for local APFS volumes and returns **0, not nil**, on network mounts
    (SMB/NFS) — a space check that takes it at face value reads "0 KB free"
    against a server with terabytes available. Accept the key only when
    positive, fall back to the statfs-backed `volumeAvailableCapacity`, and
    keep the refusal for genuinely full disks (statfs reports ~0 there too).

## 2026-08-08

- 1 entry from a tactics document whose escalation ladder had been outgrown by
  the fleet it ranks:
  - **development-process** (1): a ranking document must have its **endpoints**
    re-derived whenever the group it ranks grows, not just its membership. An
    MCP tactics book ranked servers by how observable a query is and named
    "the target sees a visit from urlscan.io" the ceiling; a browser
    automation server shipped afterwards contacts the target from our own IP,
    strictly above it. Every existing row was still correct — the false part
    was the top, which reads as "nothing is worse than this", and the omitted
    rung is the one taken without deliberation. Two corollaries: scope such a
    document by **capability, not purpose** (the browser server belongs in an
    OSINT book because it *can* touch the target), and prefer "most X do Y;
    exceptions are A, B, C" to "every X does Y" — the same review found a
    blanket "every server ships `get_usage`" against three that ship none.

- 3 entries from a menu-bar app whose panel knew its state and never said it:
  - **macos-gui** (2): a framework error type's full case table has to be
    measured before any error UI is designed — `TranslationError` returns
    `"Unable to Translate"` for seven of its eight cases and bridges every one
    to `NSError` code 1, so a shipped error line rendered an unsupported
    language pair, an internal fault and a missing model identically, under a
    hardcoded guess that was wrong in most of them; and a state in which the
    app *deliberately* does nothing (IME composing, input too short to
    identify, debounce armed) must still be nameable in the UI, which a
    `Bool` cannot do — five such correct decisions had accumulated, all
    silent, and the compound effect reads as a hang.
  - **testing** (1): an LSUIElement menu-bar app can be driven for E2E with
    `CGEvent` + `CGWindowList` + `screencapture -l <windowid>` where
    AppleScript reaches neither the Carbon hotkey nor the status item — with
    the caveat that missed synthetic keystrokes land in the user's frontmost
    application, so it photographs states reliably and drives text input
    unreliably.

## 2026-08-03

- 1 entry from nine ADRs that had to move out of an organization log:
  - **development-process** (1): which log an ADR belongs in is decided by
    what the record binds — and the question has to be forced at writing time
    by a mandatory `Binds` header field, because format and placement are
    learned by imitating existing records, an unstated alternative never
    beats a documented default, and prose criteria mis-sorted hybrid
    retire-and-design records twice.

- 2 entries from measuring a platform constraint instead of working around it:
  - **macos-gui** (1): a notification posted with `trigger: nil` is presented
    by the posting process and withdrawn when it exits — which is why apps
    linger after finishing. One scheduled with a
    `UNTimeIntervalNotificationTrigger` belongs to `notificationd` and
    outlives the process: measured, the banner was still on screen at t=5.0 s
    with the app gone since t=0.57 s. Removes the wind-down that the earlier
    deferred-`terminate` entry exists to make safe.
  - **macos-gui** (1): a Finder multi-selection arrives as one open event, and
    macOS replaces each banner with the next from the same app, so reporting
    per item leaves only the last one readable. One request means one progress
    bar, one question, one report, one reveal — plus the rules for partial
    failure and truncated lists.

- 1 entry from a timer that outlived the state it was scheduled for:
  - **macos-gui** (1): a process kept alive after "finishing" (to let a
    notification banner play out) still receives open events, so an
    uncancellable deferred `terminate` kills whatever arrived in the
    meantime — a measured case truncated a 700 MB extraction to 543 MB with
    no error, and killed a password prompt mid-keystroke. Covers the two
    requirements (cancellable handle, re-decision at fire time), why the
    rule belongs in a pure function, and the reverse check that the app
    still quits at all.

- 1 entry from two keyboard shortcuts that were never wired in a shipped app:
  - **macos-gui** (1): standard editing shortcuts (⌘X/⌘C/⌘V/⌘A/⌘Z) and ⌘W
    reach the first responder only through main-menu key equivalents, so a
    hand-built menu without an Edit menu makes ⌘V in a text field do nothing,
    with no code to breakpoint. Includes the reason the mistake survives
    review — the menu bar draws the top-level item's own title, and the app
    and Window menus are special-cased into appearing without one.

- 1 entry from a launch crash that reached two shipped macOS apps:
  - **macos-gui** (1): never use SwiftPM's `Bundle.module` inside an `.app` —
    it looks beside the bundle root, not in `Contents/Resources`, and falls
    back to a compile-time absolute `.build` path, so it resolves only on the
    machine that built it. Includes the release-verification step that
    reproduces a foreign machine.

- 15 entries from building a menu-bar sensor-monitoring app over a metered
  third-party API:
  - **macos-gui** (7): MenuBarExtra pushing a height onto its content; ForEach id
    uniqueness across a whole List; timers needing the `.common` run-loop modes;
    elapsed-time labels needing a TimelineView; not disabling a control on an
    ambiguous status; asking for OS permission at the moment of intent; changes
    in a second ObservableObject not reaching views that do not observe it.
  - **development-process** (2): building the budget into the design when the
    API is metered and exhaustion looks like an auth failure; preventing
    duplicate workers with a conditional no-op rather than a protocol.
  - **testing** (2): green tests proving nothing when the expectation itself is
    wrong; verifying a GUI on the assumption that what you can see and what runs
    are independent.
  - **release-engineering** (2): payload size giving away a silently skipped
    bundling step; pinning the version string when building something to bundle.
  - **config-and-io** (2): searching both config conventions on macOS;
    long-format storage making re-import idempotent.
  - **security** (1): putting the restraint in the client when the credential is
    more powerful than the use.

## 2026-08-02

- Initial compilation (ADR-015): 13 themed documents in Japanese and English,
  compiled from ~100 engineering-knowledge memories accumulated across
  nlink-jp projects.
