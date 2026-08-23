# Naming Collisions

The words in the warranty invoice automation project that mean different things
in different places. Every entry below was found in the files, not reasoned into
existence. Where a card resolves the collision, it is named; those cards live in
`../map/`.

---

## claim

- In `claims/<claim-number>/`, it means the **folder** — the whole body of work
  for one invoice, eight files.
- In `outbox/<claim-number>.txt` and in "the claim file", it means the **record**
  — the 3300 bytes that ship.
- In `manufacturers/`, it means a **statement about a manufacturer** carrying a
  confidence: "every claim a profile makes carries a confidence" — `confirmed`,
  `observed`, `assumed`. Nothing to do with an invoice.
- The claim *number* comes off the invoice's `INVOICE #` line, not the PDF's
  filename. `run.py` says so and uses the invoice when they disagree.
- The cards that resolve this: `claim-folder`, `manufacturer-profile`

---

## map

- `stages/02_map/` is the **stage** — assigning IP3R field numbers to values.
- `_lib/mapfields.py` is the **code that stage runs**. It writes
  `02_mapped.json`.
- `_lib/fieldmap.py` is a **different module** — near-anagram, different job. It
  writes `claims/<claim-number>/field-map.csv`, a debug view, and runs after
  stage 03, not as part of stage 02.
- `field-map.csv` is that **view**: the layout's rows with this invoice's values
  beside them. Nothing reads it back.
- The cards that resolve this: `mapfields`, `fieldmap`

---

## unknown

Three senses, two of them in adjacent columns of the same file.

- In `manufacturers/*/fields.csv`, the **`Disposition`** column: we do not know
  what this manufacturer does with this field.
- In the same file, the **`Confidence`** column: we have never seen this field
  filled in any evidence. A row can be `unknown` in one column and not the
  other.
- In `run.py`'s `claim_state()`, it is a **sixth state**: a claim folder
  matching none of the five known shapes.
- The card that resolves this: `manufacturer-profile`

---

## template

- `manufacturers/_template/` is **real**. A person copies it to
  `manufacturers/<CODE>-<slug>/` to start a new manufacturer, and every field in
  the copy reads `unknown` — which is correct.
- `_templates/claim-folder/` is **not**. It holds one prose file and nothing
  copies from it — the name is the whole promise, and no `.py`, `.json`, `.bat`
  or `.command` file names it.
- The card that resolves this: `templates-claim-folder`

---

## rules

- `manufacturers/<mfg>/rules.json` is **one manufacturer's behaviours** that do
  not fit one-field-one-row — roll-ups, formulas, what is deliberately left
  blank.
- `_shared/field-rules.md` is **the record's encoding**, the same for every
  manufacturer: padding, justification, blank conventions, the 3300-byte length.
- The cards that resolve this: `manufacturer-profile`, `layout-spec`

---

## generic

- `manufacturers/_generic/` is the **first of two resolution layers**. Every
  profile resolves generic, then the manufacturer, and a row of `inherit` means
  generic stands.
- `resources/Generic Claim layout (IP3R) - *.csv` is the **industry format
  itself**, the thing all manufacturers share. Not a layer, not a fallback.
- The cards that resolve this: `manufacturer-profile`, `ip3r-layout`

---

## fields

Three files key on the same field number, and the number means the same thing in
all three. What a *row* means does not.

- `_shared/layout-spec.json` → `fields`: the **321 positions** tiling bytes 1 to
  3300. Where a field sits and how wide it is.
- `manufacturers/*/fields.csv` and its generated `fields.json`: **what this
  manufacturer does** with each of those fields.
- `claims/<claim-number>/02_mapped.json` → `fields`: **what this invoice put**
  in each of them.
- The card that resolves this: `layout-spec`

---

## status

- `claims/<claim-number>/STATUS.txt` — plain English, one claim, regenerated
  every run. Editing it changes nothing.
- `claims/_STATUS.md` — the generated index across all claims.
- `run.py --status` — prints the inbox and every claim's state; also rewrites
  `_STATUS.md` as a side effect.
- **`Status:` on a card in `../map/`** is the map's own word — live, leftover,
  ghost — and is unrelated to any of the above.
- The card that resolves this: `claim-folder`

---

## source

- In `02_mapped.json`, each field's **`source`** is provenance: where the value
  came from, as in `invoice:INVOICE #` or `config:default_code`.
- In `manufacturers/*/fields.csv`, the equivalent column is called **`Evidence`**
  — same idea, different word, different subject.
- **`Source:`** on a card is the file path the card points at. A card's Source
  line and a mapped field's `source` string have nothing to do with each other.
- The card that resolves this: `claim-folder`

---

Ten were looked for and nine found. The one deliberately not listed:
"validate" reads as a collision — `_lib/validate.py`, `profile.py --check`,
`_lib/selftest.py` — but the three check different objects and no file or column
carries the word in two senses. Checked by grepping for each term across `*.py`,
`*.md`, `*.json` and `*.csv` and reading every hit.
