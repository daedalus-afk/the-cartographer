# Walk Order

The literal sequence a cold reader follows through the produced map, front door
to stop, in moves. This is about walking the map the cartographer writes — the
`map/` folder of the warranty invoice automation project, described in
`README.md` → *What comes back* — not about walking this instruction folder.

---

1. **Front door — `map/catalog.md`.** Each row carries the noun, its class, its
   status, and a link to its card; longer catalogs group the rows by class. It explains nothing, because
   explaining is what the cards are for. If you landed in the territory's own
   docs instead, note which question you are holding: those answer *what do I
   run next*; the catalog answers *what does this touch*. They are not
   substitutes and neither is a stop on the other's walk.

2. **Catalog — pick by name.** Ask one question of it: which noun does my
   change start at, or land on? The Noun column answers that. Read the Class and
   Status on the row you picked before you leave — they tell you what kind of
   thing you are about to open and whether it is wired at all, which is often
   enough to stop you opening the wrong card. The ghost rows are the one thing
   worth reading before you have a question, because a ghost is a name you would
   otherwise trust.

   What the catalog is not is a report. Do not read down a column looking for a
   pattern, or total up what is live — it is a switchboard, and nothing it says
   in aggregate is worth the tokens one card would have cost.

3. **One card — open it and read it in order.** The header block first — class,
   status, source — then What it is, Why it is shaped that way, Hits, Does not
   hit. The three questions readers actually arrive with map cleanly onto three
   fields: *what breaks if I change this* is Hits, *is this still used* is the
   one-word Status, *where do I go to be sure* is Source.

4. **Stop.** You are done when one of three things is true: the card answered
   the question; or its Hits line named exactly one noun and you follow that one
   link; or its Does not hit line named the file you were already reaching for
   and told you why it is the wrong one — which is an answer, not a redirect.

   If you are opening a second card and neither line sent you there, stop. The
   next move is not another card. It is the file the card cites, because the
   source wins and the card is only ever a pointer to it.

---

## When two hops isn't enough

There is one shape of question in this territory that legitimately costs three
cards, and it is worth naming so it is not mistaken for slurping.

A change crossing the Machinery/Artifact boundary in both directions: you edit
something under `_lib/`, and you need to know not only what it rewrites but what
*survives* inside a claim folder you are about to re-run. That is two cards by
construction — a Machinery card is obliged to say it does not move artifacts
already on disk, but it is not obliged to enumerate another noun's contents, and
making it do so would turn it into the second spec `rules.md` § 10 refuses.
A third card follows only when the second one's Hits or Does not hit line points
at it — the same condition the catalog states for the second. `examples.md` →
*A change, walked* is exactly this case, hop by hop.

Each of those hops was named by the line you were reading. That is the map
working.

Slurping is different and easy to tell apart: it is opening the `manufacturers/`,
`_shared/` and `resources/` cards "for background" before making the edit. None
of them was named by any line you were following, and reading all three costs
more than reading the source file would have. If you cannot point at the line
that sent you to a card, you should not be in it.
