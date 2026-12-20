# MCP Server Design

Lessons from implementing MCP (Model Context Protocol) stdio servers in Go, and
from designing tools called by LLM agents in general. Each entry follows
**symptom → why → how to apply**.

---

## Protocol & transport

### MCP's cancellation notification may be ignored by the receiver — killing the child process is still the only reliable stop

**Symptom:** User report: "aborting the chat doesn't work while an MCP call is in
flight." Investigated how to interrupt an in-flight tool call. The original
record asserted that "the MCP 2024-11-05 spec has no client→server cancel
notification" — **that was wrong** (corrected 2026-09). The spec has defined
`notifications/cancelled` (`requestId`, `reason`) since its first published
version, 2024-11-05.

**Why:** The error came from not consulting the primary source (the schema or the
relevant chapter) and inferring the protocol's absence from a code comment in the
in-house stdio client ("the only way to unblock a blocked Scan is Stop()"). An
implementation's circumstances are not evidence about the specification. The
conclusion nevertheless stands: per the spec, a receiver **MAY ignore** the
notification when the request "cannot be cancelled", and the in-house stdio
skeleton, like most third-party servers, discards it. Design as if a dispatched
tool call runs to upstream completion.

**How to apply:**
- The reliable client-side way to "stop waiting" is **killing the child process
  and closing stdin to unblock the Scan** (kill-and-respawn). Sending
  `notifications/cancelled` before the kill is fine, but never expect the send
  alone to stop anything. A send followed at once by SIGKILL gives even a
  cooperating server no time to act, and the spec defines no acknowledgement
  to wait for — sending it usefully means a grace period before the kill,
  which is a return delay on every timeout (2026-09: the agent runtime chose
  not to send it). A context-aware wrapper is `goroutine +
  select(ctx.Done, result)` with Stop()-kill on cancel.
- After killing, the client owns re-spawning **that server only**, asynchronously
  (restarting all servers drags in unrelated ones).
- Upstream side effects (external HTTP / DB / billing) don't stop on kill — the
  server completes and the client discards the result. For long-running,
  metered tools keep the call's own caps small and document the expectation.
- If a server ignores the notification, say so in its comments as "received and
  ignored", not "absent from the spec".

### Proxies must never leave a client request unanswered

**Symptom:** A proxy logged upstream-forwarding failures (expired OAuth token)
without responding to the client, which hung for 15 seconds and surfaced an
inexplicable `read response: EOF`.

**Why:** Other failure paths (tool not found, etc.) returned JSON-RPC errors, but
the upstream-forwarding-failure path was missing a response. Asymmetric failure
paths always leak.

**How to apply:**
- Invariant: "any request whose routing returned an error gets a JSON-RPC error
  response." At the central dispatch point, if `msg.IsRequest()` (has an id),
  write an error response. Notifications (no id) can only be logged.
- Put an actionable reason in `err.Error()`
  (`access token expired ... run --login again`) so clients can surface it as-is.
- Watch for double responses: handlers either write a response or return an
  error, never both. The central catch only handles errors that propagated
  unanswered.
- If the timeout path already converts to error responses, align the
  send/connect failure paths the same way (leave no asymmetry).

### Surface child-process exit status, not pipe symptoms

**Symptom:** A child process (MCP server) was being SIGKILLed by macOS, but the
error surfaced only as `initialize: read response: EOF`, making an environment
problem look like a code bug and costing significant diagnosis time.

