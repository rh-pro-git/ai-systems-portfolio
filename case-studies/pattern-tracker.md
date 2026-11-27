# Undo for a Knitting Pattern

*A self-hosted row-by-row pattern tracker with server-side sync, size-aware
instructions and a full undo history — where a language model drafts the
tracker but never publishes it. Built with a coding agent, then reviewed by a
second model whose findings were verified, not trusted. A second iteration
taught it pattern types, gave it an assistant that can propose edits it cannot
make, and started logging where that assistant falls short.*

**Timeline:** November 2026 · **Stack:** Python (stdlib), vanilla JavaScript, systemd sandboxing, a local Qwen model, Claude CLI · **Status:** running

## Context

Knitting and crochet patterns are long, numbered sequences — a sweater can be
a hundred-plus rows and rounds — and they are written for every size at once:
*"Cast on 100 (100, 108, 108, 116, 116, 124, 124) stitches."* Losing your
place costs an evening; misreading which number is yours costs the garment.

The operator works on the same project from a phone, a tablet, a headset, an
e-ink reader and a laptop. The tracker runs on a home server and is reachable
only over a private network. One person, many devices, no accounts.

Constraints that shaped everything:

- **The server is the truth.** No device-local state that can drift.
- **Patterns are data, never code.** Trackers are generated, partly by a
  model, from text fetched off the internet.
- **Mistakes must be recoverable.** A tap on the wrong checkbox, a reset, or a
  size change mid-project must never cost work.

## Problem

The first version synced well but had three gaps that showed up in real use:

1. **Every size, all the time.** Imported patterns kept the source notation.
   The size picker changed which *steps* you saw, but the text still read
   "100 (100, 108, …)" and left you to count positions.
2. **Size changes were silent.** Switching size after starting kept ticks by
   step id, but a sweater's sizes have different step lists (77 to 105 steps
   across eight sizes). Nothing told you what a switch would do to your place.
3. **No way back.** Sync is last-writer-wins with no merge, which is the
   right call for one person — but it means an untick or a reset on one device
   is an untick or a reset everywhere, immediately.

## Design

```
 any device ── HTTPS (private network) ──► reverse proxy ──► socket unit (owns the port)
                                                                │ fd passed in
                                                                ▼
                                tracker service (own network namespace, loopback only)
                                 ├─ patterns/<slug>.json            read, validated on change
                                 ├─ progress/<slug>.json            versioned, atomic writes
                                 ├─ progress/history/<slug>.jsonl   state before each change
                                 └─ imports/queue → (path unit) → import worker
                                                                   sees only imports/
                                                                   drafts → human Publish
```

**Versioned writes, no merge.** Every save carries the version it was based
on. Under one lock the server compares, validates the new state against the
pattern (row ids exist, size in range, limits), and writes `v+1` by temp file
and rename. A stale write gets `409` plus the current state; the page adopts it
and says "updated from another device."

**History as the safety net.** Each save that changes a tick, the size or a
counter — or resets or wipes notes — appends the state *as it was just before*
the change, with a label the server computes from the diff ("Ticked Cast on",
"Size 3 → 7", "Counter on Rows to height: 4 → 5"). Saves that only change
note text, which happen on every pause in typing, add nothing.

**Restore is not a new write path.** The page loads an old snapshot and sends
it through the same versioned save, tagged as a restore. So a restore is
re-validated against the current pattern, gets the next version number,
reaches every other device, and is itself recorded — undo of an undo works
without any special case.

```python
with LOCK:
    cur = read_progress(slug)
    if base != cur["v"]:
        return self._json(409, cur)
    new = {"v": cur["v"] + 1, "updated": now(), **validated}
    record_history(slug, pattern, cur, new, restore_tag)   # prior state + label
    write_progress(slug, new)                              # temp file + rename
```

**Size-aware text without rewriting data.** Rather than migrate every
pattern file, the page resolves size lists when it renders. A number followed
by a bracketed list is replaced with the chosen size's value **only when the
list has exactly one value per size** — so `Ch 3 (24)` in a single-size
pattern, or a stitch count in brackets, is left alone. The resolved number is
bold, with the original list on hover.

```js
var NUMV = "(?:\\d+(?:\\.\\d+)?(?:\\s\\d\\/\\d)?[½¼¾]?|[½¼¾])",
    NUM  = "(?:" + NUMV + "|[–—-])";
var SIZE_LIST = new RegExp("(" + NUM + ")\\s?\\((\\s*" + NUM +
                           "(?:\\s*[,–-]\\s*" + NUM + ")+\\s*)\\)", "g");

// split by position: commas if present, else dashes; a dash list with an empty
// slot ("48-–-56") is ambiguous, so the whole list is left as printed
var vals = [first].concat(rest.split(rest.indexOf(",") >= 0 ? "," : /[–-]/))
                  .map(function (x) { return x.trim(); });
if (!vals.every(function (x) { return NUM_ONE.test(x); })) return all;
return vals.length === sizes ? bold(vals[chosen]) : all;   // one value per size, or nothing
```

