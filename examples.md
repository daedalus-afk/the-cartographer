# Examples

One worked map of the real territory, cut to three cards. This is the proof the
rules produce a real map — not a second copy of them, and not the map itself.
The full map carries every noun in the inventory; this excerpt carries the
repeating unit, the leftover, and one piece of Authority.

---

## The territory

`warranty invoice automation project` — a four-stage pipeline that turns a
service-invoice PDF into the fixed-width 3300-byte IP3R record an appliance
manufacturer accepts. One invoice in, one `.txt` out. Changed by the owner and
by agents working in the repo; the format it targets is changed by people
outside it.

---

## The catalog

The small pointer index a cold reader sees first. It stores almost nothing: a
noun, its class, its status, a one-line description, and where its card is.
Three of its rows are shown here.

| Noun | Class | Status | Description | Card |
|---|---|---|---|---|
| `claims/<claim-number>/` | Artifact | Live | One folder per claim. Files = state. | `claim-folder` |
| `_shared/field-rules.md` | Machinery | Leftover | Rules doc for `build.py`. No code reads it. | `field-rules` |
| `resources/sq default values.md` | Authority | Live | Speed Queen's own values. | `sq-default-values` |

---

## `claims/<claim-number>/`

    Class:    Artifact
    Status:   Live — created on every run that processes an invoice
              (run.py:310), and read by every --status call
    Source:   run.py:299-380 (process), run.py:59-83 (claim_state),
              run.py:86-132 (write_status_file)

### What it is

The repeating unit. One folder per claim, `claims/<claim-number>/`, holding
the filed invoice PDF and eight generated files: `STATUS.txt`, `01_extracted.json`
through `04_validation.md`, the built `<claim-number>.txt` record, and
`field-map.csv`. The claim number comes from the invoice's own `INVOICE #`
line, not the PDF's filename — `run.py` moves the folder if the two disagree
(run.py:315-329).

### Why it is shaped that way

The folder *is* the state machine. There is no database: `claim_state()`
derives a claim's stage by asking which files exist (run.py:59-73), so
`STATUS.txt` and `claims/_STATUS.md` can never disagree with reality — they
are rebuilt from the same filesystem check, not a separate record of it. Two
files are meant to be hand-edited and read back (`02_mapped.json`,
`03_narrative.json` — a completed edit is what stage 03 checks for first,
run.py:242-257); the rest are written from the work and never read into it.

### Hits

- `outbox/<claim-number>.txt` — only on `--approve`, which copies the built
  record out (run.py:380-400).
- `claims/_STATUS.md` — regenerated from every claim folder's state on every
  `--status` call and every process run (run.py:135-173).
- `batch-log.md` — records whether this folder ended up holding a built
  record, on every `--inbox` batch (run.py:403-430).
- `_lib/selftest.py`'s golden-record test — `resources/61276.pdf`/`.txt` is a
  stand-in for this same folder shape.

### Does not hit

- `manufacturers/<mfg>/evidence/` — the obvious guess is that an approved
  claim files itself there as evidence. It does not; nothing under `_lib/`
  writes to `evidence/` at all — a record only becomes evidence when a
  person puts it there after the manufacturer answers.

---
Source wins. If this card disagrees with the file, the file is right.

---

## `_shared/field-rules.md`

    Class:    Machinery
    Status:   Leftover — real, present, not read by any script
    Source:   grep of *.py for "field-rules" — no hits

### What it is

`_shared/field-rules.md`, a prose restatement of the padding, justification,
and blank-field rules `_lib/build.py` actually implements — CYYMMDD dates,
`S9(5)V99` money encoding, part-label precedence.

### Why it is shaped that way

Unclear from the files alone — accurate against `build.py` as read on
2026-08-22, but nothing enforces that it stays that way; no script parses it
and no test checks it against the code it describes.

### Hits

- Nothing. It is read by a person deciding how a field should encode, not by
  anything that encodes one.

### Does not hit

- `_lib/build.py`'s actual behaviour, if the two ever disagree — the source
  wins; this file is prose, not a second implementation, and could go stale
  silently.

---
Source wins. If this card disagrees with the file, the file is right.

---

## `resources/sq default values.md`

    Class:    Authority
    Status:   Live
    Source:   CLAUDE.md; _shared/open-questions.md;
              manufacturers/I250-alliance-speed-queen/CONTEXT.md — not read
              by any .py file

