# Config, Identifiers & CLI IO

Config-file loading, identifier canonicalization, the filesystem, OAuth, and
terminal IO. Each entry follows **symptom → why → how to apply**.

---

## Identifiers & data formats

### Fix wire-format mismatches with BOTH source canonicalization and boundary normalization

**Symptom:** The format of tool names sent to the LLM (kebab vs snake) was
rejected by one backend, failing dispatch. "Boundary normalization only" (source
stays kebab) was rejected — the source would lie about what's on the wire.
"Source rename only" breaks old session history, scaffolded user data, and
external servers' published names.

**How to apply:**
- **What you control (source)**: rename spellings in code to the canonical form
  matching the wire. A source that lies permanently raises reader cognitive
  load.
- **What you don't control (external input)**: apply a single `canonicalize()`
  helper at registry boundaries (lookup / dispatch ingress / schema emit /
  persisted-config load) to pass old data through without migration.
- Either alone is insufficient. "Dispatcher accepts aliases" leaves the schema
  lying — long-term debt.

### Do not bind another party's display scalars to a strict type — one field's type drift makes the whole document unreadable

**Symptom:** A threat-intelligence API's host record carried `asn` as the number
`2497` at the top and as both `2497` and `"AS2497"` across the services in the same
document. The Go wire struct typed it `*string`, so **one display-only field of the
wrong type failed the whole record**. The escape hatch that returns the raw document
(`--raw`) passed through the same validation before caching, so it failed too.

**Why:** The writer of the document never promised the type (documents from
dynamically typed stacks and search engines mix strings and numbers in one field).
A strictly typed decode fails as "this document is unreadable", not "this field is
unreadable" — the blast radius is out of proportion to the field's importance.

**How to apply:**
- Read string fields used only for display or aggregation through a type that
  **accepts a string or a number** (in Go, an `UnmarshalJSON` that tries string, then
  `json.Number`). Keep objects, arrays and booleans an error — accepting anything
  hides a real change of shape.
- When one value arrives in several forms, **settle on one form at projection**
  (`2497` → `AS2497`).
- Go's encoding/json **does not add the field name** to an error returned by a custom
  `UnmarshalJSON` (measured on Go 1.27; a built-in type mismatch says
  `Go struct field X.asn`). Put the kind that arrived (object, …) in the message
  instead — not the value, which may carry third-party text.
- **Do not make the raw-document path depend on** the projection's strict
  validation — it is needed exactly when the projection cannot read the document.
  Gate the cache and raw on the document's shape only (an object, lists that are
  arrays), read field by field and element by element, leave out what cannot be
  read, and name the left-out paths (`data[].http.status`) in a note — spelled
  from the types' names, never from values or map keys.
- **Never turn an unreadable value into 0 or false.** A zero reads as a fact (a
  "service on port 0" appeared, and asking for that port answered "not
  observed"). Represent absence (pointers). When an element's **identifying
  field** (a port, a breakdown value's count) is missing, null or unreadable,
  leave the element out whole. A map's key is its identifier: keep the key and
  leave out only the unreadable parts of its value.
- **Count caps and totals before anything was left out.** Dropping one banner
  from a history capped at 1,000 and counting 999 made the tool assert "under
  the cap", which was false. Also note that dropping may shift a window's start
  or a first sighting.

Origin: a bug fix in a cybersecurity lookup tool (2026-10).

### When canonical forms change, migrate user config files at load time

**Symptom:** Canonicalizing only the lookup side left previously saved user
settings (override maps / disabled lists keyed by the old form) **silently
ignored**. Users hit "I remember toggling that and it isn't working".

**How to apply:**
- When planning an identifier change, grep for **every place that persists maps/
  lists keyed by it** (config, session metadata, export/import formats…).
- Minimal migration: **once at load, in-place rewrite** (the next save writes the
  canonical form back). Degenerate old+new-key coexistence resolves canonical-
  wins.
- Caveat: tests that inject values into constructed objects bypass the migration
  path — test both input forms.

### Never give cross-machine portable data machine-local IDs

**Symptom:** Exported/imported data referenced timestamp-derived session IDs
(`sess-<unixMilli>`). Machines share the wall-clock millisecond space, so
collisions across machines are near-certain, turning any future use of those
references into a "acts on someone else's session" bug. The fields were also
write-only dead weight.

**How to apply:**
- **YAGNI**: delete provenance fields with zero reads (verify per-field with grep
  for real set/read).
- If a field must stay, **unconditionally clear foreign IDs at the import
  boundary** (matching against local lists creates false links — worse).
- Wrap exports in a `kind` + `schema_version` envelope to fail fast on wrong
  files. Default imports to merge + duplicate-skip (non-destructive,
  idempotent).
- Machine-generated JSON read with plain Unmarshal (non-strict) ignores old keys,
  which disappear on next save = no migration needed.

### An id-ordered listing is chronological only while ids are timestamps — carry time in its own column

**Symptom:** A tool aggregating session transcripts listed sessions in id-string
order. While ids were `YYYYMMDD-HHMMSS` that looked chronological; from the
producer version that switched ids to UUID v4, new sessions sorted after every
old id in hex order and a row no longer said when it ran. The parser never
depended on the file name, so ingest kept working and only the display broke —
which is why every test stayed green and nobody noticed.

**Why:** "sorting by id gives time order" is an implicit dependency on the
content of the id, written nowhere. The producer defined compatibility as
"existing files still load and resume" (true), and the consumer's ordering is
outside that contract. An id-format change is the kind a producer's ADR calls
"compatible, ships as a minor" — the consumer has to go and check its own
follow-through.

**How to apply:**
- A listing meant to be read in time order **carries time separately from the
  id** (first / last record time on each aggregated row, `--sort time` as the
  default). Treat the id as opaque.
- When the producer publishes an ADR about "session" or "id", check the
  consumer's **display, ordering and key width** on real data. A green parser
  test says nothing about the table.
- Write the added time keys **always (`""` when empty, no `omitempty`)** so
  that key absence means only "an older CLI" — a GUI that starts reading them
  later can tell the cases apart (the same reason as `tool_prompt` in
  llm-integration).
- Do not apply a time sort to a dense series with filler rows (`--dense`): a
  row with no record has no time, sinks to the end, and breaks a series that
  was already correct by key. Refusing the combination is safer than adding a
  fallback to the comparator (transitivity survives).

### Long-format storage makes re-importing idempotent

**Symptom:** history from an external service has to be imported after the fact to
fill gaps. Export ranges overlap easily, inviting double insertion or silent loss.

**Why:** with "one row per record, whose primary key *is* the record's identity",
`INSERT OR IGNORE` becomes exactly "add only what is missing". Store the same data
as several columns on one row and the application has to work out partial overlap
for itself.

**How to apply:**
- Model time series as long format: `(subject, metric, timestamp) → value`. The
  primary key supplies idempotency for free.
- A side benefit: **unknown fields land without a schema change**. The importer
  does not break when the external service starts reporting something new.
- Give the import command a `--dry-run` reporting how many rows are new versus
  already held. Implement it by doing the work in a transaction and rolling back
  — an exact count rather than an estimate.

### macOS hands an unprivileged process altered per-interface byte counters — a field's width does not guarantee the value's width

**Symptom:** to show per-interface send and receive rates, the cumulative byte counters in
`if_data64` were read through `sysctl` (`NET_RT_IFLIST2`). The fields are 64 bits wide, so
the design began from "a wrap cannot happen" — until the values were compared with the OS's
own `netstat -ib` at the same moment and did not match. What the home-made process received
was **the true value modulo 2^32, then floored to 1 KiB**. At 9 MB/s that wraps about every
8 minutes. (2026-09. On a macOS 27.0 machine, wired: two comparisons bracketed by `netstat`
readings, run independently. On a macOS 26.6.2 VM the 1 KiB flooring was confirmed once;
32-bit truncation there is unconfirmed, because the counters were below 4 GiB and it could
not be told.)

**Why:** a type's width says which values can fit, not which values are actually handed
over. An OS may return different precision from the same API depending on the caller. Why
the bundled tool and the home-made process differed was not established (a privilege only
the bundled tool holds is the guess). Neither the compiler nor a test finds this kind of
alteration: the numbers look plausible, and so do the rates computed from their deltas. It
only shows at the moment of a wrap, as a spike of several GB/s.

**How to apply:**
- When a design reads an OS counter, **compare it with an unaltered reference before
  trusting the type**. Bracket it — reference, own reading, reference — and check that the
  own reading falls between the two references taken modulo 2^32. A one-sided comparison
  cannot be told apart from the traffic that flowed in between.
- Truncation cannot be observed until the true counter has passed 2^32. "They matched" on a
  freshly booted machine or a VM is no evidence that there is no truncation.
- **Always take deltas modulo 2^32.** 1024 divides 2^32, so flooring and the modulus
  commute; the result is correct on an OS that truncates and on one that does not, as long
  as one sample's increase stays below 4 GiB.
- That condition depends on **a bounded sampling interval**. A sample stretched by a sleep
  or a stalled timer is discarded and the baseline re-established, whatever the values say.
  Measure elapsed time with a clock that keeps running during sleep; with one that stops, a
  sleep hides inside an interval of ordinary length.
- Treat a wrap and a reset (an interface being re-created, for instance) as different
  things. A link-speed cap alone does not separate them: if the delta after a reset is
  spread evenly over 4 GiB, a 10GbE cap accepts about three in ten as a normal increase.
- The resolution is 1 KiB per sample. Traffic below that alternates between 0 and one unit.
- When reading `netstat -ibn` mechanically, a row without an address (loopback, tunnels) has
  one column fewer. A fixed column number reads the packet count as bytes on those rows only.

### Record a guessed value marked apart from a fact — and compare only facts

**Symptom:** image-forge gained a check refusing, before a render, a LoRA or ControlNet made for another
architecture than the model (2026-09-22). The registry's arch field held, without distinction, the
catalog's value, a value given with `--arch`, and a guess from the name (`profile.Detect`, SDXL whenever
nothing matched). Comparing guesses as facts, an SD1.5 model whose name lacks `sd15` (e.g.
`dreamshaper_8`) is recorded as SDXL and every SD1.5 LoRA is refused; the GUI, filtering on the same
field, had been hiding them all along. `--arch` was not validated either, so `pony` or `SDXL` became a
"fact" as typed.

**Why:** A guess with a default is indistinguishable from a fact once written without a mark. It is
harmless when recorded and decides outcomes the day a feature refuses or filters on it.

**How to apply:**
- Record the value's source (`catalog` / `flag` / `detected`) with it, and refuse or filter only on facts.
  An entry written before sources were recorded is trusted only where it can be confirmed (the catalog's
  own entry).
- Decide the source in one place and test the write side too; a read-side test passes even when every
  registration records a fact.
- Validate values the user supplies: unvalidated free text is treated as a fact the moment it is compared.
- Put the mark in the listing (`arch_trusted`) so a front-end can filter by the same rule.

### Windows Explorer's ZIP turns into Deflate64 past about 2 GB — when "unzip opens it", suspect the compression method

**What happened:** A ~2.8 GB ZIP made with Windows Server 2012's Explorer ("Send to → Compressed (zipped)
folder") failed in an in-house macOS extraction app and extracted fine with `unzip` in the terminal. The
contents were confidential and could not be shared, but the app handled only store and Deflate, which narrowed
it down: once the files it packs pass about 2 GB, Explorer switches the compression method from Deflate
(method 8) to **Deflate64 (method 9)**. Microsoft does not document the threshold; it comes from user reports
and from tools that added support for the same reason (reported). A method-9 ZIP made with 7-Zip reproduced
the app's error (measured).

**Why:** No macOS component reads Deflate64. The Compression framework does raw Deflate only, and the SDK's
zlib does not include `infback9`, zlib's contrib module for Deflate64 (checked in the SDK's `zlib.h` and
`libz.tbd`). The Info-ZIP `unzip` that ships with macOS, on the other hand, is built with `USE_DEFLATE64`
(checked with `unzip -v`). A 2 GB boundary invites suspicion of a signed 32-bit overflow; here that was not it
(the app's reader handled 64-bit sizes correctly).

**How to apply:**
- When one extraction tool fails and another succeeds, look at the entry's compression method first. If the
  contents cannot be shared, ask the recipient for `unzip -Z -v <file> | grep -i 'compression method'`, which
  shows the method alone (`deflated (enhanced-64k)` is Deflate64).
- A tool meant to receive ZIPs from Windows needs to extract method 9 (creating it is unnecessary). It differs
  from Deflate in three places only: a 64 KiB window, distance codes 30/31 (32769 / 49153 + 14 extra bits),
  and length code 285 meaning 3 + 16 extra bits. Report an unsupported method in a sentence that names its
  number, not as a raw enum value.
- Test data can be made with 7-Zip (`7zz a -tzip -mm=Deflate64`), but it never emits length code 285 (second
  instance under "Verify the fixture before blaming the code" in testing).

### Undeclared ISO-2022-JP is 7-bit, so it passes both an ASCII check and a UTF-8 check — look for its escapes first

**Symptom:** text with no declared charset was read as "US-ASCII if all ASCII, UTF-8 if valid UTF-8, otherwise guess
Japanese", and an ISO-2022-JP body came back as US-ASCII with its `ESC $ B` sequences still in it (2026-11, a
mail-parsing library; found by a test of .msg code page 50220, and the .eml path had the same hole).

