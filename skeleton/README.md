# Human Skeletal Anatomy Pack (illustrated, from UBERON)

An illustrated flashcard deck for the human skeleton, in the learn_me
`DeckDocument` interchange format — one JSON file. A pack is exactly what
`learn_me deck import --format json` reads, so any learn_me install can consume
it without a custom import path.

## Packs

| Pack | License | Cards |
|------|---------|-------|
| `packs/skeleton.json` | `CC0-1.0` (derived from CC-BY-3.0 UBERON, with attribution) | see `manifest.json` |

## What is in it

The deck teaches the **skeleton as a tree** and the structures in it, one fact
per card, in three shapes:

| Card | Front | Back | Why |
|------|-------|------|-----|
| **locate** | *"The sternum is part of which structure?"* | *the thoracic cage* — with the structure's own plate under the answer | the relation is stated, not left to be guessed |
| **clue** | *"Which flat bone runs down the middle of the chest and joins the ribs at the front?"* | *The sternum.* | one prompt, one unambiguous answer |
| **members** | *"The forearm is made up of the radius and the \_\_\_\_."* | *the ulna.* | the sibling facts link to each other |

A structure is therefore quizzed in both directions — from the name to the
region it belongs to, and from a description back to the name — and each card
carries the **immediate** anatomical parent rather than everything UBERON's
`part_of` closure drags in.

**Coverage.** Every named bone or bone group of the adult skeleton has its own
pair of cards: the eight cranial bones, the fourteen facial bones, the six
auditory ossicles and the hyoid, the vertebra, the sacrum and the coccyx, the
ribs and the sternum, the two girdles, and the limb bones down to the hand and
the foot. Small multiples that read as one structure — the carpals, the
metacarpals, the tarsals, the metatarsals, and the phalanges of the hand and of
the foot — are **one card each**, not one card per bone.

**Media.** The locate cards carry a public-domain **Gray's Anatomy (1918)**
plate of the structure on the answer side, so flipping a card shows what the
term actually is. The plates travel inline (base64) with a caption naming the
structure; a serving surface that can render media shows the picture, and one
that cannot still reads the text.

Every pack carries its license + provenance at deck level — `source_license`,
`license_url`, `source`, `provenance` — so the terms travel with the data even
when the engine re-exports it. UBERON is a CC-BY-3.0 (not share-alike) source;
a CC-BY derivative may be released under CC0 with attribution, which is what
this pack does. Gray's Anatomy (1918) is public domain. See
[PROVENANCE.md](PROVENANCE.md) for the full source + license record.

The deck id (`us-skeleton`) is stable, so a regenerated corpus keeps the same id
and re-importing reuses cards instead of duplicating them.

## The format

This is the learn_me **JSON deck document** — the same shape the engine's
`JsonDeckParser` reads and its `InterchangeDeckFileExporter` writes
(`packages/parser-json`). One document, one field mapping; a deck can go out and
come back the same deck. A side is its words, its media, or both.

```json
{
  "spec": "learn-me-deck-document",
  "version": 1,
  "deck": "us-skeleton",
  "source_license": "CC0-1.0",
  "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
  "source": "Curated human-skeleton hierarchy from the UBERON anatomy ontology, illustrated with Gray's Anatomy (1918) plates",
  "provenance": { "source_url": "https://www.ebi.ac.uk/ols4/ontologies/uberon" },
  "tag_definitions": [
    { "slug": "axial", "label": "Axial Skeleton" },
    { "slug": "appendicular", "label": "Appendicular Skeleton" },
    { "slug": "skull", "label": "Skull" },
    { "slug": "thoracic-cage", "label": "Thoracic Cage" }
  ],
  "cards": [
    {
      "id": "us-skeleton-sternum-part-of",
      "front": "The sternum is part of which structure?",
      "back": {
        "text": "the thoracic cage",
        "media": [
          {
            "kind": "image",
            "handle": "<sha256>.png",
            "mime_type": "image/png",
            "data": "<base64 bytes>",
            "caption": "The sternum — Gray's Anatomy (1918), public domain."
          }
        ]
      },
      "tags": ["axial", "thoracic-cage"],
      "bok_references": "UBERON:0000975"
    }
  ]
}
```

### The labeling — the card's place in the tree

Every structure card carries the skeleton's **chain of containing regions** as
tags, innermost last — each tag is the slug of a region in the deck's own UBERON
`part_of` tree. A frontal bone sits in the neurocranium, in the skull, in the
axial skeleton, so it is tagged `axial`, `skull`, `neurocranium`; a metacarpal
sits in the hand, in the upper limb, in the appendicular skeleton, so it is
tagged `appendicular`, `upper-limb`, `hand`. A **region card carries its own
chain**, ending in its own slug (the hand card ends `…hand`). Narrowing a run to
any one of them — by hand, in the app; never the default, and no pack-tool verb
serves a card — selects that region and everything inside it, so `axial` still
reaches the whole axial half and `facial-skeleton` reaches just the face. The
slugs are declared once at deck level in `tag_definitions`, each with a
human-readable label (`facial-skeleton` reads *Facial Skeleton*).

The card about the skeleton **as a whole** — the root of the tree, which belongs
to no region — carries no tag, so it is served whatever region a run is narrowed
to. A card whose place cannot be read from its own tree is left untagged the same
way.

### Card fields

| Field | Means |
|-------|-------|
| `id` | `<deck>-<structure>-<kind>`, stable per fact so a re-import reuses the card. |
| `front` | The prompt — text, or `{text, media}` when a side carries a picture. |
| `back` | The answer — text, or `{text, media}`. |
| `tags` | The card's chain of containing regions (slugs), innermost last — e.g. `["axial","skull","facial-skeleton"]`; the skeleton-as-a-whole card carries none. |
| `bok_references` | The `UBERON:xxxx` id the fact came from, when it came from UBERON. |

### Why JSON (not YAML)

This is the house convention. The learn_me engine's native interchange is the
JSON `DeckDocument` above, which a JSON pack maps onto one-to-one with **zero
schema to maintain** — the parser already enforces it. YAML would have invented
a *second* schema to keep in sync instead of reusing the one the app already
reads.

## Source

Built with the learn_me pack builder (`rdf-owl` source adapter) from the
[UBERON](https://www.ebi.ac.uk/ols4/ontologies/uberon) `part_of` relations,
curated to the immediate anatomical parent and phrased as explicit prompts, and
illustrated with Gray's Anatomy (1918) plates from Wikimedia Commons.

Full source + license record: [PROVENANCE.md](PROVENANCE.md).

## See also

- [learn_me `parser-json`](https://github.com/taybiz/learn_me) — the reader/writer
  of this format.
- [UBERON anatomy ontology](https://www.ebi.ac.uk/ols4/ontologies/uberon)
