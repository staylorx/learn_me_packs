# Provenance — fcc_radio packs

Every card in these packs traces to a public FCC/NCVEC question pool. The
conversion is mechanical (parse → dedupe → sort → emit); no content was added or
rewritten by hand.

## Source corpus

| Pool | Level | Period | Source (parsed JSON) |
|------|-------|--------|----------------------|
| Technician | 2018–2022 | 423 cards | BaksiLi/RadioExamToolkit `data/us/generated/US-Technician-2018-2022.json` |
| General | 2019–2023 | 454 cards | BaksiLi/RadioExamToolkit `data/us/generated/US-General-2019-2023.json` |
| Extra | 2020–2024 | 622 cards | BaksiLi/RadioExamToolkit `data/us/generated/US-Extra-2020-2024.json` |

- Primary source project: [BaksiLi/RadioExamToolkit](https://github.com/BaksiLi/RadioExamToolkit)
  — exports the FCC/NCVEC question pools to JSON, and carries the figure images
  in `data/us/images/`.
- Cross-checked against: [itinerarium/amateur-radio-licensing-study-decks](https://github.com/itinerarium/amateur-radio-licensing-study-decks)
  and [jrf/anki_amateur_radio](https://github.com/jrf/anki_amateur_radio) (the
  latter embeds the same figures in SVG for the newer pools).
- Authoritative pool authority: [NCVEC Amateur Question Pools](https://www.ncvec.org/index.php/amateur-question-pools).
  NCVEC rotates pools on a 4-year cycle (July 1).

## Figures

The 44 figure-dependent cards (12 Technician, 5 General, 27 Extra) embed figure
bytes from the BaksiLi `data/us/images/` directory (`E5-1.png`, `G7-1.png`, …).
The question text always carries the figure reference (e.g. "Figure E5-1"); the
bytes ride on the front side (`front.media`).

## Conversion record

- Tool: the learn_me pack builder in `learn_me_core`, `fcc-pool` adapter.
- Deck ids are content-derived from the pool filename
  (`us-technician-2018-2022`, …), so re-importing reuses cards and keeps review
  history.
- Each pack record: `source_license`, `license_url`, `source`, `provenance`.
  See [LICENSE.md](LICENSE.md).

## Re-emission record

- 2026-10-22: re-emitted all three packs from the same BaksiLi pools after the
  engine's option format changed — an option states whether it answers the
  question (`correct`) instead of the points it earned (`score`). Card counts,
  ids, order, figures and the manifest rows are unchanged; the diff is the option
  key alone. The reader no longer accepts a `score`, so an un-rebuilt pack would
  import with no option marked correct.
- 2026-10-22 (second re-emission): the pool's meta-answer. Twenty-two Technician
  cards answer with "All of these choices are correct" (T0A02 among them — the
  health hazard of current through the body). Emitted as multiple-choice items,
  each marked three true statements false and left a flip that named none of them:
  the option list *was* the answer. They are answer cards now — no options, the
  branches listed one per line. Card counts, ids, order, domains and figures are
  unchanged, and General and Extra came out byte-identical, their pools not using
  the family.
- 2026-11-05 (third re-emission): the entry above was wrong about General and
  Extra — their pools use the same meta-answer, spelled "All these choices are
  correct" (no "of"). The builder recognised the family by a list of exact
  spellings that held Technician's wording but not this one, so sixteen General
  cards (G0A02, G0A03, G1A10, G1B08, G1E04, G2E03, G2E14, G3B02, G4A15, G4D03,
  G4E07, G5A10, G6A08, G6A13, G8A06, G9C10) and fifteen Extra cards shipped as
  ordinary choices whose answer read "D. All these choices are correct" and named
  none of the true statements. The check is a pattern now
  (`all (of) these/the (choices/above) [are correct]`), not a spelling list, and
  all three packs are re-emitted from the same BaksiLi pools. Technician is
  byte-identical; General and Extra change on those 31 cards alone — each is an
  answer card with the branches one per line, and no meta-option is marked
  correct anywhere in the corpus. Card counts, ids, order, domains, figures and
  the manifest rows are unchanged.
- 2026-11-05 (fourth re-emission): the deck-level `domain` is gone. It was the
  *first* card's domain written at the top of the file — an artifact of arrival
  order, read by nothing on either side, and the one key in the deck-level block
  the learn_me engine did not model. That mattered beyond tidiness: the engine's
  reader and writer each keep their own list of deck-level keys, so a key no
  reader modelled could not survive an import-then-export at all, and the block
  as a whole was being dropped (`source`, `license_url` and `provenance` too).
  The engine now models the block (a `DeckProvenance` on the deck, read on
  import and written back on export), so what is left here is exactly what a
  reader knows, and the README's promise — the terms travel with the data even
  when the engine re-exports it — holds. All three packs change on that one
  removed line; counts, ids, order, cards, figures and the manifest rows are
  unchanged.
- 2026-11-09 (fifth re-emission): two beta card flags on the Technician pack.
  (1) `T0C02` — *"it's a multiple choice but the choices aren't shown. They
  shouldn't be either in cards. This isn't a quiz."* A pool item is written for a
  paper choice form; on a recall card the flip shows only the answer, so a
  "which of the following …?" stem names a list the student never sees. All 345
  such fronts across the three packs are now direct questions — "Which of the
  following frequencies has …?" becomes "What frequency has …?", with the noun
  made singular only where deleting the phrase would leave it disagreeing with
  its verb (the pool's own typo, "What of the following instruments" on `E8A05`,
  is handled the same way). (2) `T6C08` — *"it references a diagram or image that
  isn't shown."* The 44 figure cards carried their bytes in a card-level `figure`
  key the learn_me reader never read, so the diagram never reached the served
  card. The figure now rides on the front side (`front.media`), the shape the
  engine's reader and writer already use, so a media-capable surface draws it.
  Card counts, ids, order, options, domains, `figure_dependent` and the manifest
  rows are unchanged; the diff is the rewritten fronts and the relocated figure
  bytes alone.
- 2026-12-13 (sixth re-emission): the one-label rewrite. The engine folded its
  three label words (`scope`, `domain`, free-form `tags`) into one slug
  vocabulary and the document gained its own marker, so each card's `domain` +
  `scope` pair is now a single `tags` label — the FCC question group, slugged
  (`T5D` → `t5d`) — and the deck declares that vocabulary once in
  `tag_definitions` (`{"slug": "t5d", "label": "T5D"}`, the group code standing
  in for a title the pools do not carry). The document is now marked
  `"spec": "learn-me-deck-document"` + `"version": 1` at the top. There is no
  second tag level: a card is tagged with its group only, never its subelement.
  Card counts, ids, order, options, `figure_dependent` and the manifest rows are
  unchanged; the diff is the label change and the marker.
- 2026-12-13 (Technician holdback graph). The Technician pack now declares
  `tag_dependencies` — a small, designed ordering over a handful of its question
  groups — where before, like General and Extra, it declared none. **The graph is
  DESIGNED as a holdback test aid, not derived from any source.** No upstream data
  declares prerequisites: the FCC/NCVEC pools are *sectioned*, not ordered. A pool
  lists its subelements (T1 … T0) and their groups (T1A, T1B, …) as a flat set of
  related questions and says nothing about which group a student should meet
  first, so every edge below is an editorial judgement, read off the pool's own
  material rather than invented, and each names the material it rests on:

  - `t5b` requires `t5a` — T5B is the unit-and-prefix arithmetic (milliamperes,
    kilovolts, milliwatts, T5B01–T5B06) performed over the quantities T5A names
    (current in amperes, power in watts, voltage/EMF); the conversions are built
    from T5A's terms.
  - `t5d` requires `t5a` — T5D is Ohm's law and the power law stated as formulas
    (T5D01–T5D03) and applied to numbers (T5D04 …) in exactly the voltage,
    current and resistance that T5A defines: the law after the terms it is built
    from.
  - the `t6*` groups require the whole `t5*` floor (`t5a` + `t5b` + `t5c` + `t5d`,
    `mode` all) — T6 describes components *by the quantities they act on*: a
    resistor opposes the current (T6A01), a capacitor stores energy in an
    electric field and an inductor in a magnetic field (T6A04, T6A06), and a
    schematic (T6C) is those parts drawn as symbols. Every one of those words is
    T5's (T5A current / voltage / resistance, T5C capacitance / inductance). The
    component groups wait on the principles floor.
  - `t7d` requires `t5a` — T7D is the test-and-measuring instruments, and T7D01
    asks in the pool's own words for the instrument that measures "electric
    potential or electromotive force" — T5A05's term — while an ammeter measures
    T5A's current (T7D03) and an ohmmeter T5A's resistance (T7D05).

  Seven of the deck's thirty-five groups carry a rule; the other twenty-eight
  (T0*, T1*, T2*, T3*, T4*, T5A, T5C, T7A–T7C, T8*, T9*) are ungated and are
  introduced on their own. **General and Extra carry NO graph, deliberately**: the
  point of a holdback is to exercise a gated radio deck beside flat ones, so
  exactly one pack is ordered and the other two stay flat — the graph is not a
  property of the corpus, it is one pack's experiment. Card counts, ids, order,
  options, figures, `tag_definitions` and the manifest rows are unchanged; the
  diff is the added `tag_dependencies` block on Technician alone.
- 2026-12-13 (seventh re-emission — the group tags retired; job
  `card-t_355cc398`). The one-label and holdback entries above recorded two labels
  the radio decks briefly carried: every card's `tags` (the FCC question group
  slugged from the pool's own numbering — `T5D` → `t5d`) and, on Technician alone,
  a designed `tag_dependencies` holdback over a handful of those same slugs. Both
  are gone. The group code was never a topic a student recognises — it is a
  mechanical slice of the syllabus, a code the pool assigns and nothing more — and
  it never earned its place as a label, so **the group tags are retired: no card
  in any of the three packs carries a `tags` key**. With the slugs gone the
  deck-level `tag_definitions` (which existed only to give those slugs a display
  label, the group code standing in for a title the pools do not carry) has
  nothing left to declare and is removed, and the Technician `tag_dependencies`
  graph — whose nodes **are** the retired slugs — cannot outlive them and retires
  with them. All three radio decks are now tag-free and declare **no order**. What
  remains in each document: `spec`, `version`, `deck`, the licence block
  (`source_license`, `license_url`, `source`, `provenance`) and `cards`. Card
  counts (423 / 454 / 622), ids, order, options, figures and the manifest rows are
  unchanged; the diff is the removed `tags`, `tag_definitions` and
  `tag_dependencies` alone.
- 2026-12-13 (eighth re-emission — the subelement TOPIC becomes the label; job
  `card-t_0927cbd2`). The seventh re-emission retired the group code (`t5d`)
  because a pool's own numbering is not a topic a student recognises. The label
  that earns its place is the subelement's **topic**, so each card carries one
  tag again — its subelement's topic, not its question group. The subelement is
  the question id's first two characters (`T5D03` → `T5`, `E7A05` → `E7`,
  `G2B11` → `G2`), so a card's tag is its subelement topic: a `T5D03` card is
  tagged `electrical-principles`, an `E7A05` card `practical-circuits`, a
  `G2B11` card `radio-wave-propagation`. Each deck declares its ten topics once
  at deck level in `tag_definitions`, the label being the **subelement's own
  title from the NCVEC pool document for that deck's period**, so a display
  reads "Electrical Principles" and not `electrical-principles`. No order is
  declared: the decks carry `tag_definitions` and each card a single `tags`
  entry, and nothing else — no `tag_dependencies`, no holdback graph (that
  experiment rested on the question groups and retired with them).

  The titles below are taken from each pool's own NCVEC document; the pool
  writes General and Extra titles in capitals and the Technician headings as
  "<title>: <topic list>", so the Technician title is the heading's leading
  phrase and every label is Title-Cased for display — no title is paraphrased,
  and the slug is the engine's own `CardTag.slugify` of the label. **t:
  `card-t_0927cbd2`** for all thirty pairs.

  Technician — source: NCVEC `2018-2022 Tech Pool.pdf`
  (`https://www.ncvec.org/downloads/2018-2022%20Tech%20Pool.pdf`):

  | subelement | slug | title |
  |---|---|---|
  | T1 | `fcc-rules` | FCC Rules |
  | T2 | `operating-procedures` | Operating Procedures |
  | T3 | `radio-wave-characteristics` | Radio Wave Characteristics |
  | T4 | `amateur-radio-practices-and-station-set-up` | Amateur Radio Practices and Station Set-Up |
  | T5 | `electrical-principles` | Electrical Principles |
  | T6 | `electrical-components` | Electrical Components |
  | T7 | `station-equipment` | Station Equipment |
  | T8 | `modulation-modes` | Modulation Modes |
  | T9 | `antennas-and-feed-lines` | Antennas and Feed Lines |
  | T0 | `electrical-safety` | Electrical Safety |

  General — source: NCVEC `2019-2023GeneralClassQuestionPool.pdf`
  (`https://www.ncvec.org/downloads/2019-2023GeneralClassQuestionPool.pdf`):

  | subelement | slug | title |
  |---|---|---|
  | G1 | `commissions-rules` | Commission's Rules |
  | G2 | `operating-procedures` | Operating Procedures |
  | G3 | `radio-wave-propagation` | Radio Wave Propagation |
  | G4 | `amateur-radio-practices` | Amateur Radio Practices |
  | G5 | `electrical-principles` | Electrical Principles |
  | G6 | `circuit-components` | Circuit Components |
  | G7 | `practical-circuits` | Practical Circuits |
  | G8 | `signals-and-emissions` | Signals and Emissions |
  | G9 | `antennas-and-feed-lines` | Antennas and Feed Lines |
  | G0 | `electrical-and-rf-safety` | Electrical and RF Safety |

  Extra — source: NCVEC `2020-2024 Amateur Extra Class Pool with 2nd Errata March
  5 2020.pdf`
  (`https://www.ncvec.org/downloads/2020-2024%20Amateur%20Extra%20Class%20Pool%20with%202nd%20Errata%20March%205%202020.pdf`):

  | subelement | slug | title |
  |---|---|---|
  | E1 | `commission-rules` | Commission Rules |
  | E2 | `operating-procedures` | Operating Procedures |
  | E3 | `radio-wave-propagation` | Radio Wave Propagation |
  | E4 | `amateur-practices` | Amateur Practices |
  | E5 | `electrical-principles` | Electrical Principles |
  | E6 | `circuit-components` | Circuit Components |
  | E7 | `practical-circuits` | Practical Circuits |
  | E8 | `signals-and-emissions` | Signals and Emissions |
  | E9 | `antennas-and-transmission-lines` | Antennas and Transmission Lines |
  | E0 | `safety` | Safety |

  Card counts (423 / 454 / 622), ids, order, options, figures and the manifest
  rows are unchanged; the diff is the added deck-level `tag_definitions` and the
  added per-card `tags` alone.
- 2026-12-13 (one topic-level edge per radio pool; job `card-t_8b5704fe`). Each
  radio deck now declares a **single** `tag_dependencies` edge: its components
  topic waits on electrical principles. Technician — `electrical-components`
  requires `electrical-principles`; General — `circuit-components` requires
  `electrical-principles` (the G5/G6 pair); Extra — `circuit-components` requires
  `electrical-principles` (the E5/E6 pair). `mode` stays the default (`all`), so
  the prerequisite topic is introduced once **every** card carrying it has been
  reviewed once — exactly the holdback this is meant to show. **The edge is
  DESIGNED, not derived:** the FCC/NCVEC pools are *sectioned*, not ordered — a
  pool lists its subelements (T1 … T0) and their groups as a flat set of related
  questions and declares no prerequisite between them — so nothing upstream
  states this order; it is an editorial judgement that a student meets the
  components topic (resistors, capacitors, inductors) only after the electrical
  quantities those components act on. Both slugs are the eighth re-emission's own
  topic slugs (`card-t_0927cbd2`), read off each deck's `tag_definitions`, never
  a retired group code. **Exactly one edge per pack, and no second edge** — not
  antennas, not propagation, not safety: the point of "a very small order" is
  that a student meets one real ordering and the rest of each deck stays free.
  Card counts (423 / 454 / 622), ids, order, options, figures,
  `tag_definitions` and the manifest rows are unchanged; the diff is the added
  deck-level `tag_dependencies` block alone.

## License

The converted packs are `CC0-1.0` (public domain). The underlying pool text is a
U.S. government work and also public domain. Full terms: [LICENSE.md](LICENSE.md).
