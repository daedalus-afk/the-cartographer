# Card Types

The closed set. Every card in the warranty invoice automation project — the
territory mapped in `examples.md` — is one of these three, and this file is the
whole list. The classes are fixed in `rules.md` § 1; the tells and rulings below
are what that territory yielded, not a general taxonomy. Each entry gives what
to look at to decide, and what that class's card is obliged to say that the
others are not.

If a new noun fits none of them, it is not a noun. If it fits two, it is two
nouns (`rules.md` § 1).

---

## Artifact

Produced by a run. Something else on disk regenerates it, and the machinery that
does is nameable.

**The tell:** delete it and re-run — if it comes back, it is an Artifact.
Everything under `claims/<claim-number>/` qualifies, and so do three files that
sit outside the output tree and still meet the test: `_shared/layout-spec.json`,
compiled from the layout CSVs, and `manufacturers/*/fields.json`, compiled from
the hand-edited `fields.csv` beside it, and `manufacturers/_coverage.md`.

**What its card must carry that the others need not:** whether editing it is
read back. This territory has both kinds and the difference decides whether a
reader's afternoon is wasted. `02_mapped.json` and `03_narrative.json` are
edited by hand on purpose and rebuilt from those edits. `STATUS.txt`,
`field-map.csv`, `claims/_STATUS.md` and every generated `.json` are written
*from* the work and never read into it — editing them changes nothing. An
Artifact card that omits this is incomplete.

---

## Machinery

Code, or owner-authored configuration, that produces or validates Artifacts.
`run.py`, everything in `_lib/`, the two double-click launchers, and
`_config/house-constants.json`.

**The tell:** changing it changes what the *next* run writes. Note the ruling on
config: `_config/house-constants.json` is Machinery, not Authority, because the
owner authors it — `rules.md` reserves Authority for inputs the territory does
not control. It moves downstream output exactly the way code does.

**What its card must carry that the others need not:** two things.

First, the explicit statement that it does not move Artifacts already written.
Readers assume otherwise. Here that means records sitting in `outbox/` and any
claim folder that is not re-run.

Second, its condition. Several modules here are live but not on every run, and a
bare "Live" would mislead: `_lib/build_layout_spec.py` runs when the layout CSVs
change, `_lib/bootstrap_profiles.py` once per manufacturer, `_lib/profile.py
--build` after a `fields.csv` edit, `_lib/selftest.py` after any code or config
change. `rules.md` § 5 allows "every run of a named condition" — name it.

---

## Authority

An input the territory does not control, and may not edit to make something
pass. `resources/Generic Claim layout (IP3R) - Layout.csv` and its Appendix A
and B, `resources/sq default values.md`, and `resources/61276.txt` — the record
Speed Queen accepted.

**The tell:** ask who is allowed to change it. If the answer is anyone in this
repo, it is Machinery or an Artifact. If the answer is a manufacturer, a
coworker, or a published spec, it is Authority.

**What its card must carry that the others need not:** what it silently
invalidates. Authority changes for reasons outside the repo, and output that
passed yesterday fails today with no code change at all — worse, usually with no
error either. A layout CSV that changes leaves `_shared/layout-spec.json` stale
until someone recompiles it, and nothing announces the gap. Authority also
ranks: for this territory `resources/sq default values.md` outranks the accepted
record where they disagree, and a card that names one without the other is
half a card.

---

Three types, closed. The set is genuinely three here because the territory has
all three: a spec it does not own, code that reads it, and an output tree that
neither of them touches once written.