**Why:** every byte of ISO-2022-JP is 0x7F or below; Japanese is switched in by escape sequences. It passes the ASCII
check and the UTF-8 validity check, so the guess that keys on 8-bit bytes is never reached.

**How to apply:**
- Before calling undeclared text ASCII or UTF-8, look for the ISO-2022-JP escapes (`ESC $ B`, `ESC $ @`, `ESC ( J`) and,
  if present, try a strict ISO-2022-JP decode; on success, record that the charset was guessed.
- For the same reason, take an "all ASCII needs no conversion" shortcut only when the declared charset is
  ASCII-compatible (ISO-2022-JP and UTF-16 are not).

### An XML feed may name its charset only in the XML declaration — charset detection made for HTML does not read it

**Symptom:** a tool that chose the charset of a fetched body in the HTML library's order (BOM → header → `<meta>` →
UTF-8 validity → windows-1252) returned an RSS feed garbled. The header was a bare `Content-Type: text/xml`, and only
the body's `<?xml version="1.0" encoding="Shift_JIS" ?>` named the charset (measured, 2026-12, a Japanese government
feed).

**Why:** `DetermineEncoding` in Go's `golang.org/x/net/html/charset` looks for a `<meta>` and not for an XML
declaration (read in its source). The body counts as undeclared, becomes windows-1252, and no error is raised.

**How to apply:**
- For XML media types (`text/xml`, `application/xml`, `+xml`), read the `encoding` of the XML declaration after the BOM
  and the header (the precedence of RFC 7303). Do not stretch the `<meta>` rule over XML.
- Cut the declaration at `?>` first, then walk its `name="value"` pairs. Searching for `encoding=`, or not stopping at
  `?>`, takes an attribute of the root element for the declaration (nearly shipped while writing this very fix).
- A declaration that could be read byte by byte but claims UTF-16 means UTF-8 (real UTF-16 could not be read that way).

### Go's `omitempty` drops an empty map too — to tell "not there for this kind" from "there but empty", use `omitzero`

**Symptom:** A summary tool's report gained an item (a map) that only one kind of input has, tagged `omitempty` so the other kinds leave it out. For that kind with no records the map was empty, and the item vanished. In the same report, only an array item that always returns its rows stayed, so the shape was inconsistent. A reader takes the missing item for "this version of the tool has no such item". An independent pre-release review found it by running the tool against a state directory that did not exist (measured, 2026-11, Go 1.26).

**Why:** `encoding/json`'s `omitempty` treats both a nil map and a zero-length map as empty and drops them. It cannot tell "not there for this kind" (nil) from "there but empty" (`{}`). `omitzero`, added in Go 1.24, drops only the zero value. A map's zero value is nil, so a non-nil empty map is written as `{}` (the Go documentation, and measured in the report above).

**How to apply:**
- For an item whose presence depends on the kind, leave it nil for the kinds that do not have it, build a non-nil map (even when empty) for the kind that does, and tag it `omitzero`. Check that the `go` version in go.mod is 1.24 or later.
- Pin with a test that the item prints when empty: for the kind that has it, an empty input still puts the key in the JSON; for the other kinds the key is absent. Check that the test fails when `omitzero` is mutated back to `omitempty`.
- A field a writer adds to a persisted record is a different matter: write it always, without `omitempty` (llm-integration, "Vertex's `totalTokenCount` is the sum of FOUR buckets — dropping `toolUsePromptTokenCount` breaks the checksum").

### Bound a record file by what its contents can hold, and measure it as written — a round-number cap is passed by valid contents

**Symptom:** A file recording what the operator confirmed of each runbook had a 64 KiB cap; a file past it was read as damaged, "nothing confirmed". An entry was about 1.3 KB and a set may hold 64 runbooks, yet 51 passed the cap. Past it everything was held, confirming again left it past, and the rewrite dropped the other runbooks' records. An independent pre-release review measured it (2026-12). While fixing it, the entry's size turned out to be measured as unindented JSON while the file was written indented.

**Why:** A round-number cap has no relation to the contents' own bound (count × entry size). A cap meant to guard against a damaged file treats valid contents as damaged. When the measured form differs from the written one, the measure passes near the bound and the written file passes the cap.

**How to apply:**
- Bound each entry, and derive the file's cap from "the count's bound × the entry's bound + the document around them": valid contents then always fit.
- An entry past its bound keeps only hashes and a digest (it can still be compared; it can no longer be shown in detail).
- Measure with the same encoding the writer uses, indentation included. The test measures the written form on its own, not through the measuring function (testing, "A test that measures with the function it tests").
- Build the whole record before writing anything, and refuse past the cap with nothing written; never find out halfway through and leave part written.

Origin: nagent v0.5.0's pre-release review (2026-12).

### Decoding someone else's JSON into a Go struct ignores the case of member names — to reproduce their check locally, pick members by exact name first

**Symptom:** A check that tests an external document (an OAuth Client ID Metadata Document) the way the
authorization server will was written by decoding it into a struct with Go's `encoding/json`. `{"CLIENT_ID": ...}`
was read as `client_id`, so a document passed the local check that a reader matching member names exactly would
reject (found in the pre-release verification and confirmed with `go run`). JSON member names are case-sensitive
(RFC 8259), so the other side normally reads them that way — that part is inferred; their implementation was not
read.

**Why:** When matching struct fields, `encoding/json` prefers an exact match but also accepts a case-insensitive
one (the `encoding/json` documentation). That leniency is convenient for reading your own configuration, but when
reproducing someone else's check it makes yours looser than theirs.

**How to apply:**
- For a reader that reproduces another party's check, decode into `map[string]json.RawMessage` first, take the
  known names by exact match, and only then decode into the struct.
- A check that drifts stricter than the other side's is tolerable; one that drifts looser passes locally and fails
  there — the very failure it was meant to catch beforehand. Treat the reader's leniency as part of the check.
- Put a document whose member names differ only in case into the tests.

Source: the document check of an MCP OAuth bridge (2026-12).

### Numbers read leniently and summed as floats can reach +Inf, and Go's `json.Marshal` then refuses the whole report — bound them where they are read, to what the writer can write

**Symptom:** An aggregating tool began to read a time field (milliseconds) from records another program writes. So
that a drifting type would not cost the whole record, it accepted anything that read as a number, checked only that
the value was above zero, and summed the values as `float64`. A file holding 300 records with `1.7e308` in that field
made the sum +Inf; `json.Marshal` returned `json: unsupported value: +Inf`, and not one character of the report came
out. The previous version, which did not read the field, printed its report from the same input. The independent
verification before the release found it (measured, 2026-12, Go 1.27).