### What it is

`resources/sq default values.md`, a table of the values Speed Queen expects
per field, supplied by a coworker on 2026-08-09. It settled three open
questions at once (fields 33, 36, 46) and is why I250's `fields.csv` reaches
`confirmed` on 35 rows.

### Why it is shaped that way

It is the manufacturer's own words, the only thing that lets a row reach
`confirmed` rather than merely `assumed` or `observed`. It ranks above the accepted record
(`resources/61276.txt`) explicitly because the record proves the format was
*acceptable*, not that every blank field in it was *correct* — three of
those blanks turned out to be wrong once this table existed.

### Hits

- `manufacturers/I250-alliance-speed-queen/fields.csv` — its values are
  hand-transcribed into this CSV's `Fixed Value` and `Confidence` columns;
  nothing compiles this `.md` file automatically.
- `_lib/selftest.py`'s `GOLDEN_DELTAS` — the five fields where the golden
  record and this table disagree are listed there by hand, sourced from this
  document.

### Does not hit

- Field 51 (Mileage Amount Requested) — this is the one field the pipeline
  deliberately does *not* follow this table on (Q4,
  `_shared/open-questions.md`); a reader assuming this table is followed
  everywhere will get that field wrong.

---
Source wins. If this card disagrees with the file, the file is right.

---

## A change, walked

The map being used, not read. This is the three-card case
`reference/walk-order.md` → *When two hops isn't enough* describes: a change
crossing the Machinery/Artifact boundary in both directions. Two of the three
cards are excerpted above; the first is in the full catalog, not in the
three-row excerpt.

**The change:** a money field is encoding with the wrong padding. You are about
to edit `_lib/build.py`.

**Hop 1 — the catalog.** Scan the Noun column. `_lib/build.py` is there, class
Machinery, status live. The class has already answered half of it before any
card opens: Machinery moves what the *next* run writes and never what is
already on disk (`reference/card-types.md`). Take the link.

**Hop 2 — the `build` card.** Its Hits names two things. `claims/<n>/<n>.txt`,
its only output. And the three modules that import from it — `_lib/fieldmap.py`
and `_lib/bootstrap_profiles.py` take its field constants and `load_narrative`,
and `_lib/selftest.py` takes its encoders directly — so changing a shared
constant or a signature here is not a local edit. That is the part you would not
have guessed, and it is why the line is on the card. Its Does not hit names
`claims/<n>/01_extracted.json`: this stage never reads the extraction, so a
wrong value there is a stage-02 problem your edit can neither cause nor fix.

That answers *what does my edit rewrite*. It does not answer the second
question you are actually holding: **what survives inside a claim folder I am
about to re-run?** The `build` card is not obliged to answer it — enumerating
another noun's contents is exactly what would turn it into the second spec
`rules.md` § 10 refuses. But its Hits line named a file that lives inside
`claims/<claim-number>/`. That is the link, and it is a line you were reading.

**Hop 3 — the `claim-folder` card, above.** *Why it is shaped that way* answers
it in a sentence: two files are hand-edited and read back — `02_mapped.json`
and `03_narrative.json` — and the rest are written from the work and never read
into it. Your hand corrections survive the re-run. Everything else in the
folder is regenerated, and `STATUS.txt` cannot drift out of step with reality,
because the state is derived from which files exist rather than stored
(run.py:59-73).

**Stop.** Three cards. Each was named by a line in the card before it, and
nothing was opened for background. Total read: three cards, no source file — to
answer a question whose honest alternative was reading `_lib/build.py` and then
grepping eleven modules to find out who imports from it.

### The wrong turn this map exists to prevent

Editing padding, the obvious file to reach for is `_shared/field-rules.md`. It
is a prose statement of the padding, justification and blank-field rules — it
is *about the exact thing you are changing*, and its name promises it is the
place. Its card, above, is the whole warning: **Hits, nothing.** It is read by
a person deciding how a field should encode, never by anything that encodes
one.

Edit it and no output moves. Trust it over `build.py` and you encode against a
description that was accurate when someone wrote it and that nothing has
checked since. One card's Hits line, one word long, does the job the whole map
exists for.

---
Source wins. If a card disagrees with the file it cites, the file is right.
