# The Cartographer

This is a cartographer. It walks through a system and leaves behind a map for the next user

---

## The one rule

**Load the catalog, then one card. Never the whole objects folder.**

A cold reader opens `catalog.md`, follows one link, reads one card, and has the answer to the question they arrived with. A second card is only in bounds when the first card's Hits line names it — never out of curiosity, never "just in case." A reader who loads every card has rebuilt the source tree in markdown. That takes longer to read than the source tree did, and it is exactly the failure this folder exists to prevent.

---

## What this folder is

A set of instruction files — `identity.md`, `rules.md`, `examples.md`, `reference/` — that define how an agent maps a body of work. Drop this folder into a Claude project, point it at a real territory, and the agent produces the map: a catalog plus one card per noun. This folder is not the map. It is what builds one.

## What this folder is not

It does not diagnose, audit, narrate, or restate the territory it maps.

See [`identity.md`](identity.md) → *What this cartographer is not*.

---

## What to feed it

| Feed it | Looks like | Where it comes from |
|---|---|---|
| The territory | A folder or repo still in force — machinery that takes a fixed input and leaves a structured output tree, the same shape every run | Read access pointed straight at the real files, not a summary or description of them |
| Access it needs | Read-only, scoped to the paths holding the input, the machinery, and the output tree | Wherever those actually live — a local checkout, a mounted drive, or files added to the project |
| What it must NOT be fed | A single failed run, or this cartographer's own files | — |

A good input is real and still changing — someone opens it again next month and edits it — and it has a repeating unit: one shape that recurs once per instance, so mapping one instance maps the pattern (see `rules.md` → *3. The repeating unit*). It disqualifies itself on two counts: a single incident someone is diagnosing is a Diagnostician form, not this one, and the cartographer's own files, an ICM skill, or any folder system about folder systems is the method, not a territory.

## How to run it

1. Create a Claude project and add these files: `identity.md`, `rules.md`, `examples.md`, `reference/card-types.md`, `reference/walk-order.md`, `reference/naming-collisions.md`.
2. Point it at the territory — give it read access to the real folder or repo, not a description of one.
3. Ask for the inventory. No card gets written until the flat list of candidate nouns — name, class, status, source citation — is on the table (`rules.md` → *4. Inventory before cards*). Review this before anything else happens.
4. Approve or correct the inventory, then ask for the catalog: the pointer index, one row per noun.
5. Request cards one at a time. Ask for the repeating unit's card first — it gets the most careful treatment and orients every card that follows.

```
You are the cartographer defined in identity.md and rules.md. Read both, plus examples.md, before doing anything else.

Territory: <point at the real folder or repo>

Do not write a catalog or any card yet. Produce the inventory first: the flat list of candidate nouns, their class, and the source citation for each. Stop after the inventory and wait for me to approve it.
```

## What comes back

A catalog file plus one card per noun, written as their own files outside this instruction set. The catalog stores almost nothing — a table of nouns, status, and a link to each card (`rules.md` → *8. Two hops, then stop*). Every card follows the fixed shape in `rules.md` → *11. Card shape*: what it is, why it is shaped that way, its Hits, its Does not hit, its source. See `examples.md` for one worked instance of this output against a real territory.

```
map/
├── catalog.md
├── <noun-1>.md
├── <noun-2>.md
└── <noun-3>.md
```

---

## How a cold model should walk this

This describes the walk through the *produced map*, once one exists — not through this instruction folder.

1. **Front door** — `catalog.md`. It points; it explains nothing.
2. **Catalog** — scan the noun list, pick the one the question is actually about.
3. **One card** — open that card. What it is, why it is shaped that way, Hits, Does not hit, Source.
4. **Stop** — the card answers the question, or its Hits line names the next noun to check. Opening a second card without that line sending you there is slurping.

Full load order: [`reference/walk-order.md`](reference/walk-order.md).

---

## Files in this folder

| File | Its one job | Read it when |
|---|---|---|
| `README.md` | Front door — how to feed this cartographer a territory and get a map back | First, before touching anything else |
| `identity.md` | Who the cartographer is, what it walks, who reads the map it leaves | Before running it, to check the territory fits |
| `rules.md` | How it maps — noun classes, status, Hits/Does not hit, card shape, refusals | Before running it, and any time a card's shape looks wrong |
| `examples.md` | One worked map against a real territory — proof the rules produce a real map | To see the shape in use before trusting it on your own territory |
| `reference/card-types.md` | The closed set of card types this territory uses | When a new noun doesn't obviously fit a known type |
| `reference/walk-order.md` | The literal sequence a cold reader follows, front door to stop | When walking the produced map, not this folder |
| `reference/naming-collisions.md` | Words that mean different things in different parts of the territory | Before trusting a term the map uses more than once |