**Why:** A JSON number has no limit on its size, and Go accepts any that fits a `float64`. Each value is finite and
the sum still overflows. `encoding/json` cannot write ±Inf or NaN, and it does not drop the field: it fails the whole
document (Go's documentation: `Marshal` returns an `UnsupportedValueError`; the message is the measurement above). The
failure of one broken file becomes the size of the whole report. It is the disproportion of "Do not bind another
party's display scalars to a strict type — one field's type drift makes the whole document unreadable", on the
writing side instead of the reading side.

**How to apply:**
- Bound a leniently read number **where it is read, to what the writer can write**. In the case above: one or more,
  and within an `int64` (the writer records a measured time as `int64` milliseconds and leaves the field out when it
  did not measure — read in the writer's code). A value outside the range is treated as "not measured", and the
  record itself is still counted.
- The upper bound is also the reason the sum cannot overflow. With each value at most the `int64` limit (about
  9.2e18), no real number of records reaches the `float64` limit (about 1.8e308) (arithmetic).
- In the test, plant many odd values, not one, and check that **the report can be passed to `json.Marshal`**. With
  one value the sum stays finite and nothing overflows (arithmetic).
- A change that starts reading a new field can make the tool fail on input the previous version handled. For each
  field added, check that input broken in that field alone still produces a report, as it did before.

Source: the pre-release verification of a tool that aggregates agent transcripts (2026-12).

## Data retention

### A retention period is not a retention depth — ingestion lag eats into what you keep

**Symptom:** Intending to keep 400 days, a partition expiration of 400 days was configured; only
399 days were actually queryable. On top of that, of the 450 days of history the source backfilled,
the oldest 50 days vanished as they landed. **Neither produced an error or a warning.**

**Why:** The retention window is bounded at both ends. The old end is "today − expiration", which
the lifecycle setting deletes. The new end is "today − ingestion lag", which the source has not
published yet. Expiration only moves the old end, so:

```
days actually retained = expiration − ingestion lag + 1
```

For data that arrives 1-3 days late, such as daily rollups, you are always short by the lag. And
when a bulk historical load (backfill) lands in a destination that already has an expiration, the
**oldest partitions expire as fast as they arrive**. Both the load and the deletion are behaving
correctly, so nothing surfaces as an anomaly.

**How to apply:**

- When the retention depth is a requirement, set the expiration to **"days you want + ingestion
  lag"**. If the lag varies, budget for the worst case.
- **If the oldest surviving day equals "today − expiration" exactly, you are deleting it yourself,
  not hitting the source's limit.** A source-side limit leaves the oldest day on a date unrelated to
  your setting, and it does not advance as days pass. Your own expiration makes it advance by one
  day, every day. That is how you tell them apart.
- **Do not set an expiration until the backfill has finished** (or set it above the maximum the
  source can deliver, then wait). A load can take days, and its intermediate state looks sparse and
  broken. Raising the expiration afterwards does not resurrect what was deleted.
- **A default expiration only applies to objects created after it is set.** The one clean moment is
  right after creating the container and before any content exists. Miss it and you must enumerate
  the existing objects and set each one — anything you miss grows without limit.
- **Do not govern a container holding data with different lags by a single default.** When
  per-event data (lag in minutes) and daily rollups (lag in days) share a container, only the
  latter comes up short.
- An expiration promises "delete anything older than this", not "keep this much". It rolls: one day
  drops off the tail every day, and depth never accumulates. Where long-term retention is an
  obligation, provision a separate tier that is never deleted, alongside the expiring hot tier. The
  hot tier's expiration is a setting about query speed and cost, not about preserving evidence.

Origin: retention design for an audit-log export into a data warehouse (2026-09).

### When a reader keys records by path and offset, do not move existing files — only new records go to the new place

**Symptom:** A resident agent's records moved from the project's directory to a `worker/`
subdirectory below it (2026-12, nagent). A separate tool that totals usage keys each record by
its **path relative to the sessions root and its byte offset**, walking the root recursively (read
in that tool's README). Moving existing files would have it ingest the same records again under
new keys, counting them twice. Removing records after a period loses nothing as long as it ingests
within that period: it keeps the rows it has ingested (its README: rows are never deleted).

**Why:** The reader's key is bound to your files' names and places; to it, a moved file is a new
record appearing.

**How to apply:**
- When the place changes, put only new records in the new place; leave the existing ones.
- Before changing it, count the readers in the organization and read how each builds its key
  (without changing their repositories).
- When choosing a removal period, consider the readers' ingest interval and say so in the user
  documentation.
- A field added to a header does no harm to a reader that ignores unknown fields; raising the
  schema version can make an older version refuse the new records outright.

## Config files

### Read hand-written JSON/TOML with strict decoding

**Symptom:** A user's config contained a field-name typo (`callbackSchema` for
`callbackScheme`); default Unmarshal silently ignored it and fell back to the
default value. "I specified HTTPS but it comes as http" took real time to trace.

**How to apply:** For user-authored config: Go `json.Decoder` +
`DisallowUnknownFields()`, Python pydantic `ConfigDict(extra="forbid")`. Add one
test that a typo field is rejected.
**Machine-generated data is the opposite — plain Unmarshal** (old fields must be
ignored for backward compatibility; see the machine-local-ID entry). The
distinction matters.

### After making config decoding strict, find the callers that load it best-effort

**Symptom:** the organization's TOML loading moved to a decoder that refuses unknown keys
(27 repositories, 2026-11). In image-forge, most subcommands loaded the config at start with
`if conf, err := config.Load(); err == nil { … }` only to apply `models_dir`. With strict
decoding, one unknown key discarded the whole config, and `models gc` or `models rm` **silently
worked on the default models directory**. While decoding was lenient this happened only on a
syntax error.

**Why:** "use it if it loads" treats the error as rare. Strict decoding makes errors more common,
and an error that is thrown away turns into a silent fallback to defaults. Checking that the loader
returns its error proves nothing if the caller drops it.

**How to apply:**
- Before making decoding strict, find every caller that loads the config as `err == nil {` or
  `_ = Load`.
- Ask what happens when it carries on with defaults. If that changes where data goes or what is
  deleted, stop there (exempt only what does not depend on the config, such as `version` or `help`).
- Add one test: with an invalid config, the dependent subcommands stop and `version` still answers.

### Changing a "where to store" setting does not move already-persisted absolute paths

**Symptom:** Installed asset files were moved to another volume and the setting
that selects the storage directory (`models_dir` / `output_dir` / `cache_dir` …)
was repointed at the new location. The **registry / index / manifest recording an
absolute path per file** kept the old one, leaving every existing entry aimed at
a directory that no longer exists.

**Why:** A storage-directory setting only decides where files will be written
**from now on**; it never touches records already written. The two are separate
facts, even though the user sees a single "where my models live".

**How to apply:**
- The moment you add a "change the storage directory" setting, design "how do
  existing entries move" with it. Document the migration in the README as three
  steps: move the files → change the setting → run reconcile.
- **Ship a reconcile command alongside it.** Dry-run by default, `--apply` to
  write. Rewrite a path **iff** the recorded path does **not** exist **and** a
  file of the same basename **does** exist in the new directory. Never touch a
  path that still resolves (a user deliberately spreading assets across
  directories keeps them). Report entries with no candidate as unresolved —
  never guess.
- A `--to DIR` override of the target directory makes the command **its own
  undo**: re-run it pointing at the old directory.
- Reconcile rewrites records only — it **never moves bytes** (that is the user's
  `mv`). Dry-running before the files move correctly reports everything as
  unresolved.
- **Do not rebase implicitly at load time.** Resolving by basename can silently
  grab an unrelated same-named file, and the on-disk records keep disagreeing
  with what the process actually used. State that repairs itself invisibly is
  harder to reason about than state that reports its own breakage — prefer an
  explicit command plus honest listings.
- Centralize enumeration of the recorded file fields in one place (a
  `fileRefs()`-style accessor returning get/set per field). If listing,
  existence-checking, and rewriting each walk the struct separately, adding a
  field will be honored by one caller and missed by another. Inject the
  existence check as a function and all of it tests against a synthetic FS.

### Listings, pickers, and catalogs must verify that referenced files exist

**Symptom:** The installed-items listing read the registry and **never stat'd the
files**, so every entry showed as installed and healthy even with the referenced
files absent. The CLI table, `--json`, the MCP tool, and the GUI management
window all shared the same unverified view, so the first code to open a file was
the first to fail — with a stale path. The user-visible symptom ("the manager
sees my items, but using one fails") points nowhere near the cause.

**Why:** Unverified state was presented as fact. No layer checked that the source
of the display (the records) and the truth (the disk) still agree. Missing path
reconciliation and missing existence checks are **two independent defects**;
together they postpone discovery until run time.

**How to apply:**
- Stat the referenced files before returning a listing. Surface absence in the
  row (a `STATUS` column, plus a footer naming the missing files and the command
  that fixes them). An unmounted external volume is the same shape — the files
  are not gone, but the listing must not claim they are there.
- Return a **list of missing paths** (`missing_files`) to front-ends, not a
  bool — it lets them explain the cause. Omit when empty, and **treat a missing
  key as healthy** so older clients keep working.
- **Front-ends keep unloadable entries out of the picker but leave them in the
  management view** (invisible means unfixable and undeletable), with text
  explaining why they vanished. Anything shown as available must be loadable.
- Reject early in the runtime resolution layer too, naming the missing file, the
  current setting, and the remedy command. Never surface the underlying
  library's low-level error as-is.
- Build listings from a **single shared view** and the CLI, JSON, MCP, and GUI
  are all fixed at once; per-surface views let the check be forgotten again.
- Cost is O(files) stats per invocation. Missing or unmounted paths fail
  immediately with ENOENT, so the degenerate case is the fast one.

### On macOS, search both Application Support and ~/.config for the config file

**Symptom:** a user put their credentials in `~/.config/<app>/config.toml` while
the app looked only in `~/Library/Application Support/<app>/`, and it went on
reporting "no credentials".

**Why:** two conventions coexist on macOS, and CLI users reach for `~/.config`
there as everywhere else. **A config file that exists and is silently never read
is far worse than one reported missing** — its existence convinces the user the
setup is done.

**How to apply:**
- Read from a search list in priority order: `XDG_CONFIG_HOME/<app>` →
  `~/.config/<app>` → `~/Library/Application Support/<app>`; first hit wins.
- The canonical *write* location can stay Application Support. Only the config
  path forks — keep the data directory (database and so on) single.
- **Have the diagnostic command print which file it read, and list the paths it
  searched when there is none.** That is the one thing that makes this class of
  accident diagnosable at a glance.
- Tests must override **both** `HOME` and `XDG_CONFIG_HOME`; overriding one lets
  the developer's own real config leak in and break the test.

### A persisted verdict needs a path to be re-decided

**Symptom:** whether a device was in scope was probed once and stored as a
boolean. Correcting the classification logic **never reached the records already
classified**.

**Why:** it is the same failure as neglecting to migrate persisted settings, but
harder to notice, because the stored value was derived by us rather than entered
by the user — so fixing the logic feels like fixing the data.

**How to apply:** when persisting a derived verdict, always ship an explicit
re-decide command or control (`--reclassify` and the like), and document it as
the only migration path. If re-deciding is expensive (API calls, say), keep it
off the default path and make it deliberate.

### Reverting someone's settings: record what you observed, never what you intended

**Symptom:** A tool that changes another program's settings and offers to put
them back produces four failures that all look unrelated — it refuses to restore
a value the user had set by hand; it deletes a setting the user had set; after a
write that only half landed it accuses "something else" of changing the settings
and refuses to clean up; and it silently overwrites a change someone made
outside it. In menubar-spacer (macOS status-item spacing preferences, 2026-09)
an independent review found all four in one write layer.

**Why:** They are one defect. The backup record was built from what the tool
*meant* to write, while the read layer quietly reshaped what it *saw*:

- The record's "what we applied" field held the requested target. A write the OS
  honoured for one key only left the record describing a state the machine was
  not in, so the restore path — which compares the live state against that field
  to detect outside interference — classified the tool's own half-write as
  someone else's change.
- A plausibility range (0…64) was applied to values *read from the machine*. A
  hand-set 100 was captured faithfully and then rejected as corrupt by the very
  check meant to guard against corruption, leaving no in-app way back.
- Values were coerced to the type the tool understands. `defaults write -g
  SomeKey 8` without `-int` stores a **string**; read as an integer it came back
  as "not set", so a restore would delete a key the user had set. A float was
  truncated.

**How to apply:**
- Fill every field of the record from a read-back, never from the request. After
  writing, re-read and re-save; the record must describe the machine even when
  the write went wrong.
- Validate a record when you **decode a file**. Never validate a value you
  **observed on the machine** — a range check there refuses exactly the users
  whose settings are furthest from default, which is who needs restoring most.
- Keep a value you cannot interpret verbatim (a property list blob, a raw byte
  string) and write it back unchanged. Model it as its own case so nothing can
  confuse "a value I don't understand" with "no value".
- Treat a state where each key holds either the original or the last observed
  value as yours to clean up. Anything else is outside interference — and then
  undo refuses, while an explicit new request proceeds but reports what it
  replaced. Refusing an explicit request is obstruction; undoing over an
  unexplained state is destruction.
- Store the way back before the first write, hold an exclusive lock across
  read → decide → save → write, and read the live state inside that lock. Two
  copies of the tool otherwise record a state the tool itself produced as the
  user's original.
- Move an unreadable record aside instead of deleting it, and only after a write
  actually happened. The read may have failed transiently, and its bytes may
  still be readable by a person.

### A key that is present is a value that was given — do not read `""`, NaN or a sentinel as "not set"

**Symptom:** One tool's independent review turned up the same kind of defect in three places.
(1) `base_url = ""` in the config file was skipped, line and all, by a loader written as
`if v != ""`, and the default URL was used without a word. (2) TTLs and the timeout were read
with `strconv.ParseFloat` and refused on `x <= 0`; `NaN` makes every comparison false and went
through, and `Inf` or `1e300` overflowed `time.Duration`. (3) The CLI's `--min-cvss` used a
default of `-1` as its "not given" sentinel, so `--min-cvss -1` was not refused as out of
range, and an unfiltered list came back as if it had been filtered.

**Why:** All three infer from a value's content whether it was given. Whether it was given is
a matter of **presence**, not of value. When the inference is wrong, what happens is not a
refusal but silence, and the user believes the setting took effect — the same defect as a
config loader that silently ignores unknown keys.

**How to apply:**
- Read config file keys **by presence** (`if v, ok := section[key]; ok`). An empty string goes
  on to the validator and is refused by name. Only an environment variable may read "" as
  unset (emptying one is the usual way to clear it) — say so in a comment.
- Accept a number **inside its range**: `if !(f > 0 && f <= max)`. The negated `f <= 0` lets
  NaN through. Derive the upper bound from what the type can hold.
- Ask `flag.Visit` whether a CLI flag was given. Do not compare against a sentinel: a
  sentinel is a value the user can type.
- When a limit in the config and a limit in the engine are one fact — a page ceiling — and
  neither package can import the other, tie them in a test that imports both. Clamp a
  configured default that exceeds a tool's ceiling; refuse only a value the caller sent.
- The same trap runs the other way. **For a key with a registered default
  (`UserDefaults.register(defaults:)`), let the user choose "none" by storing a value that means
  none — never by removing the key.** The registration domain is the fallback used when the app
  domain has no value (Apple's documentation), so removing the key brings the default back. Make the
  "none" value one the user's normal input cannot produce (instant-translate's shortcut: a combo
  with no modifiers, while recording always requires one, 2026-09), and do not name it `none`, which
  reads as `Optional.none` wherever the type is optional.

### Do not build a cache key by joining parts with a separator — hash length-prefixed parts, and do not fold case

**Symptom:** A result cache built its keys as `kind + "_" + vendor + "_" + product`. The tokens
may contain `_`, so vendor `a` + product `b_c` shared a slot with vendor `a_b` + product `c`,
and the second query was answered with the first one's result. Lower-casing the key to make it
a safe file name merged identifiers that differ only in case (vendor advisory IDs mix case).

**Why:** Joining is injective only while no part contains the separator. How the character set
the input gate allows relates to the separator breaks silently the day the gate is loosened.

**How to apply:**
- Build keys in one function only. Feed each part to a hash **length-prefixed**
  (`len:part|`), and use `kind` plus the head of the digest as the file name. Never join by
  hand.
- Normalize a part (lower-case it, say) only where you have **confirmed** that upstream treats
  that identifier case-insensitively.
- Keep a test of the pairs that would collide: a split across the separator, an empty part, a
  difference in case only, another `kind`. Check through the engine as well that the second
  query reaches upstream.

### A list in the global config applies to every project — a refusal that depends on this session skips, not stops

**Symptom:** with `write = ["~/notes"]` in the global file, starting under `~/notes` stopped with "contains the project", and a path on an unmounted volume stopped every start in every project (found from the code by lagent's design review; the note and the continued start were confirmed live after the fix).

**Why:** "the operator typed it, so a refusal stops the start" is the reasoning of a flag typed for this run. A config file is written once and applies to every project, so a refusal that depends on the current project or on what is mounted now does not mean the entry is wrong.

**How to apply:**
- Separate by type "the path itself is invalid" from "this session's circumstances" (missing, not openable, holds the project, already covered).
- From the config, skip the second kind with a note; from a flag, stop. A path invalid wherever you start, such as `/` or the home, stops either way.

### A config file that is named and absent is an error — "absent means empty" is for the default location only, and one place turns an empty name into the default

**Symptom:** In an agent runtime (2026-12) the function that reads the configuration reads an absent file as an empty configuration, for the use where the environment alone is a whole configuration. A path named with `--config` went straight to that function. Three things were measured.

- Where the environment was a whole configuration, a mistyped `--config` started the session on the defaults and the environment without a word. The model, sandbox and approval settings the operator chose were not in use.
- Where it was not, the start stopped on an error about the content of the configuration (no profile). The cause was the path.
- In the spec handed to a child process, an empty "configuration path" meant "the default location". One kind of child turned the empty name into the default location before reading; the other handed it to the reading function as it was. The second never read a config file and failed every time, across five versions. The failure fell on the safe side (held), so nobody noticed.

**Why:** "An absent file is empty" is right only of the default location, which nobody named. A named path that is not there is a mistyped path. And "an empty name is the default" was a promise of the callers, not of the reading function: to that function an empty name is an absent file, and both become empty without a word.

**How to apply:**
- Check that a named path is there before reading, and make its absence an error that names the path. Keep "absent means empty" in the reading function for the default location.
- Put "named → check it is there" and "empty → the default location" in one function, and send every entrance that takes a configuration path through it (a flag, a subcommand, a spec handed to a child). `grep` the calls that pass a path straight to the reading function and check that none passes anything but the default location.
- Refuse a flag given an empty value (`--config "$VAR"` with the shell variable empty), which is not the same as no flag. Ask the flag parser whether the flag was given; an empty value alone does not tell the two apart.
- Do not write the refusal of an empty value flag by flag: apply it at the command's entrance, to every string flag that was given. After one flag was corrected the same shape was left in the others (an empty prompt flag fell into the interactive mode without a word; a finding of an independent verification, 2026-12). A check at the entrance also covers the flags added later.
- In a compatibility note, do not write "drop the flag for the same behaviour". Where a file exists at the default location, it is then read. Only an empty file gives the same behaviour (a finding of an independent verification).

### A command that asks the configuration one thing does not load the whole of it and drop the error

**Symptom:** In the same runtime, the command that shows a project's trust state uses only the configuration's list of trusted projects. It loaded the whole configuration with the function a start uses, and on an error went on as if the list were empty. Measured: on a file with a syntax error or an unknown key, on a directory and on a file it could not read, it answered "undecided" without a word. The same held for a file that is right and is not a whole configuration by itself (the model named by a flag of the start). The command does not take that flag.

It did not read the setting that turns content comparison off either (a start then compares nothing), so it showed "changed files are not loaded", which does not happen (a finding of an independent verification).

**Why:** Whether a configuration loads is decided by the file, the environment and the flags of that start together. A command without those flags that borrows the same judgement calls a configuration a start accepts "not loadable". Dropping that error drops the one value it wanted along with it.

**How to apply:**
- Keep a separate reading that decodes the file alone, strictly (no environment, no flag, no validation), and let the command take only the values it needs from it. A file that does not decode stops the command with the error a start gives of that file.
- Do not stop on every error of the whole load: the command would refuse a configuration that a start completes with a flag. Which form is right depends on whether the command has the means to complete it.
- If the command describes what a start does, read every setting that changes what a start does, by the same reading. One setting left out, and it shows something that does not happen.
- `grep` the places that drop a load error with `err == nil &&`, and sort each: does dropping it give a silent wrong answer, or a harmless default such as the language of the messages.

## Filesystem

### Never read volume free space from volumeAvailableCapacityForImportantUsage alone

**Symptom:** a macOS app that runs a pre-flight free-space budget check before
extraction (ZIP-bomb defence) refused **every** extraction onto an SMB share
with "insufficient space — required: 414 MB / free: 0 KB". The server had over
3 TB free.

**Why:** `volumeAvailableCapacityForImportantUsage` (the purgeable-aware
"effective free space") only answers for local APFS volumes; on network mounts
(SMB/NFS) it returns **0, not nil**. Because a value "came back", taking it at
face value misreads 0 as a full disk. The statfs-backed
`volumeAvailableCapacity` reports the real figure on network filesystems.

**How to apply:**
- Accept the important-usage key **only when it is positive**; treat 0 or
  negative as "no answer" and fall back to `volumeAvailableCapacity`. When both
  answer, take the larger (on local APFS that is the purgeable-aware one).
- A genuinely full disk still refuses after the fallback — statfs reports ~0
  there too, so the safety property survives.
- When neither answers, skip the check rather than fabricating a figure.
- Extract the decision into a pure function and unit-test it
  (`(0, 3TB) → 3TB`, `(0, 0) → 0`, `(nil, nil) → nil`).

### Replace-by-rename drops the file mode — leaving it to the call site is how one call site gets it wrong

**Symptom:** A helper that replaced a file safely (write a temp file, rename it into place) took
the new file's permissions as a parameter. It had two callers: one passed the stat'd mode of the
existing file and was right, the other passed a literal `0644`. Through the second, every
overwrite dropped the execute bit off scripts and widened `0600` files to `0644`.

**Why:** Rename installs a new inode, so the mode is lost unless it is carried across
deliberately. Making that the caller's job turns it into a convention — "pass the right mode
every time" — and conventions break.

**How to apply:** Have the replacing function itself lstat the name it is replacing and inherit
that mode. Demote the parameter to "the mode for a file that does not exist yet", or remove it.
Apply a preserved mode with `chmod` on the open descriptor, since `OpenFile`'s mode is masked by
umask. But **respect umask for a file that did not exist** — forcing the default past it widens
files under a restrictive umask, which is the same defect pointed the other way. Inherit only
the mode of the name being replaced, never a symlink target's.

### A CLI that builds its output in memory should write it in place, as a shell's `>` does — write-and-rename works against the user's files

**Symptom:** a CLI that turns mermaid into PNG (mermaid-to-png, 2026-11) placed its output by writing a temporary file
beside it and renaming it in. An independent review found: a read-only destination silently replaced, `0600` widened to
`0644`, the umask ignored, a symbolic link replaced by a regular file while its target stayed old, a hard-link pair
split, and `-o /dev/stdout` failing as it tried to create a temporary file in `/dev`.

**Why:** replace-by-rename exists so that a crash never leaves a half-written file, and it discards the replaced name's
inode, mode, links and write-permission check all at once. A CLI user names the output with `>` in mind, and behaviour
that differs from it shows up as a defect. When the content is complete in memory before the file is opened, only the
disk itself can fail midway, so the rename buys little.

**How to apply:**
- If the output is complete before the file is opened, write it in place with
  `OpenFile(path, O_WRONLY|O_CREATE|O_TRUNC, 0666)`: the umask, an existing file's mode and links, and the refusal of a
  read-only file all behave as with `>`. A failure while writing leaves the output unusable, as with `>`; document it.
- Rename is for files and settings other processes read at the same time (see "Replace-by-rename drops the file mode"
  above and "Place marker/flag files other processes read with temp+rename" below).
- When the output is standard output itself (`/dev/stdout`), write through the open stream instead of reopening it —
  `os.SameFile(stdout.Stat(), os.Stat(path))`. Reopening can truncate, on Linux, the file `>>` appends to.
- Refuse an output that is the file a redirected standard input reads (`-o d.mmd < d.mmd`), comparing only regular
  files: `/dev/null` or a terminal is not overwritten by a write, and comparing them refuses legitimate runs.

### Go's `flag` stops at the first non-flag — agents write `file -o out`, so resume parsing after each file name

**Symptom:** in the same CLI, `mermaid-to-png d.mmd -o x.png` was a usage error ("one input at a time (got 3)",
2026-11). The bundled skill said only that `-o name.png` names the output, not where it goes. Agents tend to put the file
name first and fail on their first try.

**Why:** the standard `flag` package stops at the first non-flag argument; everything after it is positional.

**How to apply:**
- Take one positional argument at a time and `fs.Parse` the rest again. Everything after `--` is a file name.
- Recognising `--` as "the previous argument was `--`" also reads the value in `-o --` as the separator. If that only
  produces a refusal and never a wrong write, accept it and document it.
- Return usage errors before reading any input; pin it in a test with a standard input whose `Read` calls `t.Error`.

### Read the working directory from the kernel, not `$PWD` — one directory becomes two spellings

**Symptom:** In a Go agent, resuming a session in the directory it was
recorded in failed with "belongs to <path>, not <path>" — two paths that
print the same (2026-11). The path had Japanese voiced kana: the record
carried the on-disk spelling (decomposed, NFD, 121 bytes), this run the
spelling an input method typed into `cd` (precomposed, NFC, 115 bytes).
The same cause made the state directory's owner marker report a
collision and hid the trust and allowlists a config file kept keyed by
the path.

**Why:**
- Go's `os.Getwd` returns `$PWD` whenever `$PWD` names the current
  directory. Its spelling is whatever the shell was given, not the one on
  disk. `filepath.EvalSymlinks` also keeps the spelling it is given.
- macOS (APFS) treats NFC and NFD as one name: `stat` finds either, and a
  Seatbelt `subpath` rule matches across spellings. Only string
  comparison disagrees.
- The kernel's `getcwd` (`syscall.Getwd` in Go) returns the on-disk
  spelling (measured with a throwaway directory created in each spelling
  and entered in each).

**How to apply:**
- Read a path that stands for a project or workplace from the kernel,
  not `$PWD`. Keep one function that does it and refuse every other
  `os.Getwd` with an architecture test.
- Never write a path comparison as an operator (`==`,
  `strings.HasPrefix(p, base+"/")`). Put equality, containment and the
  relative path in one package, as a pure function that cleans both
  sides and normalises them to Unicode NFC before comparing. Route record
  keys (transcripts, state markers, config tables, paths hand-written in
  a config file) and containment checks (is this inside the project)
  through it, and refuse a raw prefix check with an architecture test —
  six packages each had their own copy of it.
- Do not fold case: on a case-sensitive volume those are two
  directories, and folding hands one's trust to the other. Unicode form
  is always one name on APFS/HFS+.
- Do not match by file identity (`os.SameFile`). It was the first
  implementation and was replaced after the pre-release review: it needs
  both paths to exist, cannot answer containment, stats every record (a
  network volume that no longer answers stalls each call), and follows a
  recorded path that has since become a symlink, so the link's target
  inherits the record's trust.
- Send writes to the entry that already exists, so one directory never
  gets two tables; records written before the fix in the other spelling
  are found without rewriting anything.
- When measuring, remember your own `cd` spelling changes the condition
  under test (`env -u PWD` aligns it with the kernel's).

### A path in hand is not text — do not feed it back through a grammar that finds paths in text

**Symptom:** a `/show <path>` command put an `@` in front of its argument and handed it to the
`@reference` parser used for chat input. That parser ends a reference at the first space,
correctly, because it reads running text. `/show Screenshot 2026-09-21 at 10.00.00.png` — what
macOS names every screenshot — looked for "Screenshot". The command's own test passed a fake
resolver, so it proved only that the spaces survived *to* the layer that lost them.

**How to apply:** give the resolver an entry point that takes a path, and let the text grammar
call that, not the other way round. Accept what a terminal delivers — one pair of quotes, or
backslash-escaped spaces, which is what dragging a file into the window types — and expand
nothing.

### A relative path in a configuration is resolved by the process that reads it, not where it was written — it passes in a session and is invalid in a resident process

**Symptom:** a runbook drafted by a model in an interactive session had `project = "."`. The session's checks
passed and it was saved. When a resident process started at `/`, launchd's default, read the same file, `.`
was `/`, the check failed, and the whole set of runbooks became invalid (2026-12, measured on macOS).

**Why:** a relative path has meaning only together with the working directory of whoever resolves it. When two
processes read one configuration, passing in one does not mean passing in the other.

**How to apply:**
- Where several processes read a configuration, **refuse relative paths in the check at load**. At an entrance
  that knows where it was written (a draft in a session), write them out as absolute paths before saving.
- When trying a resident process by hand, `cd /` before starting it: that is the condition launchd gives.

### On APFS, a loop renaming a directory slows every open of a file on the volume — a slow walk may not be the walk's fault

Measured on macOS 27 (APFS, 2026-11): while one process renames a directory back and forth as fast as it can (about 8,000 renames a second), every open of a regular file on the same volume — by any program — waits for a gap in the renames, about 155 ms each time. A walk of 201 files took 30 s against 8 ms, and `cat` of one file took 0.15 s. The directory renamed can be anywhere on the volume. Not slowed: listing a directory, `fstatat`, opening a directory, reading from a file already open. A loop renaming a *file* has no such effect. Read-only, write-only and event-only opens wait alike. The opens that wait pass together at the same gap: the same files opened 32 at a time took 1.1 s. At one rename every 100 ms there is no measurable effect. The kernel cause was not determined.

**How to apply:** before bounding or parallelising a slow file walk, check whether something on the machine is renaming directories; the slowness is the system's, and making one walk faster leaves every other reader as slow. Any timeout derived from "an open takes microseconds" has to survive this: a sandboxed process that may rename a directory can slow everything that opens files, including the checks that are supposed to confine it. Record it as an accepted limit with its reason, rather than building on how the system happens to release the waiting opens, which no document states.

Origin: found while testing a skill-digest walk in two agent runtimes (2026-11).

### On macOS, creating one name with `openat(O_CREAT)` from several callers at once fails some with ENOENT — open a shared lock file by path

**Symptom:** writing to a runbook set, the set's directory was opened with Go's `os.Root`, and its lock file created with `root.OpenFile(".lock", O_RDWR|O_CREATE)` and then `flock`ed. In a test where 8 goroutines saved at once, some failed with `openat .lock: no such file or directory`.

**Why:** measured (macOS 27.2.1). Eight callers opening the same name at once with `openat(dirfd, name, O_RDWR|O_CREAT)` (no `O_EXCL`) failed with ENOENT 800 to 1,300 times in 1,600 — in C and in Go, in `$TMPDIR` and in `/private/tmp` alike. `open(path, O_CREAT)` by path failed 0 times. `os.Root.OpenFile` uses `openat`, so it fails the same way. Creating unique names with `O_EXCL` (temporary files, names from the time) is not affected: no two callers create the same name.

**How to apply:**
- A shared file that several processes or goroutines create if missing and open (a lock file) is opened by path with `os.OpenFile`. If it must go through `os.Root` or `openat`, retry ENOENT.
- A test of saves at once (8 goroutines or so) shows it; a single-caller test does not.

### Go's `os.Root` follows a link that points inside the root even with `O_NOFOLLOW` — `Lstat` a file that can be swapped, then open it and check it is the same file

**Symptom:** a runbook set was opened with `os.Root`, and its version files read with `root.OpenFile(name, O_RDONLY|O_NOFOLLOW)`. A link to another file of the set read as the file it pointed to. `O_NOFOLLOW` had been taken to refuse links.

**Why:** measured (Go 1.27.4, macOS 27.2.1). In one directory, a link `b` to `a` and a link `c` to a place outside the root were opened with `root.OpenFile(…, O_RDONLY|O_NOFOLLOW)`. `b` opened and read `a`'s contents; only `c` was refused, with `path escapes from parent`. Opened by path, `os.OpenFile(…/b, O_NOFOLLOW)` was refused with `too many levels of symbolic links`. What `os.Root` guarantees is that nothing leaves the root, not that no link is followed: it resolves links inside the root itself, so `O_NOFOLLOW` on the last component has no effect.

**How to apply:**
- A file that can be swapped from outside (a record other processes also write, runbooks in the user's directory) is checked to be a regular file with `root.Lstat`, opened with `root.OpenFile`, and the opened file's `Stat` compared with `os.SameFile`. If they differ, it was swapped in between: refuse it.
- Write two tests: one with a link that points inside the root, one that swaps the file between the `Lstat` and the open. A test with only a link pointing outside passes because `os.Root` refuses that by itself, and never sees this hole.

### In a file appended one entry at a time, a last line without its newline was being written when the writer stopped — handle that line alone, and write the file again to end in a newline before appending

**Symptom:** the watch of an MCP server that uses Slack as a bot (2026-12) appended notices not yet delivered to a JSON Lines queue file, one at a time with `fsync`. The first version set the whole file aside if any line did not read. The independent verification before release found that a stop in the middle of a write leaves a cut last line, and that this alone set aside every undelivered notice. After the fix, the second verification found that if the rewrite dropping the cut line fails, the file still ends in it; the next append joins onto it and makes a broken middle line, and the next start sets the whole file aside after all.

**Why:** appending can break only the last line, and whether it ends in a newline tells it apart. A middle line that does not read is another kind of damage, and that one may cast doubt on the whole file. But appending while the cut line is still there turns a broken last line into a broken middle line, and the two can no longer be told apart (inference; the cut line, the failed rewrite and the failed append were each reproduced in tests).

**How to apply:**
- When reading, keep a last line without its newline if it reads and drop it if not. Either way, write the file again so it ends in a newline (temporary file, then rename).
- When an append fails, cut the file back to its length before the append. When the cut-back or the rewrite fails, set a flag and write the whole file before the next append.
- Append to the file before acknowledging to the sender. A dropped line was then never acknowledged, so the sender sends it again or a read-back finds it.

### A number chosen again after setting aside a broken counter file is written at once — waiting until the number is next used loses it when the process stops without using it

**Symptom:** the same watch kept the number of its notices in `seq.json`, written just before a number was given. When `seq.json` could not be read, a fix went on from the current time in milliseconds, past any number given before. The second independent verification found that the value lived only in memory and the unreadable `seq.json` had been set aside, so a stop before sending anything made the next start look like a first start with no `seq.json`, and the numbers went back. The test restarted only once.

**Why:** setting a broken file aside also removes from the disk the fact that it was broken. Until the new value is written, the disk cannot be told apart from a first start (inference; reproduced with a test that restarts twice).

**How to apply:**
- Write a value chosen again after setting aside broken state at once, where it is set aside, not when it is next used.
- Test it by starting from the broken file, stopping without doing anything, starting again, and then using a number. A test with one restart does not see the gap.

## OAuth

### Treat refresh-less tokens as non-expiring — never fabricate an expiry

**Symptom:** When the token exchange returned no `expires_in`, the code invented
"now + 1 hour". The provider (Slack with token rotation disabled) actually issues
non-expiring tokens, so after an hour the "expired + no refresh" state killed a
perfectly valid token and forced hourly re-login.

**How to apply:**
- No `expires_in` + no `refresh_token` → store `expires_at = 0` (unknown) and
  use the token as-is. Detect real revocation via upstream **401** and error
  there.
- Only with no `expires_in` + a `refresh_token` present is a probe value ("check
  again in an hour") reasonable.
- "`expires_at` exactly save-time + 1 h" is the tell of a fabricated expiry.

### When several processes use one login, renew under a file lock after reading it again — do not keep the refresh token in memory

**Symptom:** An MCP client starts each stdio server as a child process per session or window, so six bridges per server for the same server were the normal state. Each process kept the refresh token it read at start-up and renewed with it. Against a server that issues single-use (rotating) refresh tokens, after the first process renewed, the others presented the spent token and got `invalid_grant`. A server that revokes the whole grant when a spent token is presented again (reuse detection) killed the stored login too. A provider that does not invalidate used refresh tokens showed no failure at all with the same set-up, so the symptom looked like one provider's bug. It shows up most after a period of disuse because every process reads the same `expires_at`, all expire together, and all go to renew within seconds.

**How to apply:**
- Treat the stored file as the authoritative copy of the login and what a process holds as a copy of it. When a renewal is needed, take an exclusive lock on a separate file (`<file>.lock`). If the file is replaced by renaming over it, a lock on the file itself stays behind on the old file at each replacement, so do not lock the file itself. Under the lock, read the file again and decide: adopt another process's renewal, renew with the newest refresh token in the file, or — if the file is gone — treat it as logged out and stop. Never delete the lock file.
- If the wait for the lock has a limit, fail the request when it passes; do not "renew without the lock". Waits add up behind each holder in turn, so whatever the limit, a slow server still sees the same refresh token presented twice at once. Only where the lock file cannot be created at all (a read-only directory, an OS with no locking) — where no process can coordinate — warn and renew as before.
- After a renewal whose result could not be saved, memory is newer than the file for as long as the file is unchanged. An implementation that always reads the file again sends a spent token even with a single process running.
- Rewrite the file for login and logout under the same lock too. Otherwise a renewal of the old login in progress overwrites the new login, and a deleted login is written back. A new login is then also picked up by running processes at their next renewal.
- Remember the access token a 401 rejected, and do not adopt it while it is still in the file.
- In the concurrency tests, have the test server delay its first answer; otherwise they can pass without the lock, depending on timing. Check once that replacing the lock with a no-op makes them fail.

Origin: an MCP bridge between stdio and HTTP (2026-11, from a user's improvement proposal).

### Some providers reject http:// loopback redirect_uris

**Symptom:** RFC 8252 recommends `http://127.0.0.1:<port>/callback`, but some
providers' app-registration UIs flatly reject non-`https://` URIs (not a spec
violation — the RFC binds clients, not providers).

**How to apply:** Provide an HTTPS loopback path:
1. Generate an ephemeral self-signed cert (IP SANs 127.0.0.1 + ::1, DNS SAN
   localhost, ECDSA P-256, short validity, memory-only).
2. Wrap the TCP listener with `tls.NewListener`.
3. Use `https://localhost:<port>/callback` (some UIs also reject IP literals —
   use the DNS name).
4. Tell users the browser warning is expected — one click-through.

## Terminal & input UI

### Multi-line pastes leak into the shell under single-line reads

**Symptom:** An interactive prompt read one line via `bufio.Scanner`; pasting
multi-line text leaked the remaining lines to the shell, which **started
executing them as commands**.

**How to apply:**
- Use a multi-line read mode terminated by an empty line for interactive input.
- Offer `--input` to read long input from a file.
- Grow the Scanner buffer beyond the 64 KB default.

### Input-history navigation requires an "active" flag

**Symptom:** With ArrowUp/Down history navigation, pressing ArrowDown at
line-end during normal typing misfired the history logic and overwrote the input
with the (empty) draft — **the user's in-progress input vanished**.

**How to apply:**
- First line of the ArrowDown handler: return unless history navigation is
  active.
- Consume keypresses only while navigating; otherwise defer to the default
  behavior (cursor movement etc.).
- Generalization: any UI that "steals keys only in a particular state" (history,
  autocomplete, IME) must check the state flag first and pass everything else
  through.

### Fix mixed-language UI with a complete two-sided catalog + completeness test, not translation

**Symptom:** a CLI's interactive chrome (help, hints, dialogs) drifted into a
Japanese/English mix. Each string was added in whichever language the moment
suggested; none is individually wrong. Fixing the mix by hand does not last —
the next feature adds its strings in one language again. The problem is not a
bad translation but the absence of anything forcing both languages to cover
the same surface.

**How to apply:**
- Define ONE `Messages` struct — one field per string — with two complete
  per-language literals (gem-agent `internal/uitext`).
- **Make a reflection test fail on any empty field in either catalog.** That
  test is the actual fix: a new string either lands in both languages or
  fails CI.
- For fields containing `%d`/`%s`, also test that the fmt verbs match in
  order across catalogs (a mismatch compiles fine and breaks one language at
  runtime only).
- Resolve the language POSIX-style (first non-empty of `LC_ALL` →
  `LC_MESSAGES` → `LANG`, a `ja` prefix selects Japanese, `C`/`POSIX` mean
  English), once at startup — a mid-session switch bisects the scrollback.
- **Declare the out-of-scope surfaces up front**: grep-stable log-shaped
  lines, `--help` (CLI convention), model-facing text, and library error
  chains stay English. Translating everything puts a localized prefix on an
  English chain — the very mixing being removed.

### Marker/flag files read by other processes must land by temp+rename (os.WriteFile is create-then-write)

**Symptom:** a `.project` ownership marker written with `os.WriteFile` made
roughly half of all parallel same-project launches refuse startup as a
"path-escape collision". WriteFile opens O_CREATE|O_TRUNC — the file exists
EMPTY before the content lands — and a concurrent reader in that window sees
"owner = (empty)".

**How to apply:**
- Any marker/flag/small-state file another process may read gets written to a
  temp file in the same directory, then `os.Rename`d into place. Rename is
  atomic: readers see no file or the whole file — keep both states safely
  interpretable.
- **Treat an empty file as "unowned", same as absent, and let the next writer
  repair it** (tolerance for pre-fix crash leftovers).
- A residual check-then-write TOCTOU is acceptable when the file is a
  best-effort disambiguator rather than a lock — last rename wins; say so in
  a comment.

### Cloud-storage writers COMMIT on Close — abort by cancelling the context

**Symptom:** when `io.Copy` into a GCS upload failed mid-stream, the
cleanup-looking `w.Close()` **finalized the buffered partial data as the
complete object**. In a content-addressed store (hash names, nothing ever
deleted) the broken content now lives permanently under the correct name,
and dedupe serves it forever.

**How to apply:**
- For `cloud.google.com/go/storage`, Close means commit; an error-path Close
  is a partial commit, not a cleanup. **The documented abort is cancelling
  the context passed to NewWriter** — derive a per-writer
  `context.WithCancel`, cancel on copy error, then Close.
- Defend the name=content invariant itself: hash and upload from ONE file
  descriptor (re-opening by path loses to a rename-replace), and re-hash the
  upload stream with a verifying reader that fails before EOF if the file
  changed mid-upload. Design permanent stores as if a wrong entry can never
  be fixed later — because here it can't.

### exec cancellation kills only the DIRECT child — a pipe-holding grandchild blocks Wait forever

**Symptom:** an agent's shell tool (sandbox-exec → bash → python) hung
forever through both its timeout and the operator's Ctrl+C.
`exec.CommandContext` kills the direct child only; the python grandchild
survives holding the inherited stdout/stderr pipe, and `CombinedOutput`'s
internal `Wait` blocks until that pipe reaches EOF — **the timeout fired
and was then defeated**, and the later cancel wedged in the same Wait.
"The tool never responds" and "Ctrl+C does nothing" were two symptoms of
one hole.

**How to apply:**
- Any command that may spawn children gets all three: ① `SysProcAttr.
  Setpgid = true` (child leads a process group), ② `cmd.Cancel` sending
  SIGKILL **to the group** (`syscall.Kill(-pid, SIGKILL)`), ③ a
  `cmd.WaitDelay` of a few seconds — even a setsid/double-fork escapee
  cannot keep Wait from returning. The kill is best-effort; **the return
  is guaranteed** (one orphan is far cheaper than a hung session).
- Reproduce with `bash -c 'sleep 30 & sleep 30'` (a background child
  inheriting the pipe) plus a short timeout/cancel and a few-second
  watchdog: the unfixed code hangs every time.
- Add UI defense in depth for tools that ignore cancellation anyway: an
  escape ladder (second Ctrl+C warns, third quits) — with an append-only
  record you can honestly say "everything up to here is saved".

### Asking a child to stop with SIGINT needs its own process group — a terminal's Ctrl-C reaches it too, and a child with an escape ladder takes two steps

**Symptom:** a harness ran an agent CLI as a child and, on its timeout
or the operator's Ctrl-C, asked it to stop the way a person would:
`cmd.Cancel` sent SIGINT, with `cmd.WaitDelay` as the grace before the
kill, so the child could close its session and remove what it had
placed. The child counts presses (first cancels the turn, second warns,
third exits at once without its deferred flushes). With the child in
the harness's process group, one press at the terminal delivered **two**
SIGINTs to it — the terminal's to the whole foreground group, and the
harness's own from `Cancel` — so it jumped to "warn", and a second press
ended it without closing anything: the opposite of what the graceful
cancel was for. A timeout (one signal) behaved; only the interactive
case broke, which a test driven by a cancelled context never shows.

**How to apply:**
- A child that the harness stops on purpose gets `SysProcAttr{Setpgid:
  true}`: the terminal's Ctrl-C then reaches the harness only, and the
  harness's signal is the one the child gets. Test it by having a fake
  child log `Getpgrp() == Getpid()`.
- `exec.CommandContext`'s default `Cancel` is `Kill`; set `Cancel` to
  send SIGINT (or SIGTERM) and keep `WaitDelay` as the grace after it.
  `cmd.Process` is never nil inside `Cancel` (it runs only after a
  successful Start).
- After the first signal, `signal.NotifyContext` swallows the next ones
  until `stop()`. Work done after an interrupt (a report on the runs
  that finished, under `context.WithoutCancel` with its own timeout)
  therefore cannot be cut short by a second signal to the harness: bound
  it and say the bound, or cancel it on a second signal. A tool left in
  the harness's group (the reporter) still gets a second terminal press.
- A fake child used in the test must install its signal handler before
  anything else, or a signal arriving early hits Go's default action and
  the test flakes under load.

### A Go process cannot pass "inherited as ignored" signals to its children — under nohup, a child gets TERM and PIPE at the default action

**Symptom:** a child had to inherit the signal dispositions unchanged (POSIX.1-2024 `timeout`), and Go was
tried. With HUP, TERM and PIPE ignored in the parent before a Go program started, `signal.Ignored(SIGTERM)`
returned false and a child started with `os/exec` had TERM and PIPE back at the default action (only HUP stayed
ignored; measured on go1.27.1 / macOS 27). The same investigation measured that a self-kill after
`signal.Reset` exits 2 for QUIT and is survived for PIPE and USR1 (it cannot end by the same signal), that SEGV,
BUS and ILL crash the runtime before reaching Notify, and that PIPE and PROF never reach Notify.

**Why:** at start-up the Go runtime installs its own handler for signals inherited as ignored, except SIGHUP and
SIGINT (read in `runtime/signal_unix.go`, `sigInstallGoHandler`). A signal with a handler is reset to default by
exec.

**How to apply:**
- If a requirement is "pass inherited dispositions to the child", "end by the child's signal" or "forward every
  signal received", do not write it in Go (timeout went to C for this). cgo patches part of it; forwarding
  still collides with the runtime.
- When a Go tool starts children under `trap '' TERM` or `nohup`, expect them to get TERM and PIPE at the default
  action.

### Signal pitfalls when supervising a child on macOS — ignoring drops signals sent to a just-forked child, and ignoring a synchronous signal makes a fault spin

**Symptom:** the design experiments for timeout (C) measured the following (macOS 27, arm64).
- A signal set to `SIG_IGN` in the parent and sent to a just-forked child before it restored the default was
  discarded at generation (292 of 300 TERMs lost). Blocked at the default action in the parent instead: 0 lost.
- With SEGV ignored or blocked, a NULL dereference re-executes forever at 100% CPU. So does a `-fbounds-safety`
  trap (SIGTRAP).
- A SEGV sent with `kill` and a real NULL dereference arrive with the same siginfo (`si_code=2`, `si_pid=0`,
  `si_addr=0x0`); a handler cannot tell them apart.
- A stopped process dies from a default-action TERM without SIGCONT. A process that catches TERM keeps it pending
  until it is continued.
- `ps -o sigmask` showed 0 for a process with blocked signals (masks are per thread).
- kqueue `EVFILT_SIGNAL` records delivery attempts even while a signal is ignored or blocked, and `data` is a
  count; a `kill` to oneself is already recorded when `kill` returns.

**How to apply:**
- Do not ignore signals you forward: block them at the default action in the parent and read them from kqueue;
  the child restores its dispositions, then unblocks.
- Never ignore or block the five that can arise synchronously (SEGV, BUS, ILL, TRAP, FPE); give them a handler.
  Sent and real faults cannot be told apart, so treat "the same signal again with no main-loop progress" as a
  fault (timeout's ADR-0002 uses 8 per iteration).
- Test that SIGCONT is sent with a command that catches TERM: a stopped `sleep` dies from TERM without SIGCONT,
  so the test would pass vacuously. Check masks in a unit test, not through `ps`.

### Whether a time limit counts time asleep is decided by the clock — macOS's kqueue default and Go's monotonic clock stop, and GNU timeout on Linux does not count it either

**Symptom:** "GNU `timeout` on Linux counts time asleep" was written from conjecture and nearly misled the
operator's decision. It is the other way round.

**Why:** GNU `timeout` arms a relative `timer_create(CLOCK_REALTIME)`, and Linux measures relative
`CLOCK_REALTIME` timers on `CLOCK_MONOTONIC`, which stops during suspend (read in `kernel/time/hrtimer.c`).
macOS `clock_gettime(3)` documents that `CLOCK_MONOTONIC` keeps incrementing while asleep and
`CLOCK_UPTIME_RAW` (= `mach_absolute_time`) does not. kqueue's `EVFILT_TIMER` uses the latter by default and the
former with `NOTE_MACH_CONTINUOUS_TIME` (`sys/event.h`). The Go runtime's monotonic clock is
`mach_absolute_time` (darwin nanotime), so Go timers stop during sleep too.
Measured (macOS 27): a 120 s limit on kqueue's default timer, put to sleep, counted the rest after waking. The
kernel's record (`sysctl kern.sleeptime kern.waketime kern.sleep_abs_time kern.wake_abs_time`) showed mach time
advancing about 0.09 s across a 157 s sleep. `pmset -g log` Sleep/Wake times missed the kernel's transitions by
seconds (4 s early, 3 s late); `Wake Requests` lines are schedules, not wakes.

**How to apply:**
- When building a time limit, decide first whether sleep counts and express it in the clock (kqueue flag, clock
  ID). To match Linux tools, it does not.
- Read sleep boundaries from `kern.sleeptime`/`kern.waketime` and the `*_abs_time` values, not from `pmset -g
  log`; do not build a narrow pass window on pmset times.

### In-process walks need the same "return is guaranteed" contract — a tool that merely receives ctx ignores Ctrl+C

**Symptom:** Ctrl+C during an agent's file search stayed on
"interrupting…" while the walk ran on; on a slow filesystem the wait
was the whole remaining walk. `search_files`/`list_tree` took `ctx` as
a parameter and never consulted `ctx.Err()`, and the caller ran
`tool.Run(ctx, …)` synchronously with no floor under it — all Ctrl+C
did was cancel a context nobody read. Fixing the exec grandchild hole
(the entry above) for the shell had given the in-process tools no
equivalent contract. A faithful probe (30k files, SSD) cancelled at
20 ms: the shipped walk returned after 1.6 s (the full walk), a walk
with per-dir/per-file ctx checks after 2 ms, a goroutine+select
wrapper after 1 ms.

**How to apply:**
- Two layers. ① **Cooperative**: the walk checks `ctx.Err()` before
  every directory and file read (and every N lines of a long file) and
  returns what it found, labelled "[interrupted after N files —
  partial]" — a partial result is a result, not an error, and a cut is
  never silent. ② **The floor**: the caller runs `Run` in a goroutine,
  selects on `ctx.Done()`, waits a short grace (~1 s) for the
  cooperative return after a cancel, then abandons the call — a
  blocking syscall (ReadDir on a hung NFS/SMB mount) cannot be stopped
  from Go, so ① alone is not enough. Stop is best-effort, return is
  guaranteed: the exec rule again.
- Size the grace so the cooperative return wins the race: one syscall
  on a healthy filesystem is short, but keep it **longer than exec's
  `WaitDelay`** or the floor discards a shell call's output a moment
  before Wait returns it. Pin the ordering with a test.
- Keep outside the floor: the approval gate, and any **tool that waits
  on the operator's own input** (ask_user). An abandoned stdin read is
  a second reader on the shared stdin and silently eats the next typed
  line. Let the tool declare it with a flag (WaitsOnOperator).
- Account for what you abandon: count running abandoned calls on the
  exit receipt, write an audit record on a late return, and when a
  **mutating** call completes late, tell the model at the start of the
  next turn (its last word was "result discarded"; the write landed).
- The escape ladder belongs at every entry point: `signal.NotifyContext`
  swallows every SIGINT after the first while registered, so a
  three-press exit built only into the TUI leaves the plain REPL/-p
  with no way out. Pin the call sites with a source-scan test.
- The reproduction can be made deterministic with a FIFO: mkfifo in the
  walk's first directory; the test's open-for-write blocks until the
  walk is inside the read (the sync point), then cancel, then close for
  EOF. Unfixed code walks on into the next directory; fixed code
  returns at its next check.

### One width model per Go TUI — go-runewidth treats Ambiguous glyphs as wide under a CJK locale

**Symptom:** In a Bubble Tea + glamour TUI, box art placed in a code
block (an ER diagram) broke in a telling shape: **only lines containing
text had their box gap widened; lines made of box-drawing characters
only were fine** — and the scrollback hard-wrap then sheared the
over-long tails. Under `LANG=ja_JP.UTF-8` go-runewidth sets
`EastAsianWidth=true` and counts East Asian Ambiguous glyphs — box
drawing ─│┌┐├┤, arrows ►◄, "…" — as two cells, while x/ansi, uniseg, and
the common terminal setting in the same process count one. glamour pads
each code-block line with go-runewidth, so lines with many box
characters looked "already wide" and got less padding; real widths
varied per line (measured 176/125/172/125 cells on consecutive lines).
Under `LANG=C` every line was 176.

**How to apply:**
1. **Pin every width measurer in the process to one model**: at startup
   set `runewidth.DefaultCondition.EastAsianWidth = false` (agreeing
   with x/ansi, uniseg, and most terminals) — but honour an explicit
   `RUNEWIDTH_EASTASIAN`, leaving an opt-in for operators whose
   terminal renders Ambiguous glyphs wide.
2. When a new width-measuring dependency arrives, **test it with
   `EastAsianWidth = true` forced** and assert that rendered lines
   containing box characters all have equal real width — a
   locale-dependent bug does not reproduce unless the test reproduces
   the locale on purpose.
3. Telling the two failure modes apart: "only text-bearing lines
   drift, box-only lines are fine" → a width-measurement mismatch in
   the program; "only box-bearing lines drift" → the terminal's own
   ambiguous-width setting.

### Call Focus() on a bubbles component BEFORE storing it into the Bubble Tea model

**Symptom:** A one-line textinput field added to a TUI approval dialog
ignored every keystroke — placeholder and cursor rendered, not a single
character landed. The wiring looked correct; only the unit test's
Value() assertion failed (Go CLI agent, 2026-08).

**Why:** Bubble Tea models travel by value copy through every Update.
Written as `ti := textinput.New()` → configure → `m.input = ti` →
`ti.Focus()`, Focus (a pointer receiver) mutates only the local
variable; the copy already stored in the model stays unfocused. An
unfocused textinput.Update silently drops keys, so there is no error
and no panic — just a field that cannot be typed into. Same root cause
as the noCopy-type panics (strings.Builder et al.), but this variant
makes no noise, which is worse.

**How to apply:**
1. Fix the order: create → configure → **Focus() (keep the returned
   tea.Cmd) → assign into the model last**. Cursor blink starts from
   that tea.Cmd, so return it rather than dropping it.
2. Every time a bubbles component is added to a model, ask "did every
   pointer-receiver call happen before the copy?" — an addition to the
   existing "does this type survive value copies?" check.
3. Pin it with a regression test that feeds a KeyMsg AFTER the field
   is stored in the model and asserts Value() changed. View-level
   checks (the field renders) cannot catch it.

### Calling Bubble Tea's `Program.Send` from inside Update freezes the whole UI — and the callbacks that run inside Update do not look like it

**Symptom:** The TUI stopped accepting input entirely; neither Ctrl+C nor
Ctrl+D ended it, and it had to be killed from outside. **The same mechanism
has done this twice** — first through a slash command (`/clear`) that ran a
hook which reached `prog.Send`, then through another slash command that sent
an image to the screen (2026-09, an agent's TUI).

**Why:** Bubble Tea v1's `msgs` channel is unbuffered, and the only reader is
the goroutine running Update. A `Send` from inside Update's call stack waits
for something nobody will read until Update returns. Later keystrokes queue
on the same channel, so in raw mode even Ctrl+C is just another key that
never arrives.

What makes it hard to see is that **the callbacks running inside Update do
not look like it**. Slash handlers, applying a settings change, running a
hook — each is written as "a layer outside the UI" and each is in fact called
synchronously from `Update`. The same function works at startup (no program
yet) and mid-turn (another goroutine), so reading the code suggests Send is
fine.

**How to apply:**
- Do not hand the Program to a callback that can be called synchronously from
  Update. Return the notification as the callback's **return value** — folded
  into the slash output, where its ordering is deterministic too.
- If it must be sent, use `go prog.Send(...)`. That loses ordering, so do not
  claim delivery in a return value; what a caller can act on is whether there
  is a program at all.
- Review heuristic: **enumerate every caller of `prog.Send`** and ask of each
  "can this run synchronously from Update?". One yes is a freeze.
- A send from another goroutine freezes the same way if it **holds a lock Update
  takes**. Queue the notices and send them after the unlock (reproduced in
  lagent's directory grant with a channel nobody reads). Ctrl+C goes through
  the same loop, so only a kill ends it.
- Pin it with a sender that never returns, and assert the caller returns
  anyway. The synchronous version fails that on a timeout. Unit tests stay
  green while the UI dies, so without this shape the next one is found on real
  hardware.

### An inline TUI loses a line three ways besides a freeze — a terminal write while it runs, a `Send` after `Run`, and a library's own stderr

**Symptom:** In two agent runtimes on Bubble Tea v1 (2026-11), three notices
never reached the operator, each found only by driving the TUI in tmux:
`/clear`'s note naming the persistent files the session changed (the plain
REPL printed it, the transcript recorded it, the screen never showed it); a
`session_end` hook's failure at exit (nothing on screen or in the
scrollback); and an audit-log exporter's "export failing" warning, which
landed on the input row and, after the next redraw, left the input row and
the status line run together.

**Why:** Three different routes, one class — operator-facing output that is
not routed through the program while it owns the screen:
1. **A write to the terminal stream while the TUI runs.** A reporter given
   stderr at startup and called again from a slash command writes under the
   renderer; the next repaint covers the line. Startup warnings have the same
   problem (the TUI's first clear wipes them), which is why they get teed into
   the banner — a reporter called later has no such tee.
2. **A `Send` after `Run` has returned.** `Program.Send` selects on the
   program's context, which `Run` cancels on its way out: the message is
   dropped without an error. Anything the exit path says through a holder that
   still has the program — hooks run in the teardown — is lost.
3. **A library's global error handler writing to `os.Stderr` from its own
   goroutine** (OpenTelemetry's `otel.SetErrorHandler`). It runs on the
   exporter's goroutine *and* synchronously inside a flush the program
   started — inside `Update` when the flush is part of a slash command.

**How to apply:**
- Before fixing one, **list every write that can reach the terminal while the
  TUI holds the screen, and every send that can happen after `Run`**:
  writers captured at startup (`grep` for the startup stream's name), direct
  `os.Stderr` in libraries, and the teardown's output. Fixing only the
  reported one leaves the other two of the class.
- A reporter called both mid-session and at exit **takes its writer per
  call** instead of keeping the startup one; the slash command passes its own
  output, the exit passes the terminal.
- **Clear the program from the output holder when `Run` returns** (an atomic
  pointer: goroutines may still report), so the exit writes to the stream.
- Give a library's error handler a callback that **never blocks**: under the
  TUI `go prog.Send(...)`, without it a write to the terminal.
- Test in a real terminal: run the binary under a private tmux server, type,
  and read `capture-pane` — and assert **after a later redraw**, since a line
  written under the renderer is visible for a moment and a test that polls
  right away passes on the broken code.

### An inline TUI's resize erases the frame's rows, never the screen — end rows at their text, and draw narrow while the width moves

**Symptom:** a Bubble Tea v1 inline TUI (gem-agent and lagent, 2026-09) cleared the screen when the
window narrowed, to sweep the re-wrapped copies of its input box. The clear lost the inline images on
the screen and piled empty screens into iTerm2's scrollback (testing's "An inline image taller than the
screen, or on the screen at a clear…" entry). Without the clear, stale copies of the input box stayed
as a staircase; with a sweep of only the frame's rows, a hand's drag still left one or two.

**Why:** three separate causes (all measured on iTerm2, kitty and tmux 3.7c, with a trace of every
flush). (1) The terminal re-wraps the frame's rows first, and Bubble Tea repaints by moving up "lines
drawn last time − 1", so the rows the re-wrap added stay above it. (2) The textarea draws the input
box's rows padded with spaces to the full width whatever was typed; a repaint during a resize — the
cursor blink alone, every ~530 ms — writes that row for the width last reported into a terminal
already narrower, which wraps it where the renderer does not count it. (3) iTerm2 moves its screen
continuously but updates the program's report and the kernel's window size (`TIOCGWINSZ`) only about
every 200 ms (read every 2 ms to check); nothing the program can read gives the current width.

**How to apply:**
- Pass a writer with `tea.WithOutput`; on a width shrink compute K, the rows the last **flushed**
  frame gains at the new width, and rewrite the next flush's leading `CSI n A` into
  `\r CSI n+K A CSI J`. `tea.Println` always adds `\r\n` and leaves a row of history; a prefix in
  `View()` is lost to the next view or repeated by a repaint. The rewrite depends on the flush format,
  so a test drives the real renderer through the writer and checks that flushes begin with `CSI n A`
  (a dependency upgrade that changes it fails).
- End every managed row at its last visible cell. Background-coloured padding (the input line's
  highlight) becomes `CSI K` plus `CSI 999 C`, which keeps the bar full width. A single reversed blank
  (the textarea's cursor) is not padding.
- While width-changing reports keep coming (400 ms after the last), draw every frame row shorter than
  the narrowest width the model lays out; it cannot wrap however far ahead of its report the terminal is.
- Do not over-estimate K "to be safe": it erases real history above the frame. On a terminal that
  truncates instead of re-wrapping (xterm and the like — not measured), K can over-state and do that.
- Do not measure this by asking someone to drag. Driving the terminal with nobody at the keyboard is
  testing's "Drive the real terminal with nobody at the keyboard" entry.

### Go's `flag.FlagSet.Output()` is stderr — send a report meant for people to stdout explicitly

**Symptom:** A subcommand rendered its formatted report with
`printReport(fs.Output(), …)`. The `--json` variant went to stdout, the text
variant went to stderr (a usage-accounting CLI, 2026-09). Unit tests injected
an `io.Writer`, so they stayed green. An independent verifier ran the command
with `2>/dev/null`, saw nothing, and caught it.

**Why:** `flag.FlagSet.Output()` is the writer for usage and flag errors and
defaults to **os.Stderr**. "The writer the FlagSet already holds" looks like a
handy destination, but it serves a different purpose. When tests inject the
writer, the one production call site is the one thing they never exercise
(an instance of "the single production call site is the weakest point of an
injected dependency").

**How to apply:**
- Pass `os.Stdout` explicitly for every report and data output; reserve
  `fs.Output()` for usage and flag errors.
- Add one `<cmd> 2>/dev/null` run to the pre-release simulation — a mechanical
  check that nothing meant for stdout disappears.
- Under util-series' "stdout is data, UI/diagnostics are stderr" rule, a text
  rendering of the same content as `--json` is data.

### A child process is told whom it serves by parameters on its launch line, never by guessing

**Symptom:** an MCP server spawned by a runtime (Claude Code / gem-agent)
had to know which session it served. The first cut guessed the runtime
from the child's environment (`CLAUDE_CODE_SESSION_ID` /
`GEMAGENT_WORK_DIR`); a gem-agent started from a Claude Code shell then
handed its MCP child the **outer Claude Code session** — environment is
inherited across nested starts. A second cut picking the "nearest"
runtime by parent pid only patched that case and invented the next.

**How to apply:**
- Give the child's CLI **explicit parameters** — `--agent <name>`,
  `--session <id>`, `--project <dir>` — passed on the registration line
  (mcp.json / hook config). The child's code knows no runtime's variable
  names.
- **Leave expansion to the runtime**: a runtime that expands `${VAR}` in
  its config from its own process environment (gem-agent's mcp.json,
  after its own `Setenv`) gets a literal. A runtime that **sets a value
  for children only** (Claude Code sets `CLAUDE_CODE_SESSION_ID` for
  children but expands `.mcp.json`'s `${…}` from its own environment —
  measured: `${CLAUDE_PROJECT_DIR}` stayed literal and the nested case
  yielded the outer session id) gets the **variable name**, e.g.
  `--session-env <VAR>`, and the child reads its own environment.
- A value that resolves to nothing (empty, an unexpanded `${…}` or
  `$VAR`, whitespace) is never adopted: degrade to "unknown" and say so
  in results and usage. Adopting an unexpanded `$VAR` makes every
  instance started from that line one shared identity.
- The runtime exports **the same set of facts** a child needs (session
  id, project directory, work directory) and guarantees the identifier
  is unique (gem-agent ADR-0071: timestamp ids were unique only per
  project, so they became UUIDs).
- Measure with a probe server that only dumps its argv and environment,
  run under `-p`. Whether a value expands, and from whose environment,
  cannot be known any other way.

### SQLite FTS5's default tokenizer makes Japanese one token — use trigram, and scan for terms under three characters

**Symptom:** an FTS5 table built with the default tokenizer (unicode61)
splits only on whitespace and punctuation. "gem-agent からの返信テスト"
made "からの返信テスト" one token, and `MATCH '返信テスト'` returned
nothing. Only words that happened to sit between brackets matched, so
English-only tests never noticed; the first Japanese record in real
use did.

**How to apply:**
- Build an FTS5 table that must search Japanese with
  `tokenize='trigram'` (SQLite 3.34+, available in modernc.org/sqlite).
  It matches any substring of three or more characters in any script
  and folds case by simple Unicode mapping. Migrate an existing table
  with DROP → CREATE → `INSERT INTO t(t) VALUES('rebuild')` from the
  content table (recreate the triggers of an external-content table).
- Trigram **never** answers a term under three characters. When a plain
  query carries one, switch to a scan in the application. Fold case for
  the scan **in Go** (`strings.ToLower`): SQLite's `LIKE` and `lower()`
  fold ASCII only without ICU, so the answer would otherwise depend on
  which path the query took.
- Substrings match inside longer words ("warm" in "swarm"). Show the
  body in the result and let the reader verify.
- Write the tests with Japanese bodies. English-only tests pass the
  default tokenizer's defect through.

### Opening SQLite "just to read" still creates files beside a WAL database — read someone else's database `immutable`, and hand the path over as a `file:` URI

**Symptom:** A feature that reads the user's usage database for a diagnosis opened it with `mode=ro`. The
database's bytes did not change, but for a database in WAL mode SQLite created a 32 KiB `-shm` and an empty
`-wal` beside it, and they stayed after the connection closed (in a directory it could not write, the open
failed with "readonly database"). The tests compared only the database file's bytes, and one path was tested
on a rollback-journal database, so they passed. In the same tool the database path was handed to the driver
as is — as a DSN — so a `?` in the path started the query parameters and the database was created somewhere
else (gem-usage-lens's independent reviews, 2026-11).

**Why:** a WAL reader also coordinates with writers through shared memory (`-shm`) and creates it when it is
missing. `mode=ro` means "do not write the database", not "create nothing". And the driver's argument is a
DSN — a URI, or a path whose part after `?` is settings — not a path.

**How to apply:**
- To read someone else's database leaving nothing behind: with no `-wal` (no writer, nothing uncheckpointed
  to miss), open it `mode=ro&immutable=1`; with a `-wal`, the sidecars already exist and `mode=ro` creates
  nothing new.
- Test **the files added to the directory**, not only the database's bytes. Create the database in WAL mode,
  check as a precondition that `-shm`/`-wal` are gone after closing it, then read. Make the test fail both
  when `immutable` is removed and when it is always added (which misses the rows a live writer has in its WAL).
- Hand the database path over as the string of `url.URL{Scheme: "file", Path: p}` after making it absolute.
  Test with a directory name containing `?` and `#`.

### SQLite keeps the `-wal` beside what a link leads to — resolve the link before looking for it, and make `busy_timeout` the first PRAGMA

**What happened:** A reader that chose `immutable` by whether a `-wal` exists looked beside the database's path
when that path was a symbolic link, and found none. SQLite keeps the `-wal` beside the file the link leads to,
so while a writer was open its new rows were missing from the answer, with no error. The same tools opened the
store with `journal_mode=WAL` and then `busy_timeout`. The first already needs a lock, so the wait was not in
force yet, and an ingest that met a reader failed with `database is locked` (8 and 42 of 300 ingests in two
tools, run beside readers; none after swapping the two; measured on macOS with modernc.org/sqlite, 2026-12).

**Why:** Both times the caller assumed when and where SQLite takes its locks and puts its files.

**How to apply:**
- Resolve the path to the real file before looking for the `-wal` (`filepath.EvalSymlinks` in Go), and open
  that same path.
- Set `busy_timeout` before the first statement that needs a lock.
- Test by opening through a link and seeing **the rows a still-open writer left in the WAL**. Test the wait by
  opening while another connection holds the lock.

### Call an operator who stepped away with a BEL — tmux drops OSC 9, and Terminal.app discards it silently

**Symptom:** An agent's TUI sat at an approval prompt for minutes to hours. A BEL and an OSC 9 desktop
notification were the candidate signals, but what each terminal does with them could not be settled from
documentation.

**Why:** Terminals differ (measured 2026-11-04, reading the screen back and recording the bytes a client
received). tmux 3.8 (default `bell-action any`, `allow-passthrough off`) passes a BEL to the outer terminal
but swallows OSC 9 and OSC 777. Terminal.app drops OSC 9 and posts nothing even from a background window.
iTerm2 (profile notifications on) marks a BEL with 🔔 in the window title and turned an OSC 9 from a
background window into a notification banner. kitty 0.50 registered with macOS as a notification sender on
its first OSC 9. No terminal printed the body of an OSC it did not act on. The reaction of Terminal.app and
kitty to a BEL was not observed.
For comparison, Claude Code 2.1.311 measured the same way notified an approval prompt by checking every six
seconds from the moment it opened and notifying once at the first check with no keystroke in the six seconds
before it (keys at 4.3 s and 8.3 s, notice at 18 s: a keystroke makes the next check pass rather than
restarting a timer). Its question dialog got the same type at six seconds, and the wait after a turn one
notice at 60 seconds. Inside tmux, Claude Code itself wrote no BEL and no OSC.

**How to apply:**
- Make the BEL the signal. If an OSC 9 is added, end it with ST (`ESC \`) and follow it with a separate BEL;
  ended by BEL, that BEL is consumed as the terminator, and a terminal that drops OSC 9 rings nothing.
- Give it a fixed body. Text from the turn would add one more route for outside text to reach the terminal.
- Spare an operator who is working the dialog: check at a fixed interval against the time of the last
  keystroke (one reading without pressing a key is still rung — so is Claude Code's). A generation number per dialog opening keeps an old check from ringing for an answered or later
  dialog.
- In an inline TUI, not in `View()` (it rings on every repaint): write it on its own, serialised with the
  renderer's flushes, from outside the update loop. A plain line REPL cannot see keystrokes before Enter, so
  it cannot keep that timing.
- Leave posting to the terminal application. A CLI posting OS notifications by another route shows the
  operator two streams of notices from different sources.

### A terminal query read from a goroutine leaves a reader behind — and it takes the next input

**Symptom:** a start-up capability probe wrote a query to `/dev/tty`, read the reply in a
goroutine, and returned as soon as it had a verdict. The goroutine stayed blocked in
`tty.Read`. On macOS `/dev/tty` cannot join kqueue, so Go opens it as a blocking descriptor,
and `Close` does not wake a read that is already in it (the close is deferred until the read
returns). Measured on Apple Terminal, three runs of three: 300 ms after `Close` had returned,
the stale reader received the OSC 11 reply that the *next* query — the background-colour
detection behind a `theme = "auto"` setting — was waiting for, and that query fell back to its
default. On a dark profile the default was right, so nothing looked wrong; with a fixed theme
the same read swallows the operator's first keystroke. It also hid a second defect: the parser
stopped at the first reply and never read the device-attributes reply behind it, which went
unnoticed only because the stale reader swallowed that too.

**Why:** a terminal report carries no tag. Whoever is reading gets it, and a blocked `read(2)`
that was started first usually wins. "Return when you have the answer" is not the end of a
query; "nothing of mine is still reading" is.

**How to apply:**
- Read the reply on the calling goroutine, each wait bounded by `select(2)` on the descriptor.
  Not `poll(2)`: macOS does not support it on `/dev/tty`. Guard the descriptor against
  `FD_SETSIZE` — `FdSet.Set` indexes unchecked.
- Read until the **last** thing the query asked for has answered, and step over reports from
  someone else's query by absolute offset (a recursive re-slice forgot a reply it had already
  passed).
- Test with a pseudo-terminal, and state the property itself: after the probe returns, bytes
  the terminal sends are readable by the next reader. That test failed on the old code for
  every verdict; nothing else in the suite touched a terminal.
- Confirm on a real terminal with an observable that cannot be right by luck — the colour the
  next query parsed (`#161821`) against the fallback (`#000000`), not "dark or light".

### A terminal cell's aspect ratio differs by terminal — read it from `TIOCGWINSZ` instead of assuming it, and never query

**Symptom:** an agent's TUI computed the rows an inline image occupies from a fixed cell aspect of 2.25.
While designing images for mermaid diagrams (2026-09), two terminals on the same Mac were measured:

- iTerm2 (180 columns × 80 rows): `TIOCGWINSZ` reported 1440×1440 pixels → 8×18 cells, aspect 2.25
  (matching the fixed value). It did not answer CSI 16t (the cell-size query) within 1.5 s.
- kitty (256 × 114): `TIOCGWINSZ` reported 1792×1482 → 7×13 cells, aspect **1.86**. Its CSI 16t answer,
  13×7, agreed.

Both appear to report logical units rather than Retina device pixels (device pixels would be double;
inferred). Using only the ratio, that difference does not matter.

**Why:** the aspect is set by the font and line-spacing settings, not by the terminal's implementation. A
fixed value is right only for the profile it was measured on. On a terminal that places an image across the
whole declared rows and columns, a wrong ratio may distort the picture (whether kitty does so is unverified).

**How to apply:**
- Get the cell size by dividing `TIOCGWINSZ`'s `Xpixel`/`Ypixel` (`unix.IoctlGetWinsize`) by the columns and
  rows. It is a read from the OS, not a query to the terminal, so no reply can leak into the input box while
  Bubble Tea runs.
- Keep a fixed fallback for terminals that report 0. Use only the ratio; do not rely on absolute pixels.
- Do not use CSI 16t or similar queries. Some terminals do not answer, and on those that do, the reply leaks
  into the input box while the UI runs (see "A terminal query read from a goroutine" above).

### Once a wrapping writer is in place, ask the stream beneath it whether it is a terminal — a type assertion to `*os.File` always fails on the wrapper

**Symptom:** A CLI wrapped a standard output aimed at a terminal, at its start, in a writer that makes control characters harmless. A subcommand added later asked only when standard input and output were both a terminal, checking with `cmd.OutOrStdout().(*os.File)`; it saw the wrapper and answered "not a terminal". The feature never worked at a real terminal and always refused. Its test passed because it replaced the terminal check itself. It came out on the real machine (measured, 2026-12).

**Why:** The wrapping writer is not an `*os.File`. A check by type after the wrapper is in place says "no" whatever the stream is. With the wrapping and the check in different places, neither author sees it.

**How to apply:**
- Give the wrapping writer `Unwrap() io.Writer`, and keep the terminal check in one function that asks the writer at the bottom of the wrappers.
- Have the wrapping function return a writer it already wrapped as it is: once the check sees beneath, a design that wraps in two places wraps twice.
- Test without replacing the check: open a pseudo-terminal and go through the real one. A test that replaces the check does not see its wiring (testing, "A gate that cannot name the layer it observes").

Origin: nagent v0.5.0's check on the real machine (2026-12).

## Time & communication

### Do not gate the next send on an acknowledgement the peer is not obliged to send

**What happened:** A remote-desktop client sent the guest a monitors
configuration and then refused to send another until the first was acknowledged.
The transport it ran over consumes that message in the hypervisor and never
replies, by design. The first request therefore latched the sender for the life
of the connection: every later resize was queued and dropped, while the session
kept reporting that resizing was available, so the failure was silent for the
operator. Reconnecting cleared it, which is why manual testing never caught it
(spice-client, 2026-09-18).

**How to apply:** A send window of one, held open by a reply, is only safe when
the protocol *requires* the reply. When it is optional, or when one transport of
several omits it, the window needs a second way to close: a timeout, a
supersede-in-place rule for a request whose newer version makes the older
irrelevant, or no window at all. The shape to look for in review is a state
machine whose "in flight" field has exactly one clearing path, and a capability
flag that keeps advertising the feature while that field is stuck.

The fix that kept everything worth keeping was a deadline on the in-flight entry
rather than removing the window: coalescing still protects the peer during a
drag, and liveness is restored for the case that matters, a newer request
waiting behind an older one. Two details make it safe. An expired window with
nothing queued must send nothing, or liveness becomes a resend loop of state the
peer already has. And a reply arriving after the expiry acknowledges whatever is
in flight then, so if those events are surfaced, say that the newest wins rather
than pretending the correlation survived.

### A time budget is stated once, by the work that owns it

**Symptom:** a handshake ran under a startup timeout, and the call helper inside it laid the
per-call timeout on top. Every timeout was then reported under the per-call number — a
handshake that gave up at its own 30 s said "timed out after 1m0s", sending the operator to the
wrong setting — and because the shorter deadline wins, a startup budget configured *longer*
than the call budget was silently cut at the call's value, while the reference called the two
"separate". A first fix named the right number for `initialize` only: the first `tools/list`
ran under the same outer deadline, set with a bare `context.WithTimeout`, and still blamed the
call budget.

**How to apply:** carry the budget in the context as a value and let a helper refuse to add a
second one (`withBudget`: a context that already states a budget keeps it). Error text names
the budget found in the context, never a struct field. Wherever an outer phase sets a
deadline, it sets it through the same helper — a bare `WithTimeout` anywhere in the chain
brings the wrong number back.

### A checked number can still become a zero Duration — and zero never means "very short"

**Symptom:** after ranges were restated from the inside to refuse NaN, `--timeout 1e-10` still
passed: it is above 0, and it is no nanoseconds. `time.Duration(1e-10 * 1e9)` is 0, which the
config loader read as "no override" and `http.Client` reads as "no timeout at all". The
smallest value one could write behaved as the largest.

**How to apply:** convert in one function that refuses a result `<= 0`, and use it for every
unit and every source (flag, environment, file). Related, from the same sweep: a lesson fixed
in the tool where it was found stayed unfixed in the six siblings it had been copied from, and
in the *other* entry point of the same tool (config was fixed, flags were not). When a range
check is corrected, grep the fleet for the old shape the same day.

### If row times tell how current a store is, mark the rows of a run that may not finish — in the same transaction as the rows

**What happened:** A tool that reads ingested data answered "when was this last ingested" partly from the times
of the stored rows, because an older build's ingest leaves no other trace. That also counted the rows of a run
that had read only a part, so such a run was made to write, at its end, "do not count up to here". Verification
found the runs that never reach that end: one that was killed, and two partial runs that overlapped. Both made
an incomplete store look current (2026-12).

**Why:** A correction written at the end corrects only the runs that get there. The killed run is the one that
needs it.

**How to apply:**
- Advance a "this build wrote here" mark inside the transaction that writes the rows. "Everything was read" is a
  separate field, written only by a run that got to its end.
- Take over the trace of an older build, which does not know the mark, **before** the next run writes anything.
- Test a run that writes and never reaches its end, two runs that overlap, and an older build's trace followed
  by a run that is cut short.

### Exclusive time bounds need different rounding directions when precision becomes coarser

**Symptom:** during scat's Slack-only renewal (2026-09), RFC3339 fractions were
converted to microsecond API bounds. Flooring an end time ending in `.123456789`
to `.123456` and sending it as an exclusive upper bound dropped the message at
`.123456`, even though that message preceded the original end. Independent review
found this; synthetic regression tests verified it. This is not a new live-service observation.

**Why:** the input precision differs from the grid on which data exists. Keeping
exclusive comparisons while flooring both ends is correct at the lower bound,
but narrows the selected set at the upper bound.

**How to apply:**
- To select microsecond-grid values with `start < value < end`, floor start and
  ceil end only when necessary. Leave values already on the grid unchanged.
- Test immediately before, on and after each boundary, including an upper fraction
  `.999999999` carrying into the next second.
- Do not convert timestamp identifiers to float64; handle seconds and fractions
  as integers.
- Whether the interval selects parents or every message is a separate contract;
  a rounding correction must not silently change that meaning.

### `os.Root` walks from the root on every open — a walk over many files opens each directory as a root and its files by one name

**Symptom:** After every open in an agent's file search went through `os.Root` for confinement, searching a 760-file tree took 145 ms, 70% of it in opens (2026-11, two local agent runtimes). `root.OpenFile(rel)` cost 115–135 µs per file, three times an `os.Open` of the absolute path (38–45 µs), and more in a deeper tree.

**Why:** `Root.OpenFile` resolves the path one component at a time with `openat` from the root's descriptor, so that no link leads out; the cost of one file grows with the directories above it. Under a sandbox (Seatbelt) each of those `openat` calls is judged.

**How to apply:**
- Let the walk hold its current directory as a `Root`, opened from the one above with `OpenRoot(name)`, and reach the listing, the config file (`.gitignore`) and each file through that handle by one name. That cost 44–54 µs per file. Confinement is the same or stricter: the handle also refuses a link that climbs out of its own directory.
- `OpenRoot` opens its last component with neither `O_DIRECTORY` nor `O_NONBLOCK`, so a FIFO at the name holds it — one named as the start, or one put where the listing had returned a directory. `OpenRoot(name + "/.")` resolves the name as a directory on the way and refuses anything else at once (`ENOTDIR`); links inside the root are followed as before. "Check with an open that does not wait, then `OpenRoot`" leaves the swap after the check, and in a walk that runs in process an interrupt does not reach that wait.
- `ReadDir` on a directory opened from a `Root` runs `fstatat` on each entry from the directory's descriptor (`Info()` never looks at the cwd). `Root`'s methods are safe from several goroutines at once.
- To read files side by side, keep the walk one sequential walk and make everything it counts, skips or asks to read one ordered stream. One goroutine applies the stream to the output in walk order. A capped or a cancelled result then counts what one reader counts. End the stream with the walk's reason for ending (finished or cancelled), so a cut is never silent. Hold each directory handle by a reference count until the workers have read its files.
- Judge it as "the output is byte-for-byte the same", with a characterization test whose references are the old output. Break it on purpose — keep counting past the cap, change the order, keep a handle — and see the test fail before trusting it.

### In a line-by-line search, checking a block first pays only for a pattern with a literal prefix

**Symptom:** A design added "match the whole file first, and skip splitting it into lines when nothing matches" to a Go `regexp` search that matches line by line. The design's independent review measured the whole-file match as slower for patterns without a literal prefix (up to twice as slow). It also left no point to check the context inside a 2 MB file, so a cancel went unanswered for up to 0.8 s (2026-11, an agent runtime).

**Why:** Go finds a pattern with a literal prefix (`LiteralPrefix`) by searching for the prefix. Without one, the general matcher runs over the whole text, which is slower than matching short lines one by one. A case-folded pattern (`(?i)`) has no fast path at all.

**How to apply:**
- Use the block check only when `LiteralPrefix` is not empty, cut blocks of 1024 lines at newlines, and check the context between blocks. Patterns with a prefix went from 10 ms to 3–7 ms; patterns without one stay line by line.
- A pattern that depends on the edges of a line misses in a block. Parse with `syntax.Parse(pattern, syntax.Perl)` and do not use the check when it contains `OpBeginText` or `OpEndText` (`^`, `$`, `\A`, `\z` outside `(?m)`). Parsed with no flags, `^` parses as a line anchor and slips past.
- What makes `(?i)` faster is matching files side by side.