**How to apply:**
- On failure, include `cmd.Wait()`'s result (`signal: killed` /
  `exit status N`) in the error. For SIGKILL, add a remediation hint ("if under a
  quarantine/synced path, macOS may be killing it") for one-shot triage.
- **os/exec pitfall**: `cmd.Wait()` must not race the `StdoutPipe`/`StderrPipe`
  reads. Call Wait **once, from the goroutine that owns the pipe reads, after
  the read loop ends at EOF**. A separate Wait-watcher goroutine hits exactly
  this race.
- Concrete shape: the stderr-drain goroutine, after Scan ends (= process exit),
  runs `exitErr = cmd.Wait(); close(exited)`. Failure paths wait briefly on
  `exited` and wrap exitErr **only for closed-pipe-class errors**; failures while
  the process is alive (upstream JSON-RPC errors) must not wait. Stop() only
  kills (no Wait) to avoid double-Wait.

### stdio servers embedding native libraries must isolate stdout at the fd level

**Symptom:** A statically linked native library (C/CGO) printf'd a progress bar
**to fd 1** during model load, corrupting the JSON-RPC stream. On a TTY the
`\r`-updating line is invisible; only in a pipe (= MCP) do the raw bytes remain.
Unit tests with a stub build never reproduced it; a real-engine E2E finally did.

**Core lesson:** "not visible on the console ≠ not written to stdout." Always
verify with `1>file 2>file` stream separation.

**How to apply (two layers):**
- **① Plug the source**: for libraries that "draw to stdout when no callback is
  registered", always register a callback — even a no-op.
- **② fd-level isolation (defense in depth)**: at startup, dup the real stdout
  into a private handle and repoint fd 1 at stderr; the transport writes only to
  the private handle.

```go
saved, _ := syscall.Dup(int(os.Stdout.Fd()))
syscall.Dup2(int(os.Stderr.Fd()), int(os.Stdout.Fd()))
mcpOut := os.NewFile(uintptr(saved), "mcp-stdout") // transport writes here
```

- Log to `os.Stderr` (after repointing, even `fmt.Println` lands harmlessly on
  stderr).
- Child-process architectures (driving external engines as subprocesses) don't
  have this problem — it's specific to in-process embedding.
- In nlink-jp, mcptool's `serve.GuardStdout` does ② (do not write it yourself). It repoints
  fd 1 itself, so a test that swaps `os.Stdout` inside the same process cannot be used —
  test in a child process.
- Verification requires a dummy-stdio-client E2E against the real engine (see
  testing.md). Contamination shows as blank/non-JSON lines in the response
  stream.

### RFC 9728 metadata coming back does not mean DCR is available

**Symptom:** An upstream MCP server answered 401 with
`WWW-Authenticate: ... resource_metadata=...`, the protected-resource metadata
(RFC 9728) fetched correctly, so a bridge was configured to "discover the
endpoints and register a client automatically" — and the login never completed.

**Why:** Discovery is two independent stages. The first (RFC 9728 → identify the
authorization server → fetch its RFC 8414 metadata) can succeed while the
second, dynamic client registration (RFC 7591), cannot happen at all: it only
works when that metadata carries a `registration_endpoint`. Large providers
routinely omit it, leaving no option but registering an OAuth client by hand.
The trap is that metadata coming back *looks* like proof the automatic route
will work.

**How to apply:**
- Before trying automatic discovery, **fetch the metadata and check whether
  `registration_endpoint` is present**. If it is absent, only the pre-registered
  route (client_id / client_secret / fixed redirect URI) exists. One curl
  settles it, faster than inferring it from a failed login.
- When the authorization server's issuer has a path, RFC 8414 inserts the
  well-known segment *before* that path (issuer `https://host/login/oauth` →
  `https://host/.well-known/oauth-authorization-server/login/oauth`). With this
  provider, appending it to the issuer, OIDC-style, returns 404. Another
  provider serves its document only at the appended location, so try every
  inserted and appended shape (see "Some requirements of the MCP authorization
  specification…" below).
- A provider without `registration_endpoint` may still accept a token an
  existing CLI already holds, or a personal access token. A route that obtains
  the token from an external command avoids registering an OAuth app entirely.
- An implementation that reports a discovery failure as merely "not logged in"
  hides the cause. Say **which stage failed**.

### A provider listed as "the same shape" gets its public side measured, account or not

**Symptom:** A bridge that relays OAuth named three target providers. One had
been connected to and verified; the other two rested on the inference that
they "require a pre-registered client too, so they are the same shape". Months
later a user reported that the third did not connect. It differed in four
ways: a constraint on the redirect URI's host name, where the authorization
server's metadata lives, how the client is registered, and where the scopes
come from. One of the four was not even in the report, and a `curl` of the
public metadata was all it took to see it.

**Why:** "It cannot be connected to and checked" had been treated as "nothing
can be checked". Without an account or a tenant, the public side is still
anyone's to read: the authorization server's metadata, the provider's
documentation on redirect URIs, the answer to an unauthenticated request, the
answer to an authorization request carrying a made-up client ID.

**How to apply:**
- Before naming a provider as a target, measure its public side: which
  well-known location holds the metadata, whether there is a registration
  endpoint, what the scope list contains, whether PKCE support is advertised.
- Write what was measured and what was not as two separate things. Do not
  write "the same shape".
- If the release goes out without an account, make a failure **diagnosable
  from the output a user pastes**: print what discovery decided (the
  authorization server, the scopes) with where each came from, and say in the
  guide what to send back.
- A local stand-in server that names the real authorization server verifies
  the metadata fetch and the shape of the authorization request against the
  real thing. Record the URL instead of opening a browser, then fetch it and
  read the provider's answer.
- When a user's run comes back, do not stop at "it worked". Pin the observed
  responses in a test, and sort the design's rules one by one into "acted" and
  "had no occasion to act". Here the released version connected in the user's
  tenant at the first attempt. Yet the stand-in built from published documents
  differed from the real server in three places: which authorization server
  entry point is named, where the metadata lives, and what the scope list
  holds. The real server already lists the scope a refresh token needs, so the
  rule that adds it never acted. The report of success is no evidence that
  that rule is right.

### Some requirements of the MCP authorization specification stop a real authorization server

**Symptom:** Writing a client to the MCP authorization specification
(2025-11-25) would have stopped it from connecting to a major authorization
server (Microsoft Entra ID), on three requirements.

- **Always send the `resource` parameter (RFC 8707).** That provider's v2
  endpoints are reported to refuse it together with `scope`.
- **Refuse to proceed when the authorization server lacks
  `code_challenge_methods_supported`.** That provider's public metadata has no
  such field. It accepts PKCE all the same.
- **Check the metadata's `issuer`.** The common endpoint's metadata returns an
  `issuer` holding the unsubstituted text `{tenantid}`.

The other way round, one point connects only when the specification is
followed. For an issuer with a path, the authorization server's metadata is
tried at three locations in order (`oauth-authorization-server` inserted
before the path, `openid-configuration` inserted before it,
`openid-configuration` appended after it). That provider serves its document
only at the third and answers 404 at the first two. Another major provider
serves only the first.

**Why:** The specification is new and the authorization servers are older.
Each server behaves as its own documentation says; neither side is "wrong".

**How to apply:**
- Before implementing a MUST, check against the target authorization server's
  public metadata that the MUST can hold there.
- List the requirements you decide not to meet, with the reason, in the
  decision record. "Fixing it toward the specification" later stops a server
  that was working. Shape the test fixture after the measured metadata,
  including the fields that are **absent**.
- Choose scopes in the specification's order (the `scope` in the 401 response,
  then `scopes_supported` in the server's own metadata). For an OpenID
  provider the authorization server's list is `openid profile email
  offline_access` and holds no API scopes. Where a refresh token needs
  `offline_access`, add it when the authorization server lists it.
- Do not display the metadata's `issuer` field. Display the URL the server
  named.

### A `localhost` redirect URI is listened for on both loopback addresses — with one held by another process the browser shows no connection error

**Symptom:** A CLI receiving its OAuth callback at
`http://localhost:<port>/callback` listened on `127.0.0.1` only. With another
process holding the same port on `::1`, the browser (measured with a
Chromium-based one) resolved `localhost` to `::1` and **connected to that
process**. There was no connection error, and the CLI went on waiting with
nothing received. Replacing `localhost` with `127.0.0.1` in the address bar
reached it.

**Why:** Which address `localhost` means is the browser's decision, not the
CLI's. Listening on one leaves the other free, or someone else's. An
authorization code that reaches another process cannot be exchanged without
the PKCE verifier, so what happens is not a leak but a wait with no
explanation.

**How to apply:**
- For a `localhost` redirect URI, listen on both `127.0.0.1` and `::1`. For an
  IP literal, listen on that one address.
- When `::1` cannot be listened on, tell the causes apart. If `[::1]:0` fails
  too, the machine has no IPv6 loopback (and `localhost` does not resolve to
  it either): say nothing. If `[::1]:0` works, the port is in use elsewhere:
  only then print one line with what to do.
- Do not word that line "if you see a connection error". What appears is
  another page, or nothing. Write "if the completion page does not appear",
  and measure the premise with a real browser.
- Some providers' admin consoles refuse `http://127.0.0.1` and allow only
  `http://localhost`. Make the host name of the redirect URI a setting, like
  the port and the scheme.

### After adding a check to discovery, apply it where a value stored by an earlier version is read

**Symptom:** A URL obtained through OAuth discovery was to be used "only if it
is `https`", and the check went into the discovery path. The independent
review before the release found one path that never met it: the discovery
result an earlier version had stored. That version stored without checking,
so with an `http` token endpoint on file for an `https` server, a session
sent the refresh token and the client secret there.

**Why:** The check was placed where the value comes in. A stored value has
passed only the checks of the version that stored it. To the new version an
old stored result is input that has not been checked.

**How to apply:**
- After adding a check at the entrance, find every place the same value is
  **read from storage**, and apply the same check.
- Do not quietly use a stored result that fails; stop, naming the operation
  that rebuilds it (log in again).
- Test by writing the earlier version's stored form by hand, and asserting
  that it is not used and that no request goes out.
- Record in the stored result what it is for (the server URL it was discovered
  for). Looked up by name alone, an old result is reused after the configured
  URL changes.

### When the first request gets no answer, stop there and say "unreachable"

**Symptom:** When its first request to the server failed, discovery tried the
other locations on the same host in turn, and ended with "could not find the
authorization server; if the server publishes no metadata, write the URLs in
the configuration", followed by the places tried. Reading the actual output
for a server that was merely unreachable, it showed the same connection error
five times and advised rewriting the configuration. The configuration was
correct.

**Why:** "The answer was not the expected one" and "there was no answer" were
the same failure, both moving on to the next candidate. In the second case the
remaining candidates are on the same host and only repeat the failure. The
heading was written for the first.

**How to apply:**
- At the entrance to discovery, separate whether there was an answer. If not,
  end there and say "unreachable", once.
- A redirect that was not followed counts as an answer. The server did reply.
- Tests do not find this kind of misdirection (the branch is taken, the
  substring matches). Cause the failure and read the terminal.

### An unauthenticated discovery probe sends an ordinary client's opening, built by the shared part — a one-shot Conn returns one error for every outcome, and you close it yourself

**Symptom:** OAuth discovery starts from the 401 and `WWW-Authenticate` an unauthenticated request gets. An
in-house HTTP relay probed with a hand-written `initialize` (empty `params`, so not even a valid `initialize`).
That broke an organization rule (only the shared module writes a handshake). To replace it, on 2026-11-27, from
macOS, four registered upstreams (GitHub's hosted MCP, Slack's MCP, the Obsidian MCP plugin, a KVM device's
built-in server) were sent, unauthenticated: today's body, a `ping` without headers, a body-less POST, a GET,
and the opening the shared module's `client.Open` builds (`server/discover` with its headers). Every POST got
401 whatever its body, and on GitHub and Slack the `WWW-Authenticate` value was byte-for-byte the same for all
five. Only the GET differed: Obsidian answered 405 before authenticating.

The replacement runs `client.Open` over a `Conn` that POSTs once and reads the first answer's 401. Building it
hit two traps (read in the module's source, confirmed by mutation tests):

- If `Conn.Send` returns the transport error as it is, and that error is a deadline (`http.Client`'s timeout
  satisfies `errors.Is(err, context.DeadlineExceeded)`), `client.Open` reads it as "no answer", falls back to
  the legacy `initialize`, and sends a second request.
- On failure `client.Open` returns no `Client` to close. Unless the `Conn` is closed, its read and answer
  goroutines stay behind after every probe (5 grew to 45 over 20 probes).

**Why:** All four authenticate before reading the body, so the probe's content does not change the answer.
Following the MCP authorization specification's flow — the client sends its ordinary request without a token
and gets 401 — is then the right form: it is the only one that also gives a correct request to a modern server
that checks before reading the body. But a part that builds the opening is made to fall back to another era
when it gets no answer, not to make one shot; used as a probe, its fallback collides with the rule that the
probe is one request.

**How to apply:**
- Do not hand-write the probe's body. Send, without a credential, what an ordinary client sends first (what the
  organization's shared part builds). A GET or a body-less POST does not get 401 from a server that routes on
  the method or the body before authenticating.
- When a one-shot `Conn` drives the opening part, `Send` returns the same single sentinel error for every
  outcome (an answer, a transport failure) and keeps the outcome inside the `Conn` for the caller to read. A
  later `Send` is refused without a request.
- When the opening part returns nothing on failure, the caller closes the `Conn` with `defer`. `Recv` waits
  until the close and then returns the end at once (also when the close came first).
- Run the whole part under a context with the probe's bound too. Test with an HTTP timeout shorter than the
  probe's, which takes the fallback path, and check that removing the sentinel and removing the refusal each
  make a test fail.
- An upstream that has not been measured (a server that authorizes per method, say) may answer instead of
  returning 401. Discovery then goes on to the well-known locations, as for any answer without a challenge,
  so check on the upstreams on record that RFC 9728's path-inserted location is the URL their challenge names.

### A synchronous write to a child's stdin is unbounded — outside the deadline, one wedged peer stalls everything

**Symptom:** A stdio client wrote the request, then started a deadline and waited for the
response. When the peer stops reading its stdin the pipe fills and `Write` never returns. The
deadline is created **after** the write, so nothing supervises that wait — and the write lock is
held across it, so every other call to that server parks behind it. The timeout branch that
kills the child is unreachable from all of them, so it never recovers.

**Why:** There was a test for "the server receives a request and does not answer". That never
exercises the write at all: it begins after the request has landed.

**How to apply:** Create the deadline **before** the write, covering both halves. On expiry kill
the child — closing the read end returns the parked `Write` with EPIPE and releases the lock.
Put the fix in the **send function**, not the caller: every sender has the same hole, and a
reply written from the read loop has no call to inherit a deadline from. Test with a server that
stops reading stdin, and with a second caller waiting on the lock.

### A handshake-era `initialize` does not echo the requested version back — the versions a server names follow from the requirements it meets

**Symptom:** Twelve in-house stdio servers returned the `protocolVersion` of `initialize`
without checking it. Measured in 2026-11: asked for a revision they do not speak (2026-07-28,
the revision that removes the initialization handshake altogether), they answered that they
spoke it, and went on speaking the handshake-based protocol. Four of the existing tests asserted
this echo as correct behaviour.

**Why:** The lifecycle chapter of the earlier revisions (2024-11-05 to 2025-11-25, read in the
primary source) says a server answers with the requested version when it supports it, and
otherwise with another version it supports (preferably the latest). Echoing is the same as
claiming every version. A client decides how to behave from the version it gets back, so a false
claim turns straight into a mismatch. The tests had been written from the implementation, so
they locked the mistake in.

**How to apply:**
- Keep the list of supported versions in code. Answer with the requested version when it is on
  the list, and with the newest one on the list otherwise. Empty, unknown and malformed params
  get the newest too.
- Build the list by reading each revision's changelog for **server-side requirements**, and name
  only the revisions the implementation meets. For example, 2025-03-26 makes receiving JSON-RPC
  batches a MUST (removed again in 2025-06-18), so a server that stops on an array cannot name
  it. For a tools-only stdio server, what 2025-11-25 adds is optional or SHOULD (read in the
  changelog).
- When fixing it, suspect the existing tests as well. A test that asserts the wrong behaviour is
  rewritten in the same change, into "asking for a supported version gets that version".
- Make the test table-driven: each supported version, a known unsupported one, an unknown one,
  empty, and malformed params.

### Before preparing for the handshake-free MCP revision, measure which era each client and server is in

**Symptom:** MCP 2026-07-28 removes the `initialize` handshake and sessions, and carries the
version and capabilities in every request's `_meta` instead ("modern" in the specification's
terms). Servers must implement `server/discover`. According to the specification's
compatibility matrix, a client that speaks only the earlier protocol ("legacy") cannot use a
modern-only server, and the reverse also fails. How urgent the migration is depends on which era
the clients and the upstream servers are in, so it was measured on macOS on 2026-11-27.

- Claude Code 2.1.311 (CLI) is dual-era. On stdio it first sends `server/discover` (2026-07-28
  in `_meta`), and on `-32601` falls back to `initialize` (2025-11-25). To a server that answers
  in the modern protocol it sent `tools/list` with `_meta` and no handshake.
- All 26 legacy in-house servers answered `server/discover` at once with `-32601`. A dual-era
  client reads that as a legacy server and falls back, so they keep working for now without a
  change.
- GitHub's hosted MCP server and Obsidian's MCP plugin answered a modern request sent without
  the headers with `-32020` (headers and body disagree). In the specification a modern error is
  the sign that a server understands the modern protocol, and both also answered `initialize`,
  so both were judged dual-era. Slack's official MCP server and the embedded server of a KVM
  device are legacy only.
- The in-house HTTP relays (stdio ⇄ Streamable HTTP) sent neither `MCP-Protocol-Version` nor
  `Mcp-Method`. When an upstream becomes modern-only, those relays break (inferred from the
  specification, not yet measured against a modern-only upstream).

**Why:** Read only through the new changelog, the revision looks like a rewrite of everything.
But with a client that probes with `server/discover` and falls back to the earlier protocol,
legacy servers keep working for now. Where the real risk sits is decided by the other side's
implementation, not by the specification — here it was not the in-house servers but the HTTP
relays, whose upstream changes on its own schedule.

**How to apply:**
- Write a probe server that records every line it receives and answers either as a legacy server
  or as a modern-only one, and have each client start it. With Claude Code,
  `claude -p "<short prompt>" --mcp-config <json> --strict-mcp-config` runs the MCP probe before
  calling the model, even with an expired login. It leaves a session record named after the
  working directory under `~/.claude/projects/`; remove it afterwards.
- To your own servers, send `server/discover`, then `initialize` with an earlier version, then
  `initialize` with the new one, and compare the answers. Call no tools.
- To an upstream HTTP server, send one modern request through your relay. An error in the range
  the specification reserves (`-32020` to `-32099`) means it understands the modern protocol;
  `-32601` or a bare HTTP 400 means legacy.
- Record each verdict with the date and the client's version. Being dual-era is a MAY for
  clients, and the specification does not say how long the fallback will last.

### Answering a peer's requests with one goroutine each lets a flood grow resources without bound — use one writer and a bounded queue, and drop when it is full

**Symptom:** In a dual-era MCP client written as a shared module (2026-11), the read loop answered each request from the server (legacy sampling, ping) by writing from a new goroutine. It did not write from the read loop itself, because a peer that stops reading stdin would then block both directions (the entry above, "a synchronous write to a child's stdin is unbounded"). An independent review drove it with a server that never read stdin and kept sending requests: about 200,000 goroutines and 1 GiB within 1.5 s (measured in a test). Each write had a deadline, but a deadline bounds time, not count.

**Why:** Both defences — not writing from the read loop, and a deadline on every write — guard against one stuck write. The number of requests is input the peer controls.

**How to apply:**
- Answer the peer's requests from one writer goroutine taking them one at a time from a bounded queue (16, say). When the queue is full, drop the answer and log it. Leaving a legacy peer's request unanswered does not break the connection.
- Stop the writer when reading ends (on the channel that marks the connection's end).
- Test with a peer that never reads stdin and keeps sending requests, and watch `runtime.NumGoroutine()`.

### When an answer and the connection's end arrive together, `select` may pick either — look at the answer first

**Symptom:** In the same client, a call waited with `select` on its answer channel, the connection's end (`done`) and its deadline. When a server answered `server/discover` and exited at once, the call sometimes failed with "connection closed" although its answer had arrived. An independent review measured 133 failures in 300 runs with a reproduction that delayed the caller 2 ms after its write.

**Why:** The read loop puts the answer on the channel before it closes `done`. That order holds, but if both are ready when the caller reaches its `select`, Go's `select` picks one at random (language specification). Order is not priority.

**How to apply:**
- In the end branch, take a non-blocking look at the answer channel before reporting the close.
- The deadline branch has the same shape: a write that finished as the deadline came, reported as "not sent" without looking, misleads the caller about whether a retry is safe.
- Reproduce with a fake that answers and exits at once, run hundreds of times.

### A stdio client waits for its answer by id — reading one line and comparing ids fails the call on a single earlier notification

**Symptom:** A desktop agent app's MCP client wrote a request, read one line from the server's stdout, and failed
with "response id mismatch" when its id differed from the one sent. A notification (a JSON-RPC message without an
id) decodes with id 0, so a single server notification arriving before the answer fails the call (2026-11, confirmed
by reading the code; not reproduced against a server that sends notifications). The app was archived without the
fix, and its README records the defect.

**Why:** It was written on the assumption that the line after a request is that request's answer. In MCP a server may
send notifications (progress, logging and others) while it handles a request, and the server's own requests to the
client share the same stream. The next line need not be the answer.

**How to apply:**
- Read with one loop for the connection, not per request, and hand each answer to the waiting call by its id. Route
  notifications (no id) and the server's requests elsewhere (log them, answer them).
- Do not decode the id into a fixed integer: a missing id and id 0 become indistinguishable.
- Give the tests a fake that sends one notification before its answer. A fake that only answers cannot show this
  defect.

### A capped line reader: skip the over-long line when you keep talking, end at the cap when you are about to drop the peer

**Symptom:** An MCP client moved from a hand-written reader (`bufio.Scanner`, a 10 MiB line; it stopped at the cap
and killed the child) to the organization's shared line reader. The shared reader reads an over-long line through to
its newline, discards it and goes on to the next line, so that a server or relay does not end its connection over one
over-long line. The client, though, ends the connection on any over-long line. Against a server writing without a
newline, the reader kept spending CPU discarding and did not see the end until a newline came; the call waited out its
60-second deadline and was reported as a timeout, not as the cap (2026-11, the MCP shared module; found by the
pre-release review of a client's migration).

**Why:** "Read through to the newline" is right only where reading goes on after the failure. Where the failure ends
the connection, reading the rest of the line gains nothing, and when the end is seen depends on a newline the peer
may never write.

**How to apply:**
- Choose what happens past the cap by what the caller does after the failure. If it reads on, skip to the newline. If it
  ends, return the failure at the cap without reading the rest of the line, and keep returning it.
- Bound what the ending reader reads too: the cap, plus 2 bytes of line ending, plus one buffer fill.
- Test with a reader that never ends and never writes a newline. A line far over the cap followed by a newline does not
  catch this defect.
- When replacing a reader, write down the old one's behaviour past the cap as a requirement first. "The cap is the
  same" does not mean what happens past it is.

### With a Client ID Metadata Document the `client_id` is the same at every authorization server — without checking the response's `iss` against an `issuer` that matches how it was named, a forwarded request hands over the code

**Symptom:** Adding Client ID Metadata Documents (CIMD: the client publishes a JSON description of itself at an
`https` URL and uses that URL as its `client_id`) to an MCP OAuth bridge made a mix-up possible that
pre-registration and dynamic registration do not allow. If the user adds a hostile MCP server with the same
document URL, the authorization endpoint of the authorization server that server names (the attacker's) can
forward the request it receives unchanged to the genuine authorization server. The `client_id` is the same, so
the genuine one checks the document and shows its consent screen, and the authorization code comes back to the
client's callback with a matching `state`. The client sends it, with the PKCE verifier, to the attacker's token
endpoint, and the attacker redeems it at the genuine authorization server. This was derived from the
specifications and reproduced in a test with two stand-in authorization servers; it has not been observed
against a real authorization server.

**Why:** With pre-registration or dynamic registration the `client_id` differs per authorization server, so the
genuine one rejects a forwarded request. With CIMD the document URL is the same `client_id` everywhere, and that
distinction is gone. This is why the CIMD draft (draft-ietf-oauth-client-id-metadata-document-03 §7) requires the
authorization server to include `iss` (RFC 9207) in its authorization response.

**How to apply:**
- In a CIMD configuration, require `authorization_response_iss_parameter_supported: true` in the authorization
  server's metadata, and stop before opening a browser without it. If the authorization response has no `iss`,
  or it differs from the expected issuer, send the code nowhere. An error response without `iss` carries no code
  to protect, so report the authorization server's error.
- The issuer compared with `iss` is the metadata's `issuer` after checking that it equals the identifier the
  authorization server was named by (the value in the protected resource metadata's `authorization_servers`;
  RFC 8414 §3.3). Without that check the attacker's metadata can claim the genuine `issuer`.
- These two checks can be limited to the CIMD configuration. Extending the `issuer` match to every configuration
  stops a major authorization server whose `issuer` holds an unreplaced placeholder (the entry "Some requirements
  of the MCP authorization specification stop a real authorization server" in this chapter).
- Write the test with the attacker's authorization endpoint forwarding to the genuine one, and pass it on zero
  requests reaching the attacker's token endpoint.
- A CIMD failure happens on the authorization server's page and never returns to the client (draft §6.1). Before
  opening a browser, have the client fetch and check the document itself under the authorization server's
  conditions (no redirects followed, anything but 200 is a failure).
- If configurations share stored discovery results, check that the existing reuse condition does not pick up the
  new kind of result. Once CIMD results stored a `client_id`, the dynamic-registration configuration reused one
  as "the client registered earlier" and skipped every check above (found in the pre-release verification).

Source: CIMD support in an MCP OAuth bridge (2026-12).

## Error & schema design

### Return tool errors as structured {code, message, details} JSON

**Symptom:** Plain-string errors force LLM clients into string matching, making
prompts and implementations fragile.

**How to apply:**
- Make the text content under `isError: true` structured JSON:
  `code` (stable slug: `"path_not_allowed"` …) / `message` (human-readable) /
  `details` (machine-readable context:
  `{"requested": "bash", "supported": ["python"]}`).
- Go shape (nlink-jp): return nlink-jp/mcptool's `mcptool.Error` (`NewError`, `Errorf`,
  `With`, `WithDetails`; `errors.Is` compares codes). A repository keeps only its code
  constants and copies no error type (organization ADR-031 — 11 copies drifted apart). An
  error with no code and a result that cannot be encoded become `internal_error`, so give
  every failure the caller can fix a code.
- Adding new codes is compatible; **renaming existing codes is a breaking
  change**.

### Clients pre-validate inputSchema.enum — keep server-side validation anyway

**Symptom:** Enum-violating calls never reached the server handler; the client
(Claude Desktop, measured) rejected them as `invalid_enum_value`.

**How to apply:**
- Declare enumerable arguments in `inputSchema.enum` (good UX: rejection without
  a round trip).
- **Also validate server-side** — defense in depth for clients that don't
  validate schemas and for raw JSON-RPC test harnesses.
- Testing the server-side enum path requires bypassing via a dummy JSON-RPC
  harness (real clients never reach it).

### Rich content (images) via a sentinel type + an explicit return tool

**Symptom:** The standard path (marshal handler result → single text block) can't
return images. And "auto-scan the work dir after execution and return new
images" is trap-laden: unintended files get returned, mtime/filename heuristics
are fragile, and response size is unpredictable.

**How to apply:**
- **RawResult sentinel pattern**: introduce a dedicated type
  (`Content []ContentBlock, IsError bool`); the dispatcher checks
  `if raw, ok := out.(RawResult); ok` and passes multiple blocks through.
  Existing tools stay unchanged (backward compatible).
- **Let the LLM name what to return** with a dedicated tool like
  `attach_files(workspace_id, paths)` — controllable, auditable, easy to enforce
  size limits and path-traversal defense (`filepath.Clean` + prefix check).
- Monkey-patching library functions to hook output is too opaque to debug —
  reject that option.

## Designing tools called by LLMs

### Never pass large data through tool arguments (use a work directory)

**Symptom:** Passing document bodies via a `content` parameter broke down on
large files. LLM function-call arguments have practical size limits (hundreds of
KB; smaller for local LLMs). This is **the primary failure mode of tool design**.

**How to apply:**
- Make `filename` + a shared work directory the canonical pattern: an upstream
  tool stages the file; downstream tools reference it by basename.
- **Beware ambiguous parameter names**: with `content`, LLMs confuse "the user's
  message" with "the document body" (observed: the user's request text itself was
  passed in for summarization). Prefer clearly typed names like `filename` and
  state "NOT the user's request text" in the description.
- **Interpret XOR constraints leniently**: treat empty string `""` as "not
  provided" — LLMs often express "unused" as an explicit empty value.
- **Path-traversal defense**: accept basenames only (reject `/` and `..`). LLMs
  generate absolute paths without malice.
- Keep all LLM guidance in the tool description field (wiring specific tools
  into the host's built-in prompt raises coupling). Describe when to choose the
  tool, workflow chains, parameter intent, and exclusivity constraints.
- If a wrapped CLI logs progress to stderr, suppress it (`--quiet`).

### A `limit` that caps one list does not bound the response

**Symptom:** A lookup tool's `limit` argument capped the list of records it
returned, and a call with `limit: 3` still produced a **162 KB result the MCP
client refused outright** — the tool was unusable for exactly the inputs worth
looking at. The record list was 1.5 KB, as asked. The other fields were not
governed by `limit` at all: an aggregate of 1,705 tags (63 KB) and 232
references (32 KB), both derived from the *whole* result set rather than the
part being shown.

**Why:** `limit` naturally attaches to the thing a caller thinks of as "the
results". Aggregates, cross-references and provenance lists are computed over
everything and grow with the popularity of the input, so they are unbounded by
construction. Stub-based tests never see it, because a fixture returns a small
aggregate; the failure needs real data with a long tail.

**How to apply:**
- Budget the **whole response**, not the list the caller named. Ask of every
  field: what makes this small?
- Trim the ranked tail, not an arbitrary slice. An aggregate sorted by
  corroboration loses its least-supported entries first, which is the part a
  reader would discard anyway.
- **Account for every value dropped** — a per-category omitted count plus a
  plain-language note. A silently shortened answer is worse than a refused one,
  because nothing signals that a view is partial.
- Emit the accounting fields **only when something was trimmed**, so their
  presence is itself the signal.
- Make the trim **escapable in place**: a knob that raises the cut (`context_top`,
  `references_top`, `-1` for none) keeps the tail reachable in the same result.
  Do not reach for a file here — see the next entry.
- Put the cap in the **face that has the budget**. A CLI's `--json` feeding a
  pipeline should stay complete; only the tool response needs bounding.

### A server cannot know the model's context window

**Symptom:** Seven file-mediated servers in one fleet had independently grown a
`workspace_root` argument: past a threshold each wrote its result to a
caller-supplied directory and returned the path. The client calling them had no
size cap of its own on tool results, so every server was implementing the
missing guard — seven times, in the seven processes least able to do it.

**Why:** "Too big" is a property of the caller's context window and of the model
behind it, and a server can observe neither. Its threshold is therefore a guess
that is wrong for every client but the one it was tuned against. The escape
hatch costs more than the guess: it makes the server depend on the client owning
a filesystem it can *name*. A client speaking MCP over a transport with no
shared disk cannot read its own result, and a sandboxed client cannot open a
path outside its roots.

**How to apply:**
- **Bounding a response is the caller's job; spilling an oversized one is the
  client's.** Give the caller a knob that bounds the response (`per_page`,
  `limit` + `offset`, a `*_top` cap), make every value reachable through it, and
  then return what was asked for whole and inline.
- Preserve **reachability**, not the file. A file that only ever held what
  `limit` had already fetched reached nothing further; pagination that walks to
  the end replaces it exactly. Check this before removing a file path — if the
  file did reach further, add the paging first.
- Cap on the client side once, where tool results enter the conversation, and
  **save rather than truncate**: hand the model a preview plus a path it can
  open. A built-in tool cap that truncates while MCP results pass through
  unbounded is the worst of both.
- Binary is the one case where a file is intrinsic — audio, video, a rendered
  image. Even there, prefer MCP content blocks when the payload fits the
  transport: a path is useless to a client that cannot read the server's disk.
- Dropping file mediation removes a dependency, not a capability. Say so in the
  CHANGELOG with the migration (a smaller page plus a loop), because the
  argument disappearing from the schema is a breaking change.

### If you return a file, the output root is a per-call argument, not a startup flag

**Symptom:** A browser-automation MCP server wrote screenshots to a workspace
chosen at startup (a temp directory by default) and returned the path. The two
agent runtimes calling it confine their built-in file tools to two roots — the
project and the session work directory — so the image viewer refused the path
that had just come back. The capture succeeded and the result could not be
opened. Small images rode along as an inline image block, so the failure only
ever showed up intermittently, as "the large screenshots are the ones I cannot
open" (2026-09).

**Why:** The output root that works is a per-session value held by the caller, so
writing it into the server's launch line makes it **runtime-specific**. With one
MCP registration file shared by two runtimes, one runtime's variable is unset and
Claude-Code-style `${VAR}` expansion turns it **silently into an empty string** —
the flag is passed and the default is used anyway. More fundamentally, the
information the choice needs — which paths can I read back? — belongs to the
caller, not to whoever wrote the launch line. A file is intrinsic only for binary
payloads (previous entry), and that is exactly where this bites.

**How to apply:**
- The argument has **one name across the fleet: `work_dir`**, and one meaning:
  the absolute path of a directory **the caller can read back**. Not the
  server's structure — the caller's directory (organization ADR-021).
- **Resolve it argument → `_meta["jp.nlink/work_dir"]` → error.** No
  server-owned default sits behind it, and no startup flag either. A default is
  a directory the operator names on behalf of a caller whose confinement they
  cannot see; when it is wrong the call still succeeds and returns a path
  nothing can open — the failure this entry exists for. A runtime that knows
  the value may inject it through `_meta`; the argument still wins.
- **Measure the channels before designing on one.** Across four calling
  runtimes, the per-call argument was the only channel all four could supply:
  `roots/list` is answered by some with the project directory and never with
  the session directory, one runtime declares no roots capability at all,
  another strips the environment, and the server's cwd is the caller's
  directory only for stdio servers spawned per session.
- **Reject unknown fields** (strict decoding). A silently ignored misspelling
  writes to the default location and puts you back at "a path that cannot be
  opened". Rejected by name, the caller fixes it on the spot — and that is how
  a retired spelling should answer too: `work_dir_required` naming the
  replacement, not a shrug.
- **Require an absolute path.** A tool argument is JSON: nothing expands `~`
  and nothing resolves a relative path on the way in, so either one lands the
  file beside the server's working directory without saying so.
- **Require it to exist already, and do not create it.** A directory the server
  creates is a directory the caller did not choose; a typo then succeeds.
- **Validate the argument on the call that supplied it.** Where the write
  happens in a later tool (start recording → stop), staying silent until the
  stop means failing after the frames have already been discarded.
- **A server whose product is *data* takes no work directory at all.** Rows,
  matches, hits: return them in the response, capped by an explicit row limit,
  with the omission counted (`truncated`, `omitted_rows`, the exact total).
  File-ising an oversized result is the runtime's job (previous entry), so the
  argument belongs only to servers whose product is genuinely a file.
- **Replace operator allowlists with a fixed blacklist.** A prefix allowlist
  cannot name "the project": past a hundred repositories the only prefixes that
  cover all of them are their common parent directory and `~`, and `~` admits
  the very files the list exists to keep out. What a server owes is a floor —
  the credential and agent-control places, and any `.env`. Coarse containment
  of the process is the runtime's job, at a different timescale: the sandbox is
  chosen at spawn, `work_dir` arrives per call.
- **Write neither the floor's list nor its comparison yourself — use
  `nlink-jp/pathguard`** (organization ADR-022). The list is one, the same as
  the agent runtimes' sandboxes use; places are compared by identity and by
  names folded the way the disk folds them, and every hop of a chain of links
  is judged. The nine per-server copies all compared strings and let `~/.SSH`
  through, and lacked `~/.kube`, `~/.config/gh`, `~/.netrc` and more from the
  runtimes' list. A server keeps a thin adapter only: reading `_meta`, naming
  its own places, mapping errors onto its error type. The comparison itself is
  in `security.md`, "Compare places by identity, not by name".
- **Judge a file that leaves the machine as a different question.** A read or
  write here (Local) and an upload that leaves (Outbound) have different
  bounds: once a file leaves, "the caller could have read it itself" is no
  bound, and a secret's name (`id_rsa`, `*service-account*.json`) or a path
  through a credential directory's name is refused outside the home and inside
  `work_dir` too.
- **Validating `work_dir` does not validate the directory you write in.**
  `<work_dir>/<workspace_id>` is `~/.config/gh` for `work_dir=~/.config` and
  `workspace_id=gh`, and none of the nine servers looked at it (one mounts that
  directory into a container as `/work`, credentials and all). Judge the
  derived directory at the point of use (pathguard's `CheckBeneath`), and make
  the workspace manager take that check as a **required** constructor argument,
  so a tool added later cannot reach a workspace unjudged.
- **Echo the resolved directory in the result.** The caller sent a spelling; the
  server used a resolved one, and every path it returns is built from that.
- Treat "can the caller open the path I returned?" as **part of the success
  case**. The agent's confinement (project plus session work directory) is a
  given, not a detail the server is entitled to ignore.

### Don't expose internal IDs in tool results

**Symptom:** Including `[Stored as object ID: %s]` in a tool result made the LLM
write redundant links into chat replies (the content was already displayed via a
dedicated UI path).

**How to apply:**
- Include only information the LLM needs for **subsequent tool calls** (IDs used
  by a follow-up tool stay).
- Exclude IDs of content already shown to the user in dedicated UI.
- Convey "display was handled" with minimal status
  ("SUCCESS: ... displayed to the user. Reply briefly.").

### A tool list is context paid for every session — let clients pick a subset at connect time

**Symptom:** An MCP server returning 44 tools answered `tools/list` with roughly
121 KB. Barely a dozen were ever used; the rest were context read on every
session and nothing else.

**Why:** `tools/list` is read in full when a session opens, and the model carries
that whole text as context. At a few hundred bytes of description each, a few
dozen tools become a major part of the prompt. The weight is not proportional to
the count either — it concentrates in the **few tools with long descriptions**.
Measured: narrowing by group (category) from 44 to 38 tools moved 121 KB only to
106 KB, while naming 12 individual tools dropped it to 32 KB. Group-level
selection barely helps.

**How to apply:**
- A server with more than about 20 tools should offer **a way to select a subset
  at connect time** — a request header, a URL path, or a launch flag. The useful
  axes are allowlist, denylist, and read-only.
- Group (category) selection alone is not enough. Always offer **selection by
  individual tool name**.
- Do the narrowing **upstream, at the server**. Discarding tools in a relay or
  client still pays for the transfer, and in a transparent relay it also breaks
  the invariant that messages are never interpreted.
- Decide and document how unknown names behave. An allowlist that fails to start
  on an unknown name while a group selection ignores one silently is an
  asymmetry users cannot discover.
- Name lists stop matching silently when the upstream renames a tool. Document
  them as something to re-check, not to set and forget.

### Enumerate the capability surface before building a control layer

**Symptom:** A requirement — "make the worst operation (deleting a repository)
unreachable" — led to a plan for hiding tools in a relay. Enumerating all 89
upstream tools first showed that **no repository-deletion tool existed**. There
was no branch, tag or release deletion and no force push either; the only
destructive primitive was file deletion.

**Why:** "What the API permits" and "what the MCP server exposes as tools" are
different sets, and the second is usually far narrower. Building a control layer
against a threat imagined from the first leaves a feature with nothing to
protect — and an unused feature is maintenance cost on its own.

**How to apply:**
- Before designing controls, fetch the whole `tools/list` and scan **both names
  and descriptions** for destructive words (delete / remove / destroy / archive /
  transfer). Deletions hide behind names that do not say so (a method argument
  of some `*_write` tool), so the descriptions matter.
- When a permanent limit is required, impose it through the **credential's
  authority, not a denylist of tool names**. A name list is bypassed the moment
  the upstream adds or renames a tool; a credential without the permission
  cannot execute one even after it ships.
- Record the enumeration with its date. Tool inventories change on the
  upstream's schedule, so write "absent as of <date>".
- Before adding a feature to a relay, check whether the upstream already
  provides it. If it does, not implementing is the right answer.

### Put each control in the layer that owns it — the credential decides what can be done, the runtime what may be called, the tool only does it right

**Symptom:** designing an MCP server to operate Cloudflare One (2026-10), an API token with change
permissions was handed over while the tool side piled up mechanisms to hold changes back: a read
instance and a change instance with two tokens, hiding the tools that return third-party text in
change mode, and an in-house plan/apply procedure requiring a matching summary at approval. Each time
the maintainer questioned it — "what does a separate file for the change token buy?", "the same tool
names appear on two servers and the agent has to guess", "isn't that just switching tokens?" — the
explanation of the mechanism's value retreated. It had also been missed that registering both servers
in one session leaves the path from reading a log to changing settings intact. The independent design
review never questioned that premise either, and the project was abandoned once its read features
were done.

**Why:** a permission the credential holds is a permission that can be used. A control inside the tool
is only a promise, in the same process and on the same credential, not to use it — and configuration,
the way the servers are registered, or a bug in the code each get past it. Which tools may be called,
and when to ask a human, is the MCP client's (the agent runtime's) job: the MCP specification
(2025-06-18, Tools) asks clients to let a human deny tool invocations and to prompt for confirmation on
sensitive operations (SHOULD), and requires clients to treat tool annotations as untrusted unless they
come from a trusted server (MUST). A server that blocks calls on its own duplicates what the runtime
already has, and disagrees with the runtime's settings. (The specification also requires servers to
"implement proper access controls" (MUST); for a server running locally on the operator's own
credential, reading that as "the credential's scope" is reasonable — this is inferred.)

**How to apply:**

| Layer | Decides | Where it lives |
|---|---|---|
| Credential | What **can** be done | The permissions of the credential issued. If an operation must not happen, do not grant it |
| Runtime | Which tools **may be called**, and whether a human confirms first | The MCP client's tool permission and approval settings |
| Tool (MCP server) | Doing the job **correctly** within the permissions given | Ordering multi-step changes, consistency checks, detecting and warning about mistakes, reporting results accurately, describing the tools honestly |

- Start the design by writing down what the credential handed to the tool can do. **That is the tool's
  capability.** If an operation must not happen, the README gives the steps to issue a credential
  without that permission.
- Do not build layers in the server whose purpose is "has the permission but may not use it" — hiding
  tools, sealing them behind a mode, splitting instances, an in-house approval procedure. The server's
  part ends at README examples of permission and approval settings for the main runtimes.
- Choosing a subset of tools at connection time (previous entry) is about context cost, not access
  control. Do not justify the two with the same reason.
- If the explanation of a mechanism's value shrinks each time it is questioned, suspect where the control
  is placed and stop. Do not keep it alive with patches.
- Give the independent review "could this control live in the credential or the runtime?" and "does it
  hold under ordinary use (for example, both servers registered in one session)?". A review that only
  checks a mechanism's internal consistency lets this class of mistake through.

### Discarding a type assertion on a required argument turns absence into a destructive default

**Symptom:** A string-replacement tool's batch form read `m["new_string"].(string)` and threw
away the ok. A missing key, `null`, or a number all produced `""`, which the later checks did
not reject — so `{"old_string": "something important"}` executed as a **deletion** of that text.
The single-pair form had the required check; the two forms disagreed.

**Why:** The `required` list in the schema handed to the model does not protect the execution
side. And a zero value is not necessarily a safe default: empty string means delete, false means
"require uniqueness", 0 can mean "unbounded". Where one tool has two parse paths, only one of
them tends to carry the check.

**How to apply:** Check presence and type together for required arguments (in Go, both
`v, ok := m[k]` and `s, ok := v.(string)`). Where a zero value is destructive, distinguish
missing, wrong-typed, and deliberately empty. Then reduce it to **one parse path** — treat the
single form as the batch of one and run it through the same function. Keeping two
implementations in agreement by inspection fails. In an MCP tool, mcptool decodes the
arguments into a typed struct and refuses a missing required one as `missing_argument`, so
this hole does not reach the handler; it remains wherever code reads a map itself (an agent's
own tools, config readers).

### Naming fields one at a time does not close a response budget — give the values with no knob a generic backstop

**Symptom:** An MCP server's response budget was designed as per-part caps with `section`
paging for the parts that had measured large (nearly 400 CPE matches, over 100 references, a
14 KB advisory body). The independent implementation review found five fields with no cap: a
title, a withdrawal reason, a rationale, an array of evidence labels, an embedded piece of
JSON. It also found a clipped remediation text whose note sent the reader "to the vendor's
site for the rest" — nothing here reached the remainder.

**Why:** A per-part cap lands only on the fields the designer thought could grow. Every string
field upstream sends can be written at any length by a third party. An enumeration is a list of
what came to mind; it does not close the class. And the principle that the caller sizes the
response with a knob (the server cannot know the context window) only works where a knob
exists — there is none to turn on a 5,000-character `title`.

**How to apply:**
- Layer 1: for every part that measured large, its own cap + a count of what was left out + a
  `section` / page that reaches all of it. **A note that sends the reader elsewhere for the
  clipped remainder is a defect** — add the section.
- Layer 2: **after** the tool has built its result, walk every string layer 1 does not govern
  by reflection, shorten the ones over a set length (1,000 characters, say) and name the
  fields in a note. Exclude by name what is governed (the text blocks, a page of text the
  caller asked for). A string held directly by a `map[string]any` sits inside an interface and
  cannot be set: take the concrete value out, shorten a copy, store it back — skip this and
  the section results (maps) alone go through untouched.
- Layer 3: a ceiling on the serialized size. Over it, do not cut at an arbitrary byte:
  **withhold the whole result** as a structured error (`response_too_large`: lower the limit,
  or open one section at a time). Put the ceiling well above the largest legitimate result the
  layer-1 caps allow.
- When the default `limit` (the operator's setting) exceeds a tool's ceiling, **clamp** it.
  Refuse only a `limit` the caller sent — otherwise an error comes back about a value nobody
  passed.
- Copy before compacting. If the compact view shares its blocks with the engine's view,
  shortening corrupts the data on the cache path. Assert in a test that the engine's own
  values are left whole.
- **Thin by the measure the ceiling uses.** If the ceiling measures the bytes of indented JSON
  after the layer-2 shortening, the decision to drop rows until the result fits must measure
  the same encoding in the same order. Thinning by compact JSON lets the indentation carry
  the result over the ceiling, and a result that thinning could have delivered
  is withheld whole (lookup CLI+MCP for IP exposure, 2026-10).
- **Never withhold an answer that has been paid for.** Once a call has spent credits, a result
  over the ceiling is thinned, with the dropped rows counted (`omitted.rows`), and always
  returned. A whole-result `response_too_large` there means "pay again and ask for less".

## Contracts with upstream APIs

### Retry safety comes from a resource you named, not from a token whose meaning you assumed

**Symptom:** An MCP server for BigQuery was designed on the assumption that
`jobs.query` with a `requestId` makes one retry idempotent. An independent
review re-read the Discovery document: `requestId` deduplicates **mutating
queries only** (read-only queries are "nullipotent" with respect to data —
not with respect to cost). Lose the response after the request has landed,
and a SELECT runs twice and bills twice.

**Why:** Idempotency-token semantics differ per API, and the phrase "reads
may ignore this token" is easy to misread as "re-running a read is free". A
design that delegates safety to an interpretation of the upstream looks
correct until someone re-reads the document.

**How to apply:**
- Create anything you must not run twice as a **resource the client names**
  (for BigQuery, `jobs.insert` with your own `jobId`). The second attempt
  answers `409 duplicate` and you continue with the resource that exists.
  Choose the name before the first attempt and resend the same one.
- Read the full description of any upstream idempotency token (`requestId`
  and friends) and quote the covered operations and guarantee into the
  design record. "Optional for reads" is not "reads are free to repeat".
- An API that calls itself read-only still has side effects — billing,
  audit trails, rate quotas. Decide retry policy by side effects, not by
  the label.

### When the paging response carries no statistics, read the resource itself

**Symptom:** The same server took bytes billed and slot time from the
`jobs.getQueryResults` (results page) response. That response type has no
`totalBytesBilled`, `totalSlotMs` or `statementType`; once the first answer
came back `jobComplete=false`, the values were gone for good. The unit tests
passed because their script completed on the first response.

**Why:** It is tempting to hang the statistics on the single "run, then
page" flow, but the API returns the resource (the job) and its result pages
as different types. The page type is built light, to carry rows, and some
fields exist only on the resource. A scripted test mirrors the designer's
understanding and cannot detect a field that the type never had.

**How to apply:**
- Verify every field you read **mechanically against the type definition**
  (Discovery / OpenAPI); never from "it should be there".
- Read completion statistics once from the resource (`jobs.get`); use the
  results pages for paging only.
- Fake-server tests must include the script "first response incomplete,
  completion only after polling". Scripts that answer as the designer
  expects cannot reveal a missing field.

### An empty string is not "unset" — omit optional fields

**Symptom:** The job's `jobReference.location` was sent straight from the
config (`""` when unset); BigQuery refused it with `Invalid value for
location:  is not a valid value`. The fake server accepted `""`, so every
unit and integration test passed, and the live test against a real project
was the first to fail.

**Why:** Marshalling a Go struct as-is turns an unset string into a field
that is **present** with the value `""`. To the upstream, absent and empty
differ, and inference (here: the location from the datasets) only runs
when the field is absent.

**How to apply:**
- Put `omitempty` on every field the upstream documents as optional, and
  test that the **key is absent** (not that the value is empty).
- A fake server must not be lenient; since making it refuse everything the
  real one refuses is hard, **always ship an opt-in live test** and run it
  once before release. Fake-only tests are a copy of the designer's
  understanding.

### An upstream that silently ignores: validate every value you send, and do not declare an argument it ignores

**Symptom:** An MCP server wrapping an unauthenticated public API met the same kind of trap
six times from one upstream. An invalid `sort` is not a 400; it answers 200 in default order.
The product match ignores `limit` / `offset` and returns everything. The advisory listing
answers an unknown vendor slug (every natural guess was unknown) with 200 and zero rows, and
drops unknown parameters — a hoped-for full-text `search` among them. Two derived endpoints do
not check that the parent resource exists and answer 200 with an empty body for any ID at all.
And the product match's `vendor` is not a filter: a vendor that matches nothing still gets
every product of that name back (marked).

**Why:** To the caller, an ignored argument looks like "the answer I asked for". A misspelt
`kev_only` makes an unfiltered list read as the filtered one. Since upstream will not refuse,
the only party that can is you. Found and plugged one at a time, this goes on to the sixth;
close it as a kind.

**How to apply:**
- **Validate every value before sending it.** Hold enums as closed sets and check ranges
  yourself. Never skip validation on the assumption that upstream returns a 400.
- **Do not declare in a tool's schema an argument upstream ignores.** Undeclared, it is
  refused by name by strict decoding — the wall you already have. A `query` that looks like it
  searches and does nothing is the worst shape there is.
- If upstream ignores paging, take the whole list and page locally, and say so in the result.
  If there is a separate truncation signal (`capped` and the like), let that alone mean
  "incomplete".
- Pin the traps the design rests on in the live e2e suite. On the day upstream fixes one, do
  not fail: log "fixed — update this record" and pass, because your own validation stays
  harmless. Fail when a trap gets **worse** (the marker disappeared, for instance).
- Before wrapping a new endpoint, measure three things: an invalid value, an unknown
  parameter, a parent ID that does not exist. The documentation may say they are refused; the
  measurement decides.

### A key the upstream accepts silently: confirm it takes effect from the account's counter, not from a response

**Symptom:** An IP-intelligence API answered an invalid key — in the URL or in the POST body —
with 200 and a normal-looking result, as it answers an unregistered caller (2026-11, a lookup
tool layering two such APIs). Nothing in a response said whether the key was read. The
documentation showed the key in the URL; sending it in the body seemed equivalent and kept it
out of logs. It was not: the dashboard's daily query counter, which updated about an hour
late, counted only the queries with the key in the URL. Every body-key query had run on the
anonymous tier (lower quota, shared CDN cache).

**Why:** When an invalid key and a valid one produce the same answer, "it works" proves
nothing about the key, and a placement that looks safer can silently drop it. A tool built on
that would run anonymously forever and only fail when the anonymous quota ran out.

**How to apply:**
- Before choosing where a key goes, send a deliberately invalid key in each candidate place.
  If none is refused, the response cannot tell you; find a counter the account exposes
  (a usage or stats API, the dashboard) and watch which queries it counts.
- Expect the counter to lag; send a few marked queries, then read it again an hour later
  rather than concluding "not counted" after minutes.
- Once the placement is known, pin it in the client's comments and tests with the date. If
  the key must go in the URL, every error path strips the URL (Go's `url.Error` quotes it) and
  the client refuses redirects — see the security entries on both.

### Upstream's "no data" arrives in the shape of a positive — let neither a negative nor a positive be mistaken

**Symptom:** An exposure-footprint API answered a CVE it does not track with `exposed_hosts: 0`
and Go's zero time (`0001-01-01T00:00:00Z`). Relayed as is, that reads "zero hosts are
exposed". A related-CVEs API answered an ID it had never heard of with the same three empty
lists as "no relatives". The trap ran the other way too: a product match with a vendor
returned 41 rows of that product name although the vendor matched nothing, under a headline
that read as "41 CVEs apply to that vendor's product".

**Why:** Upstream's serializer fills "nothing" with zero values and "could not narrow" with
everything. Both are well-formed answers with status 200. The model or person reading them has
nothing to doubt them with.

**How to apply:**
- **Convert** each "no data" shape into a different shape in your own projection:
  `tracked: false` (and no numbers at all), a name in `absent` (the block omitted),
  `product_known: false`, `assessed: false` plus the reason. Never relay a zero value.
- Decide the conversion on the fingerprint upstream actually sends for "nothing" (a zero
  time, `assessed: false`, empty lists plus an absent parent), and pin that fingerprint in a
  test.
- **An empty answer that could not be verified is not an answer.** Carry a machine-readable
  flag (`incomplete: true`), not a word in a note, and exit non-zero from the CLI. Never cache
  an unverified empty body — once the parent appears, it would read as "present, related to
  nothing".
- **Treat the positive side the same way.** If upstream marks rows it could not confirm
  (`vendor_unknown` and the like), always pass that on as a row flag and a count, and when the
  count equals the number of rows say in the headline and a note that what was asked for
  matched nothing. Always emit the count, zero included — zero is a checked fact.
- When there are several "upstream has no data" shapes, put one table in the manual: what you
  see / what it means / what it does **not** mean — and add a row when you add a shape. List
  the real negatives (the ones upstream states) separately.

### Decide `not_found` on the shape of the 404's body, not on the status

**Symptom:** In the same API a CVE that is not indexed answers 404 with
`{"error": "CVE not found: …"}`, while a path that is not part of the public API answers
**401**, not 404. With 404 passed straight through as `not_found`, a typo in `base_url` or a
retired API version turns every CVE into "not found" and nothing tells the two apart. And
because a 404 from a list endpoint was `not_found` too, over MCP it read as "no matches".

**Why:** `not_found` is an **answer** to the caller ("this index does not have it"). A missing
route or a wrong setting is a failure, not an answer; under one code the failure quietly
becomes a negative answer.

**How to apply:**
- Only a 404 carrying the API's own resource-absent body becomes `not_found`. Any other 404, a
  401 and a JSON 403 are `endpoint_unavailable` (neither a retry nor different arguments fixes
  it — tell the operator). A non-JSON 403 / 429 may be a WAF: `rate_limited`.
- **A listing has no single resource to be absent.** Rewrite a 404 from a list, search or
  match endpoint to `endpoint_unavailable` in the engine. In the CLI, only single-resource
  commands exit 0 on `not_found`.
- Word the message "**not in this index**", never "does not exist". A CVE published minutes
  ago may simply not be indexed yet.
- Never cache an error, `not_found` included.

### The right "absent" body can still be an upstream failure — confirm a negative through another route before it becomes an answer

**Symptom:** An API that reports what an IP exposes answers 404 with a fixed "no information"
body for a host it has not observed. But for some large hosts with dozens of services it gave
**the same 404 and the same body**, while a (free) count query for the same IP returned a
positive number. The history endpoint showed the same shape, and the first two measurements
nearly concluded "history is not available on this plan" — re-measured, history worked, and
the 404 was upstream failing to return data it held (lookup CLI+MCP for IP exposure, 2026-10).

**Why:** A body's shape tells you what upstream said, not whether it is true. Some
implementations emit their own "absent" when they fail internally. The previous rule (decide
on the body's shape) lets that lie through as `not_found`. And inferring a plan restriction
from a handful of measurements writes upstream's failure into the design as a "specification".

**How to apply:**
- Before returning a negative answer, **ask for the same fact through another, cheap route** (a
  free count, say). Only a confirmed zero becomes the negative (`not_indexed`); a positive
  value or a failed check is `upstream_error`. Never manufacturing a negative outweighs one
  extra request.
- Do not cache a negative even after it is confirmed.
- Before concluding "this tier cannot use it", re-measure against a target known to have data.
  A conclusion closed on two cases is a premise to doubt before it is recorded.

### An official SDK's listing can silently drop items the response holds — compare it with the raw response

**Symptom:** S3 returned three entries in a version listing — a version, a delete
marker, a version — and the SDK handed over two. There was no error.

**Why:** `service/s3` v1.119.0 of aws-sdk-go-v2 throws away the elements of a kind it
has read so far each time a run of `Version` or `DeleteMarker` elements stops and
starts again in the XML (measured against a fake server). S3 mixes the two kinds. The
listing exists to find what was deleted or overwritten, so a missing entry changes
the conclusion. Other versions of the SDK were not checked.

**How to apply:**
- For any listing API, have a fake server return the different kinds of element
  **alternating**, and compare the count and the order. A test whose elements come
  grouped by kind does not find this.
- If they differ, leave signing and sending to the SDK and read the body yourself.
- Where the response carries a count (`KeyCount` in `ListObjectsV2`), compare it with
  what was read and fail on a difference. Never return a short list as a normal answer.

### An SDK's "expired" also covers a renewal that could not connect — look at the cause inside before asking for a sign-in

**Symptom:** Only the connection that renews an AWS SSO token had failed, yet the SDK
returned `TokenExpiredError`. Judged by type alone, a network problem asks the user to
sign in again.

**Why:** `ssocreds` in aws-sdk-go-v2 wraps every failure to renew in that type, whatever
the reason (read in the source; the connection failure was measured by renewing
against an address that does not answer).

**How to apply:**
- Do not decide a credential error by its outer type. First see whether the wrapped
  cause is a transport failure, or a 429 or 5xx from upstream. Answer "expired" only
  when it is neither.
- "Wait and retry" and "a person signs in" are different next actions for the caller, so
  give them different codes. In an unattended run, retrying never fixes the second.

### Socket Mode drops a notice after about 6 minutes — deduplicate by `event_id`, and read again with the bot token on every reconnection

**Symptom:** Before designing an MCP server that uses Slack as a bot, together with a
connector that watches for replies and reactions, how Socket Mode delivers was measured
(2026-12; one internal app, a private channel holding only the bot and one person). With a
connection that sent no acknowledgement, one reply produced the same notice four times: at
0 s, about 3.5 s, about 67 s and about 6 min 10 s (`retry_attempt` 0–3, `retry_reason:
timeout` from 1 on). Nothing more arrived in the roughly 3 minutes until the connection
closed by itself. `envelope_id` changed on every resend; `payload.event_id` stayed the same.
A reply added while no connection was open did not arrive when a connection was made
2 minutes later; it arrived about 6 minutes after the reply, as the third resend
(`retry_attempt: 3`). After an 8-minute gap, nothing arrived in 4 minutes of waiting, and
the reply could be read only with the bot token through `conversations.replies`. The
app-level connection token (`xapp`) could neither read nor write: `chat.postMessage` and
`conversations.replies` returned `not_allowed_token_type`; `conversations.history`,
`reactions.get` and `reactions.add` returned `invalid_auth`.

**Why:** Socket Mode is not a queue. It resends on a fixed schedule, and a resend that finds
no connection is lost (inferred from the measurements). Reconnecting does not bring a resend
forward (measured). So what happened during a gap longer than about 6 minutes never comes
back as a notice; only a token that can read history recovers it. A watcher holding only the
connection token gets "cannot write" from its token, and pays for it by being unable to
recover what it missed.

**How to apply:**
- Deduplicate by `event_id`. `envelope_id` changes on every resend and is no key (measured).
- Give the watcher a bot token that can read history besides the connection token. Get
  "the watcher cannot write" by giving its code no posting path, not by splitting tokens
  (the shape this product adopted).
- On every reconnection, and when the process starts, read again through the Web API from
  the last time alive. Keep the start of the range not yet covered apart from the last time
  alive, and clear it only when a reading-again ran to the end. Do not use 6 minutes as a
  threshold — the number and spacing of resends are Slack's to change; close it with "after
  any break, always read again".
- Advance the last time alive only when a frame (a notice, pong or greeting) is received
  from the connection, never by a timer. Right after waking from sleep the process still
  believes its connection is alive; writing the time by a timer pushes the sleep out of the
  range read again. No frame comes from a dead connection, so advancing on receipt leaves the
  time before the sleep (design reasoning; that Go timers and the monotonic clock stop during
  macOS sleep is in config-and-io "Whether a time limit counts time asleep is decided by the
  clock". A check across a real sleep has not been done yet).

### With two Socket Mode connections of one app, each notice reaches only one, and not in posting order

**Symptom:** In the same measurements, two connections of the same app were opened (the
second `hello` greeting said `num_connections: 2`) and six replies were added in a row. They
split three and three between the connections; no notice reached both. The second reply
arrived before the first. Reconnecting right after stopping the process without the closing
handshake gave `num_connections: 1`: the stopped connection was not counted. The greeting
also carries `debug_info.approximate_connection_time` (18,060 s, about 5 hours, in this
measurement).

**Why:** Connections are treated as places to distribute notices to, not as copies to
deliver each notice to (inferred from the measurements). Two watcher processes each see only
part of the notices, and neither can see what it is missing.

**How to apply:**
- Run one watcher process per app. When `num_connections` in the greeting exceeds the
  number of connections the process itself has open, report that another watcher is running.
- While the process replaces its own connection (on the `disconnect` Slack asks for every
  few hours, opening the new connection before closing the old one), it alone holds two.
  Do not warn on 2 then (inferred from two connections of one app being counted as 2; the
  value during a replacement itself was not measured).
- Order by the post's `ts`; never rely on arrival order.

### Slack notices are not one per event — a mention arrives twice, the bot's own posts arrive too, and 👍 arrives as `+1`

**Symptom:** In the same measurements, a mention in a channel arrived as two notices,
`message` and `app_mention` (same `ts`). The bot's own posts arrived as `message` with no
`subtype`, carrying `bot_id` and `user`. A 👍 added under the name `thumbsup` arrived in
`reaction_added` as `reaction: +1`, and with a skin tone as `+1::skin-tone-3`.

**Why:** A post that matches several subscribed event types arrives once per type
(inferred). What marks the bot's post is `bot_id`, not `subtype` (measured). A reaction
arrives under Slack's canonical name, not the alias it was added with (measured). `+` does
not fit an identifier type that allows only letters, digits and `.` `_` `:` `-`.

**How to apply:**
- Merge the two mention notices by channel and the post's `ts`. Whether the two carry the
  same `event_id` was not recorded, so do not rely on `event_id` deduplication alone.
- Drop your own posts by matching `bot_id` against your bot; do not decide by the presence
  of `subtype`.
- Compare reactions by canonical name (`+1`), and decide first whether to strip or keep the
  skin-tone suffix (`::skin-tone-` followed by a number). If reaction names go into an
  identifier type, make it accept `+` or settle a conversion rule first.

### `action_token` for Slack's `assistant.search.context` comes only with mentions and DMs and expires in roughly 20–30 minutes — do not declare the silently ignored `channel_types`

**Symptom:** In the same measurements, the `action_token` a bot needs to search
(`payload.event.action_token`) came with mentions in a channel (on both `message` and
`app_mention`) and with DMs to the bot. It did not come with a plain thread reply to the
bot's post that had no mention — Slack's documentation says it comes with `message.groups`
(a disagreement with the documentation as read). It worked about 10 and about 19 minutes
after receipt and returned `invalid_action_token` at about 32 minutes; the documentation
gives no lifetime. Search worked for an app with no `agent_view` configured. Passing
`channel_types=private_channel` raised no error and silently returned public-channel
results. A single result's `content` sometimes ran to thousands of characters.

**Why:** The right to search is tied to an event in which a person addressed the bot
(inferred from what was measured). An argument that is silently ignored looks to the caller
as if its filter took effect (the same kind as "An upstream that silently ignores: validate
every value you send, and do not declare an argument it ignores" in this document).

**How to apply:**
- Build search as work done right after receiving a mention or a DM; do not design search
  that starts from a thread reply. Keep the token with the time it was received and treat it
  as unusable after about 20 minutes (its lifetime is only known to lie between about 19 and
  about 32 minutes).
- Do not declare `channel_types` on the tool (a bot cannot search private channels).
- Cap the size of results.
- For search alone, `agent_view` need not be configured (measured).

### A Slack Web API response's headers tell the token's scopes — `channel_not_found` does not tell "the bot is not in it" from "it does not exist"

**Symptom:** In the same measurements, every Web API response, `auth.test` included, listed
the token's scopes comma-separated in the `X-Oauth-Scopes` header, and the scopes the called
method needs in `X-Accepted-Oauth-Scopes`. The connection token showed only
`connections:write`. A bot token with read scopes only got `missing_scope` (`needed:
chat:write:bot`) from `chat.postMessage`. `chat.postMessage` and `conversations.info` on a
private channel the bot was not in returned `channel_not_found`, the same as for a channel
that does not exist. A deleted app's bot token returned `account_inactive`, its connection
token `invalid_auth`.

**Why:** Scopes copied into a config file drift from the app when its settings change; the
header is Slack's own answer. `channel_not_found` not separating the two cases reads as not
revealing a private channel's existence to a non-member (inferred).

**How to apply:**
- Call `auth.test` once at startup and decide which tools to expose from `X-Oauth-Scopes`.
  Do not show a tool the token has no scope for.
- Do not answer `channel_not_found` as "the channel does not exist". Say "it does not exist,
  or the bot has not been invited", with the next action (invite the bot).
- A deleted app's tokens come back as `account_inactive` or `invalid_auth`. Return both as
  work for a person; retrying never fixes them.

### Slack's `conversations.members` answers for a public channel the bot is not in — a tool that returns members checks first, in a listing, that the bot is in the conversation

**Symptom:** before adding a tool that returns a conversation's members to an MCP server that
uses Slack as a bot, we measured (2026-12, one internal app). With the bot token,
`conversations.members` returned the member list of a public channel the bot was not in. For
private channels and DMs it answered those the bot was in. `conversations.info`'s `is_member` was
`false` for a public channel the bot was not in, `true` for a private channel it was in, and
absent for DMs. For the DM with Slackbot, which `users.conversations` lists,
`conversations.history` returned `channel_not_found` while `conversations.members` answered.

**Why:** a public channel's members are treated as visible to anyone in the workspace
(inference). With the scope (`channels:read`), whether the bot is in the channel is not asked. So
a tool meant to return "the members of a conversation the bot is in" can read the whole
workspace's directory unless it checks.

**How to apply:**
- Before returning members, check that the conversation is in `users.conversations` (the kinds
  the bot may list), and refuse it otherwise. A kind the bot may not list cannot be checked, so
  refuse it.
- `is_member` is absent for DMs: do not decide membership with it.
- Once a tool's scope is "conversations the bot is in", draw that line in the tool, not from
  Slack's answer.

### Slack's `conversations.replies` reverses its order with `oldest` — read without it when a thread may be cut off

**Symptom:** in the same product, before building a search that also searches thread replies, we
measured (2026-12). Without `oldest`, `conversations.replies` returned the newest replies first;
with it, the oldest first. `limit` counted replies, and the parent came first on every page.

**Why:** with a bound on calls or time, a thread may be cut off. Reading oldest first leaves the
newest replies unread when that happens. Passing the start of the range as `oldest` is
tempting, and the documentation does not say that it reverses the order.

**How to apply:**
- A thread whose parent is in the range has all its replies in the range: read it without
  `oldest`.
- The parent at the head of every page is neither matched nor counted as read.
- Read threads with newer replies first (by the parent's `latest_reply`, newest first).

## Server implementation structure

### Build new Go MCP servers on the shared module — do not port a skeleton

**Symptom:** Transport, JSON-RPC, routing, the error type, argument decoding and job
management were copied from a proven sibling (organization ADR-021 §10, "transplant").
Measured after the protocol layer moved into nlink-jp/mcp (ADR-030), the copies had only
moved one layer up. Argument decoding had 17 or more copies, and 22 servers fixed the same
hole separately: encoding/json matches names case-insensitively. Job management had 6
copies sharing the same defects: a cancellation recorded as a failure (5 or more), a panic in
a job ending the whole server (5), and a panic's stack sent to the client in the error
message. Some copies answered I/O failures as `invalid_arguments`, which a caller reads as
its own mistake.

**Why:** Copies rot independently, and a fix found in one never reaches the others. With one
place to fix, releasing the fix and raising the floor reaches every server.

**How to apply:**
- Build a new server on nlink-jp/mcptool (organization ADR-031): register with `mcptool.Add`
  and `AddNoArgs`, return `mcptool.NewError`, serve with `serve.Run`, run background work on
  `mcptool/job`, and take `work_dir` through `mcptool/workdir` (judged by pathguard,
  ADR-022). The starting point is the one-tool example in mcptool's README and tests. What
  stays in the repository is the tools, the code constants and the response bounds.
- check-org refuses shipped code outside mcptool that calls nlink-jp/mcp's `server.New`, so
  there is no place left for a copy.

**What a move easily misses (each happened in the 32-server move of 2026-11):**
- **A server that owns child resources holds the signals until they are cleaned up.**
  `serve.Run` releases the signals once `Serve` returns, so that a second Ctrl+C can end the
  process. If an engine or container it started is cleaned up in a defer after `serve.Run`,
  hold SIGINT and SIGTERM outside it. Otherwise a second signal during the drain ends the
  process before the cleanup.
  If the client closes stdin before it sends SIGTERM, `Serve` returns on EOF and lets go of the
  signals, and the **first** signal arrives during the cleanup and cuts it. Measured in
  data-toolbox-mcp by imitating that order (stdin closed, SIGTERM 1.5 s later): 2 of 3 containers
  stayed Running (a real client's timing was not checked). Do not let go of the signals so that a
  second Ctrl+C can get out; leave the way out to a bound on the cleanup and to SIGKILL (added
  2026-12).
- **Stop background jobs at the signal.** `serve.Run` stops the jobs only once `Serve`
  returns, which a call in flight delays by up to the shutdown grace. Meanwhile a freed runner
  takes a queued job and starts a resource only to remove it. `Stop` when the signal ctx ends.
- **A goroutine started inside a job is out of reach of the job manager's recover.** If work
  starts a goroutine per line or item, recover there and record the panic as that item's
  failure (with the value clipped).
- **If cleanup has a bound, set `ShutdownGrace` above it.** The 5 s default can cut
  `podman rm -f` (bounded at 30 s) short.
- **Compare the answer's shape with the old version down to how values are written, not just
  the field names.** An answer that wrote times in UTC nearly became local time in the move:
  same fields, same types, and tests that only used UTC times. Put times from another zone in
  the tests.
- **Separate I/O error codes the caller can fix from those it cannot.** A
  `<work_dir>/<id>` that is a plain file (ENOTDIR) is the caller's wrong id, not
  `workspace_failed` (which advises a retry).
- **Hold the manual's error table with a test that reads the code constants from source.**
  Every repository had codes it returned but did not list, and codes it declared but never
  returned.
- **Record what is visible from outside before and after the move, and compare** (mcpsnap).
  Check that the only differences are the ones the ADR names.

**Check, package by package, which sibling is the newest** (for what the shared module does
not hold and is still taken from a sibling). The tool closest in purpose was taken whole as
the source of the port; its config loader turned out to be a generation old (silently
ignoring unknown keys, with no search path and no report of the file it read), and only the
independent design review noticed. Find with `git log` the sibling whose copy of each package
was touched last, and take that one.

### Dual state (in-memory + disk) must mutate through a single layer

**Symptom:** With a long-lived in-memory session + disk file, a disk-only
mutation (rename) bypassed the in-memory copy. The near-every-action save then
overwrote disk with the stale in-memory value — "rename doesn't stick / reverts
on restart". The same trap was hit twice.

**How to apply:**
- Every per-session mutation goes **through the state-owning layer** (the agent
  layer). UI bindings calling the persistence package directly is forbidden
  (a review red flag).
- Add same-named methods on the state owner that update in-memory under a mutex;
  bindings are thin pass-throughs.
- **Guard-decision trap**: guards reading in-memory values
  (`if Title != "New Session"`) misfire for the same reason. Pin both modes in
  tests: stale-overwrite (Mode A) and wrong-guard (Mode B).

### Serve a huge upstream document as an index first, then page one section

**Symptom:** a single sandbox behaviour summary exceeded 2 MB (a dozen-odd
sections holding thousands of items each) and an ATT&CK tree measured 258 KB —
neither could go into a tool response whole (lookup CLI+MCP project, 2026-09).

**Why:** budgeting the whole response (above) presupposes a list a limit can
bound; an API that answers with *one document* has none, and dropping a ranked
tail does not work either — only the caller knows which section it needs.

**How to apply:**
- Make the first response an **index**: section names and item counts, no
  content. Only scalars (verdicts, flags) ride along.
- Later calls open **one section**, paged by `section` + `offset`/`limit`, so
  every item stays reachable inside the same tool (the reachability rule).
- **Maps are sections too, not just lists.** A live summary carried a 63-key
  map that would have ridden the index and blown the budget; page maps in key
  order as {key, value} entries.
- Fetch and cache the upstream document once; section paging is local — do
  not re-fetch 2 MB per page turn.
- For trees (ATT&CK and kin), default to a **compact identity view** and open
  the raw tree behind `full: true`. Account for what the compact view drops.

### Never cache live account state

**Symptom:** caching the account's own detection-ruleset list looked natural,
but the API's typical caller is someone who just toggled a rule in the console
and asks whether it took (lookup CLI+MCP project, 2026-09).

**Why:** observations of the outside world merely go stale under a TTL; the
account's own configuration is something **the caller just changed**. A cached
"disabled" reports an applied change as ineffective and makes the operator
doubt their own action.

**How to apply:**
- Result caches hold observations of the outside world only. Tools returning
  the account's own configuration or state always answer live.
- For firing conditions like enabled/disabled, state the **consequence**, not
  just the value (enabled: false → "this rule will not fire").

### Call-scoped state on a long-lived server must end with the call, or carry an expiry

**Symptom:** An engine shared by a CLI and an MCP server remembered, on the engine itself, that a
query kind had hit the upstream's rate limit, so the rest of the batch would not send more of it.
In the CLI the process ends with the call. The MCP server builds one engine for its whole life —
days — so after a single 429 every later call of that kind answered "rate limited, not sent" with
the old Retry-After, until restart. Unit tests ran one call per engine and passed (2026-11, found
by the pre-release independent review; fixed before release).

**Why:** "For the rest of this call" was implemented as "for the rest of this object's life", and
the two only coincide in a short-lived process. The same code under a stdio MCP server is a daemon.

**How to apply:**
- State meant for one call is cleared at the start of each call. State meant to outlast it (a
  block until the upstream's Retry-After) stores the expiry time and is checked against the
  clock, never kept as a bare flag.
- A refused key stops sending to that source for the call only — the operator may fix it while the
  server keeps running.
- Test it with two calls on one engine and an injected clock: inside the window the second call
  sends nothing; past it, it sends again.

### Page a fetched document by character offset, hold it in memory for the turn, and return a document id so the caller knows when the basis moved

**Symptom:** A server returning page text had to bound its response for a
local-model runtime that parks any MCP text block over 20,000 bytes. The
default response size had to be chosen in runes while the cap was in bytes,
and a page turn after the TTL could silently land on a changed page
(web-fetch, 2026-09).

**Why:** As the two entries above say, bounding is the caller's job and
spilling the client's. What remains is making the paging honest: every
character reachable, the same offset meaning the same text, and the cut
reported. A rune knob is what a model can reason about; a byte cap is what
the runtime enforces — the default is derived from the byte cap and the
worst-case bytes per rune of the primary language (CJK ≈ 3), then measured
against the runtime.

**How to apply:**
- `max_chars` + `offset` in runes; always return `total_chars` and
  `returned_chars`; emit `truncated` and `next_offset` only when a cut
  happened. An offset at or past the end is an empty page, not an error.
- Return a `doc_id` (hash of the decoded body). The same id across turns is
  the same basis; a different id means start again at 0. Cache the decoded
  document in memory for the TTL so page turns do not refetch; never cache
  errors; never write to disk.
- Derive the default from the consumer's inline cap and the language's byte
  ratio, then measure (6,000 runes for a 20,000-byte cap and Japanese) and
  record the measured JSON size in the project's gotchas.
- Tool text carries trigger and contract only (when to call, what `truncated`
  means); no defensive prose — that layer belongs to the runtime.

### Do not trust upstream `hasNextPage`: count what remains from the total, and bind cursors to their query

**Symptom:** OpenCTI 6.7.4's GraphQL silently cut `first` above 5,000 to 5,000 and answered `hasNextPage: false`; a
nested list answered `hasNextPage: true` with a total of 2 (2026-11, a lookup tool for OpenCTI). The first measurement
had only 1,379 rows, never reached the ceiling, and recorded it as "unmeasured" until an independent pass overturned
it. The tool's own cursor was not bound to its query either, which the pre-release review found:
- the continuation command the CLI printed dropped the filters and returned page 2 of a different list
- a cursor from another list produced an upstream DATABASE_ERROR
- a time-window list was open at the top, so later arrivals entered the total and "n remaining" had no continuation

**Why:** Upstream paging fields were taken as proof that nothing was missing, and the cursor held only how far it had
read, not what it continued.

**How to apply:**
- Decide whether an answer is short by the upstream total minus what was received, never by `hasNextPage`. Carry
  "rows handed out so far" in the cursor.
- Put a fingerprint of the query (object id, filters, kind) in the cursor and refuse it, before sending, on any other
  query.
- Close a time-window list at the first page's time, carried in the cursor, and validate every value in a cursor as
  input (a forged time gives a silent zero, an upstream error, or a window past its bound).
- Measure the page ceiling with more data than the ceiling; with less you never reach it and record it as absent.
- A continuation command shown to people repeats every filter and the page size.

### A saved name built from a third-party file name needs a hash next to the reduced name

**Symptom:** A tool saving a report's attachment into a work directory named the file "server name + start of the
object id + original name reduced to safe characters". Two different attachments got one name, and the later one
silently replaced the earlier (2026-11, a lookup tool for OpenCTI; found by the pre-release review):
- non-ASCII was dropped, so `報告書.pdf` and `別紙.pdf` both became `…-pdf` (losing the extension too)
- the id came from the caller's string, so a `report--…` id gave `report0a`, useless for telling objects apart

The `abs_path` and sha256 returned earlier now pointed at another document.

**Why:** Reducing a name is not injective, and every safety step (drop the path, keep safe characters) adds collisions.

**How to apply:**
- Put a few characters of a hash of the original name (and the object id) in the saved name; the reduced part is only
  for people to read.
- Use the resolved internal id, not the form the caller passed, so the same attachment always gets the same name and
  a re-download replaces it.
- Keep the extension; a bare trailing `.` (Windows drops it), an overlong one, or one with non-ASCII is not an extension.
- Test properties — pairs that must not collide, determinism, no path and no leading dot — rather than listing reduced
  names: an expected value written from the reduction pins the defect as correct.

### Once cancellation reaches the server, a cancellation is not a failure — stop at every stage, and check again before writing

**What happened:** moving hand-written MCP layers onto the shared module let `notifications/cancelled` and the server's own end reach the handler's ctx. The independent passes over eleven lookup servers found one defect class in four of them.
- An update fetching several registries in turn stopped on a cancellation only at the first. A cancellation at a later one went down the path of a lost optional registry (warn and carry on) and rewrote the store without the rest — worse than before, when the previous copy filled the gap.
- Three others checked for a cancellation only while fetching. One that landed once the answer had arrived — right after a 304, or a body read to its end — let them write all the same.

**Why:** while no cancellation arrived, one failure path sufficed: fill in from the previous copy, or warn and go on. A cancellation sent down it runs the rest as a failure does and writes the update the caller abandoned. The tests cancelled at the first stage only, so the later stages were never exercised.

**How to apply:**
- Check `ctx.Err()` after every stage of a fetch and right before writing. Never route a cancellation into failure handling (filling in, warning and carrying on, a soft failure).
- Cancel at every stage in the tests (a later fetch, part-way through a body, right after an answer arrives). A fetcher stand-in that only returns an error once cancelled never exercises the check before writing; one that answers and cancels is needed too.
- Do not check between two files written as one (a list and its metadata): one of them would be left new.

### Work that outlives a call is cancelled and waited for after `Serve` returns, before its resources are freed

**What happened:** moving six MCP servers with asynchronous jobs (rendering, transcription, analysis, synthesis) onto the shared module made `Serve` return at once on end of input and on SIGINT or SIGTERM. Their deferred cleanup then freed the resources of jobs still running.
- An image-generation server's `Serve` returned at EOF while a job was inside a render, and the deferred `Close` freed the native engine that render was using (read in the code: a use after free).
- The worker waited for the queue and the cancelled ctx in one `select`. Go's `select` chooses uniformly among the ready cases (the language specification), so after a cancellation it could still take a queued job and start it (confirmed by a test run 50 times).
- A job the server cancelled was recorded as a failure, "context canceled".

**Why:** the old layer saw a signal only between lines, and `Serve` did not return until stdin closed. Jobs usually finished meanwhile, so the wrong order never showed.

**How to apply:**
- Run jobs under a ctx of their own, made beneath the server's. When `Serve` returns (at EOF or on a signal — a client that closed stdin can no longer receive a result), cancel that ctx, wait with a bound (`Wait(timeout)`), and only then free the resources.
- If the wait times out, do not free them; leave it to the end of the process. Some stages cannot be stopped (loading a model). Freeing anyway leaves the use after free in exactly the timed-out case.
- The worker checks the ctx right after taking a job from the queue and does not start it if cancelled.
- A job ended by a cancellation is recorded as cancelled (the server shut down), not as failed.
- Test both: closing input or sending a signal while a job runs waits before freeing, and a timed-out wait does not free.
- In nlink-jp, mcptool's `serve.Run` (`Background`, `DrainTimeout`, `AfterDrain`) and `mcptool/job` (the check right after dequeuing, recording `Cancelled`) hold this order. On top of that, a server owning child resources holds the signals until they are cleaned up, and stops its jobs at the signal (what a move misses, under "Build new Go MCP servers on the shared module").

### Do not tie what outlives a call to the call's ctx — neither a process it starts nor the cleanup of a request already sent

**What happened:** the shared module cancels a call's ctx each time its handler returns (and on `notifications/cancelled`). The old layer gave every handler the server's ctx, which is never cancelled, so two things never showed.
- A browser-driving server launched Chrome with `exec.CommandContext` on the call's ctx. As written, the first call's return would kill Chrome and the second call would find none. A test with a fake Chrome that writes a mark only while it runs failed before the fix; after it, a real headless Chrome answered the second call (measured).
- A CDP call writes its message before it waits for the answer, so a cancelled call still reaches Chrome; only the waiting is dropped (read in the code). A cancelled `screencast_start` therefore left the recording started and cleared only its state — leaving no tool to stop it and nothing to collect its frames.

**Why:** a call's ctx lives as long as waiting for this answer. That is not the lifetime of what outlives the call (a process it started, an action it set going on the peer).

**How to apply:**
- Start a process that outlives the call with `exec.Command`, and let its owner (`Close`, `Shutdown`) end it. The call's ctx bounds only the wait for the start (a cancelled start kills what it started).
- Do not start it on the server's lifetime ctx either: cancelling the server would SIGKILL it before `Shutdown` asks it to close gently.
- Send the cleanup (stop, close) of a request already sent detached from the cancellation (`context.WithoutCancel` plus a bound) and wait for its answer. Keep the state as "stopping" until the cleanup is sent and refuse a new start meanwhile; cleared first, a start that slips in is stopped by that stop.
- Check the ctx before writing a file too (the previous entry).

### A registration's `args` do not pass through a shell — a spelling that works in a terminal becomes different arguments

**What happened:** a server that takes `serve --config <file>` did not start when registered in a client's JSON as `"args": ["serve", "--config ~/x.toml"]`, while the same command worked in a terminal (both measured on macOS). Two mistakes were stacked.
- With the flag and its value in one element, all of it is one flag name. pflag (cobra) only says `unknown flag: --config ~/x.toml`, which looks exactly like the correct command.
- With the elements separated, nothing expands `~`. The answer is `config ~/x.toml does not exist`, about a file that plainly does.

**Why:** a client passes one element of `args` as one argument. In a terminal the shell has already split and expanded, so checking there never finds a mistake in the registration. Whether environment variables are expanded differs by client (nagent expands `$VAR` but not `~`; read in the code).

**How to apply:**
- Show **the `args` of a JSON registration** in the README, not only the command line. The flag and its value are separate elements, and the path is absolute.
- For a flag that takes a path, the server expands a leading `~/`. It expands no other shell notation (`~user/`, `$HOME`); when a path that was not found is not absolute, the message says so.
- When the name of an unknown flag contains a space, say to separate the flag and its value. In cobra, one `SetFlagErrorFunc` on the root command covers its subcommands (look at `GetSpecifiedName` of `pflag.NotExistError`).
- Test by starting a child process without a shell, passing `"~/…"` and the joined argument as they are.
- This is about startup arguments an operator writes. Tool arguments a model passes must still be absolute paths, as another entry says.

### A limit on one fetch that every call waits for belongs to the fetch — do not count it per call

**What happened:** An S3 MCP server cut off fetching credentials after 90 seconds. The SDK's cache runs one fetch, has every call wait for it, and lets it go on when those waiting leave (read in its code). The limit counted from each call's ctx, so a new tool that always ends after 50 seconds, called again and again, never reached 90: every call waited for the same hanging fetch, and signing in again did not help (reproduced by an independent review with fake credentials). The first fix remembered when the fetch began and forgot it when a call saw the end. A fetch that ended while nobody waited left its time behind, and the next, **new** fetch was out of time as soon as it began (reproduced on a fake clock).

**Why:** The limit says how long that fetch may run, not how long a caller can wait. When the calls that see shared work end are the ones that clear its state, an end that nobody saw is never cleared.

**How to apply:**
- Start the shared fetch in a goroutine of your own (`context.WithoutCancel` with the limit), and have that goroutine write the result, the limit and a "cut off" mark when it ends. A call only waits for the end or for its own ctx.
- If the layer below still waits for a fetch you cut off, throw that layer away and read it again next time, also when no call was waiting at the cut-off.
- Test on a fake clock (`testing/synctest`) at least: calls repeated on a fetch that hangs longer than one call, a fetch that is only slow, success and failure while nobody waits, fetching again after expiry, and many waiting at once.

### A panic in a goroutine a handler started does not reach the server's recover — carry it back to the caller and panic again

**What happened:** The shared module recovers a handler's panic, logs it and fails only that call. A tool that fetches in parallel ran each fetch in a goroutine the handler started. A panic there did not reach the recover and ended the process (reproduced with a fake store), losing the other calls that were running.

**Why:** `recover` stops only a panic in its own goroutine. A goroutine the handler starts is outside the server's guard.

**How to apply:**
- In that goroutine, take the value with `recover` and send it back on the result channel. Swallowing it as an error of your own leaves nothing in the log to trace it by.
- In the caller's goroutine, wait for everything started, clean up what was written, then `panic` again with the value. The server's guard then logs it and fails that one call, as for any other tool.
- Test with a fake dependency that panics: `Run` panics with the same value, the cleanup is done, and no fetch is left running.
