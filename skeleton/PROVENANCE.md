# Provenance — skeleton pack

## What the deck is

An illustrated deck of **human skeletal anatomy**: the `part_of` hierarchy of
the skeleton, one fact per card, in three atomic shapes — *locate* ("The sternum
is part of which structure?"), *clue* ("Which flat bone runs down the middle of
the chest…?") and *members* (a cloze linking two members of a region) — with a
public-domain anatomy plate on each structure's locate card.

## Sources

### UBERON anatomy ontology — CC-BY-3.0

- **Ontology:** UBERON (Uberon Multi-species Anatomy Ontology), served by the
  EMBL-EBI Ontology Lookup Service —
  `https://www.ebi.ac.uk/ols4/ontologies/uberon`
- **License:** CC-BY-3.0 (Attribution 3.0 Unported) —
  https://creativecommons.org/licenses/by/3.0/
- **Relation used:** `part_of` (BFO:0000050).
- **What was used:** the structure list and the containing-structure relation.
  Each card's `bok_references` carries the `UBERON:xxxx` id the structure came
  from.
- **Curation (this is a derivative, and the changes are these):** UBERON's
  `part_of` assertions mix the anatomical parent with developmental nodes
  (cartilage elements, primordia, the sclerotome, "bone tissue") and broad
  groupings, and some of them are asserted in a direction anatomy does not read
  (UBERON carries `sternum part_of rib`). The deck keeps the **immediate
  anatomical parent** only, drops the developmental and broad parents, and
  phrases every relation explicitly.

### Gray's Anatomy of the Human Body (1918) — public domain

- **Plates:** fetched from Wikimedia Commons via `Special:FilePath` at 560 px
  (`https://commons.wikimedia.org/wiki/Category:Gray%27s_Anatomy_plates`).
- **License:** public domain (published 1918).
- **Processing:** flattened on white, greyscaled, resized to at most 640 px wide,
  and reduced to a 16-colour palette PNG (line art, so this is near-lossless and
  keeps the bytes small — the pictures travel inline in the deck document).
- Each plate carries a caption naming the structure and the source.
- Each image's bytes are embedded inline (base64) under the content handle the
  learn_me media store derives for them (SHA-256 of the bytes plus the extension
  for their MIME type), so a re-import lands the same picture under the same
  handle.

## Conversion record

- **Tool:** the learn_me pack builder in `learn_me_core`
  (`packages/pack-builder/`, `rdf-owl` adapter) for the UBERON structure list and
  its `part_of` parents; the curated hierarchy, the prompts and the plates were
  assembled into the pack from that.
- **Deck id:** `us-skeleton` (stable — a regenerated corpus keeps the same id).
- **Card ids:** `us-skeleton-<structure>-part-of`, `us-skeleton-<structure>-clue`,
  `us-skeleton-<parent>-members-<member>`.
- **License:** `CC0-1.0` (derived from CC-BY-3.0 UBERON, with attribution).

## This rebuild replaces the earlier mechanical dump

The first version of this pack (109 cards) was a mechanical conversion: front =
UBERON's label, back = one raw `part_of` parent, no media. It read as a word
association (*Sternum → Rib*) with the relation left unstated, it carried
developmental and overly broad parents, and it had no pictures, which made the
terms hard to tell apart.

This pack replaces it: 103 cards, 35 of them illustrated (grown to 129 cards and
46 plates by the completeness rebuild recorded below). The card ids changed,
so importing it **adds** the new cards beside the old ones — remove the earlier
`us-skeleton` import before importing this pack.

## The labeling — one slug vocabulary, the card's region chain

The engine folded its three label words (`scope`, `domain`, free-form `tags`)
into one slug vocabulary, and the document gained its own marker — so the flat
`skeleton` + `anatomy` pair every card carried is gone, and the document is
marked `"spec": "learn-me-deck-document"` + `"version": 1` at the top.

Each card carries the **chain of containing regions** it sits in, read off the
deck's own UBERON `part_of` tree, innermost last: a frontal bone is `axial` ›
`skull` › `neurocranium`, a metacarpal `appendicular` › `upper-limb` › `hand`,
and a region card ends the chain with its own slug. A run can be narrowed to any
of them, so a coarse cut (`axial`) and a fine one (`facial-skeleton`) both work
off the same vocabulary. The eighteen slugs are declared once at deck level in
`tag_definitions`, each with a human-readable label. The card about the skeleton
**as a whole** belongs to no region and is left **untagged**, so it is served
whichever region is studied.

(An earlier pass carried a single tag — the top branch, `axial` or
`appendicular` — which lost every finer group; the chain replaced it.)

## Completeness — a card for every bone (2026-12-14)

The deck originally stopped short of the full skeleton: four facial bones, the
auditory ossicles, and everything distal to the carpal and tarsal groups had no
card. This rebuild closes that gap and states the deck's own boundary of
granularity.

- **Added** (13 structures, 26 cards — a *part of* card and a *clue* card each):
  the **zygomatic** (`UBERON:0001683`), **palatine** (`UBERON:0001682`),
  **inferior nasal concha** (`UBERON:0005922`) and **vomer** (`UBERON:0002396`)
  of the facial skeleton; the **malleus** (`UBERON:0001689`), **incus**
  (`UBERON:0001688`) and **stapes** (`UBERON:0001687`); the **metacarpals**
  (`UBERON:0002374`) and **hand phalanges** (`UBERON:0001436`); the
  **metatarsals** (`UBERON:0001448`) and **foot phalanges** (`UBERON:0001449`).
- **Two new regions** the tree was missing: the **hand** (`UBERON:0002398`) and
  the **foot** (`UBERON:0002387`), each with its *locate* and *clue* pair, so the
  metacarpals/phalanges and metatarsals/phalanges have an immediate parent.
- **Re-parented**: the **carpal bones** now read *part of the hand* (was *the
  upper limb*) and the **tarsal bones** *part of the foot* (was *the lower
  limb*), so the hand and foot each hold their full set. The card ids did not
  change, so a re-import refreshes the two answers in place.
- **Grouping is the deck's stated granularity**: small multiples that read as one
  structure — the carpals, the metacarpals, the tarsals, the metatarsals, and the
  phalanges of the hand and of the foot — are one card each, not one card per
  bone, exactly as the carpals and tarsals already were.
- **Illustration**: each new *part of* card carries a Gray's Anatomy (1918)
  plate of its structure on the answer side (zygomatic `Gray166`, palatine
  `Gray168`, inferior nasal concha `Gray171`, vomer `Gray174`, malleus
  `Gray916`, incus `Gray917`, stapes `Gray918`, metacarpals `Gray230`,
  hand phalanges `Gray220`, metatarsals `Gray285`, foot phalanges `Gray269`),
  fetched from Wikimedia Commons and processed exactly as the rest (greyscale on
  white, ≤ 640 px wide, 16-colour PNG, inline base64, handle = SHA-256 of the
  bytes).
- **Tags**: the labeling moved from the single top branch to the full region
  chain (previous section); the chain and the eighteen `tag_definitions` came in
  with this rebuild. Card count 103 → **129**; illustrated 35 → **46**.

## Verification

Imported end-to-end through the engine's own `JsonDeckParser` with a media store
wired (throwaway test, since removed): **103/103 cards imported, no issues
reported, 35 cards carrying a picture**, and the sternum card answers *the
thoracic cage*.

Re-verified after the completeness rebuild (2026-12-14): `learn_me deck import`
of the current file into a scratch store reports **129/129 cards, 0 collisions,
no issues**; `study list` reads back 129 cards, all on `sm2`, **46 carrying a
picture** (the original 35 plus the 11 new plates); the new cards answer
correctly (the metacarpals card reads *part of the hand*), and the re-parented
carpal and tarsal *part of* cards now answer *the hand* and *the foot*.

## License

The converted pack is `CC0-1.0` (public domain), derived from CC-BY-3.0 UBERON
with attribution and using public-domain Gray's Anatomy plates. Full terms:
[LICENSE.md](LICENSE.md).