It covers comma lists and the dash style some designers use
(`44 (48-56-56-56-56)`), and it is generic: garment sizes, blanket sizes,
hat circumferences. On the eight-size sweater that prompted it, every one of
the 40 size lists in the pattern resolved for all eight sizes.

**A size switch states its cost.** Once anything is tracked, choosing a new
size snaps the picker back and shows what is at stake in numbers: *"3 steps
ticked … size 7 has 101 steps instead of 85 … 3 of your ticks line up with
steps in the new size."* Only the explicit button applies it, and History can
take it back. No native `confirm()` dialogs — they block the browser
automation used to test the page.

**The model drafts; a human publishes.** Pasting a pattern URL queues a job.
A separate worker — whose filesystem view contains only the import directory,
so it cannot read or write live patterns or progress — fetches the source,
routes it by shape (single-size text to a local model; multi-size garments,
where the local model failed on nested repeats in measurement, to a cloud
model with no tools), lints the compact output, expands it per size and
validates it. The result is an inert draft with a preview. Only a two-step
click in the service re-validates it and moves it into the live directory.
Owned, paid PDFs are forced to the local model and never reach a cloud one.

### Alternatives considered

- **Merging concurrent edits (CRDT / per-field merge).** Rejected: one person
  rarely ticks on two devices in the same second, and merge semantics for
  "untick" are ambiguous. Last-writer-wins plus history gives a predictable
  model and a way back.
- **Rewriting every pattern file per size.** Rejected for now: render-time
  resolution fixed every existing and future import at once without touching
  stored data. The cost is an honest limitation (below).
- **A separate restore endpoint.** Rejected: it would need its own validation,
  versioning and propagation, and its own tests — the exact code that already
  exists on the save path.

## What made it hard

**Telling a size list from a stitch count.** `Ch 60 (72)` in a two-size
pattern and `Rnd 3 (24 sts)` look identical to a parser. Requiring exactly one
value per size makes the resolver safe — it can leave text as printed, but it
does not invent a number — at the cost of not resolving two-size patterns.

**What to record.** Recording every save drowned the history in typing
bursts. Recording only on a tick, size, counter, reset or note wipe, and
storing the full prior state each time, means notes typed between those
events still travel inside the next snapshot.

**Testing the safety features without touching real progress.** The size
confirmation and the restore flow were exercised in a real browser against a
throwaway copy of the service on a spare port, while the value-asserting test
suite runs the actual service on a temporary data directory: notes-only saves
add no entry; a tick's entry holds the exact prior state; a restore is `v+1`
with the old state and is itself undoable; archive moves the history along.

## An external review, verified rather than trusted

After the build, the architecture doc and code went to a second model
(OpenAI, via the Codex CLI) in a container that could see only a sanitized
packet — no live data, private hostnames replaced. Three lenses
(correctness, security, product and docs) returned 31 findings. Each was
checked against the code before it was accepted:

- **One reproduced, and it contradicted the docs.** The doc said a broken
  pattern file "never takes the site down." A file whose structure was the
  wrong *type* — a part that is a string — made the validator raise instead of
  reporting an error, and the index page, which loads every pattern, failed
  as a whole. That became the top roadmap item.
- **Real races and gaps:** a background refresh could overwrite a tick made
  while it was in flight; the very first change on a pattern had no history
  entry; archiving reset the version counter.
- **Overstated claims, corrected:** validation of model-drafted trackers is
  internal consistency, not verification against the source — the totals it
  checks were derived from the model's own counts.
- **Pushed back on, then overturned.** A reported "dropped placeholder" bug
  in the size parser was answered as fail-safe: drop a placeholder and the
  count no longer matches the sizes, so the list is shown as printed.

A second round sent back the responses and the corrected doc and asked the
reviewer to challenge them. It did, with a counter-example: a malformed list
with one *extra* position, minus the dropped placeholder, has exactly the
right count — and resolves to a shifted number. That reproduced in one line.
The parser now splits dash lists by position and leaves any list with an empty
slot as printed, with the counter-example as a regression test, the same day.

Round two also went after the roadmap itself: several done-when checks would
have passed without the fix working (a "stale client gets 409" test that never
held the archived version; a publish test whose temp file would fail the
validator's own slug rule). Every roadmap item now has a behavioural check.
Two rounds, 43 findings, one reproduced P0, one of the coding agent's own
verdicts overturned — and nothing accepted or rejected without reading the
code.

## Second iteration: a tracker that knows what it is tracking

The first version treated every pattern as a list of rows. A sock is worked
twice, a sweater is seamed from pieces, and a mosaic blanket is one colour per
row. The next round made those differences data, then put an assistant on
every tracker page — and kept every write behind the same kind of boundary as
publishing.

**Pattern types as data, checks as code.** Each pattern names a profile:
craft (knit, crochet), project type (sock, garment) and, later, technique. A
profile is a read-only file that sets display hints, importer guidance and
sourced reference notes, and *switches on* checks from a fixed library written
in code. It cannot define new logic. A sock profile turns on "the gusset
decreases return to the count before the heel"; a garment profile turns on
"every piece is joined by some seaming step". Checks report the row and the
expected and actual numbers; they warn and never block publishing. Only
structural errors block.

A part can now be worked several times. Copy *k* of row *r* is tracked as
`r#k`, and copy 1 keeps the bare id, so every existing progress file stayed
valid without a migration. The page and the server share one rule for working
order — sock 1 from cuff to toe, then sock 2 — and a test asserts that they
agree. The old format still renders unchanged: the five live patterns were
rendered by the old and new code side by side at every size, 19 renders, and
compared row by row.

**An assistant that reads the pattern at your size.** The page's
size-resolution rule was ported to the server so the assistant sees the same
numbers you do. Testing it against the real local model found two errors,
and neither was a prompt problem. The "next step" handed to the
model still listed every size (`100 (100, 108, 116)`), and the model took the
first number. It also added up a part's rows itself and got 61 where the
pattern has 56. The fix was to hand the model resolved facts, not notation,
and to tell it to quote counts rather than compute them.

**Edits the assistant can propose but never make.** The assistant runs in a
process that cannot write files. When asked to fix a step, it builds a
proposed edit (clarify, rewrite, or insert a step) and runs the same pure
review function the server uses, in memory. The page shows a review card with
the sizes the edit lands in, the stitch counts around an inserted step, any
new warnings, and any change to a total the designer printed. Only a tap
sends it to the tracker service, which already owns the pattern files and
treats the edit as untrusted:

```python
with LOCK:
    cur = pattern_file.read_bytes()
    if body["base"] != sha256(cur):           # reviewed against another version
        return self._json(409, ...)
    rev = edits.review(pattern, op, size, done)   # never trust the card
    if not rev["ok"] or (rev["new_warnings"] and not body.get("ack")):
        return self._json(400, ...)
    keep_version(cur); write_new(apply(pattern, op))   # previous file kept
```

Undo puts back any earlier version and is itself undoable. It is refused if
the old version lacks a step that progress has ticked, noted or counted, and
the refusal names those steps — so progress can never point at a step that
does not exist.

**Where instructions were not enough.** One design rule said the tracker's
assistant should answer technique questions only from sourced notes and,
failing that, give no steps. The local model broke that rule in two of four
runs: it said the notes did not cover Kitchener stitch, then explained it
anyway. More prompt wording did not fix it. The operator chose clearly
labelled general knowledge instead. The lesson matches the rest of the
system: what must hold is enforced by what a process can reach, and a prompt
reduces risk without guaranteeing anything.

**Closing the loop.** Chats are now saved by the tracker service, never by
the assistant, with 👍/👎 and an optional reason on every reply. A review page
counts plain signals without a model: thumbs-down replies, failed tools, times
it gave up, gaps in the notes, questions asked twice, and proposed edits never
applied. An on-demand pass on the local model groups those into themes with
suggested fixes. Every piece of evidence it cites must be an id that exists in
the log, or the theme is dropped. The review pass never sends chats to a cloud
model.

## Outcome

- Live on five patterns across every device in the house; the service has no
  outbound network at the kernel level and can write only to its data
  directories.
- Size-aware text with zero changes to stored pattern files.
- Every change after a pattern's first save is recoverable from History,
  including the restore itself.
- A roadmap from the review, P0 to P3, each item with a check that fails if
  the fix does not work. The P0 — a malformed file taking the index down —
  shipped in the second iteration.
- Pattern types, copies and type-specific checks with zero changes to
  existing pattern or progress files. A real library sock pattern imported on
  the local model with both socks as copies and RS/WS marked on the heel flap.
- Pattern edits from the page or the assistant, each reviewed, versioned and
  undoable; the assistant still cannot write.
- About 130 new value-asserting checks across three suites, plus browser runs
  on throwaway copies of the service.

**Honest limitations:** two-size patterns are not resolved; switching size
keeps ticks by step id rather than remapping them; the first save on a new
pattern is not yet a restore point; drafted trackers are only as right as the
human preview that publishes them; and there is no authentication beyond
membership of the private network. From the second iteration: steps cannot
be deleted; another open device sees a pattern edit only after a reload;
expert notes ship only where a primary source exists, so most construction
advice is still the model's general knowledge, labelled as such; charts and
colourwork are designed but not built.

## Retrospective

The most valuable lines in the review were the ones that broke sentences the
coding agent had written with confidence — once in the architecture doc, once
in its reply to the reviewer. Writing the architecture down in falsifiable terms — "a bad file
never takes the site down" — is what let a second model, and then a
two-line reproduction, prove it wrong. The second iteration started there and
fixed that P0 first.

The second iteration's lesson was the same one from the other side. Each
model failure that mattered — the unresolved size list, the miscounted rows,
the ignored "give no steps" rule — was caught by running the real model
against real data, not by reading the prompt. The fixes that held changed what
the model is given or what it can reach. The one rule that could only be held
by instruction was dropped rather than trusted.
