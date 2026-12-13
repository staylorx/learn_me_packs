# Amateur Radio FCC Exam Flashcard Packs

Converted flashcard corpora for the US Amateur Radio license exams (FCC/NCVEC),
in the **learn_me `DeckDocument` interchange format** — one JSON file per license
level. A pack is exactly what `learn_me deck import --format json` reads, so any
learn_me install can consume these without a custom import path.

## Packs

| Pack | Level | License | Pool period | Cards | Figure-dependent |
|------|-------|---------|-------------|-------|------------------|
| `packs/technician_2018-2022.json` | Technician | `CC0-1.0` | 2018-2022 | 423 | 12 |
| `packs/general_2019-2023.json` | General | `CC0-1.0` | 2019-2023 | 454 | 5 |
| `packs/extra_2020-2024.json` | Extra | `CC0-1.0` | 2020-2024 | 622 | 27 |

**Total: 1,499 cards, 44 figure-dependent, each with its figure embedded.**

Every pack carries its license + provenance at deck level — `source_license`,
`license_url`, `source`, `provenance` — so the terms travel with the data even
when the engine re-exports it. The FCC/NCVEC pools are U.S. government works
(47 CFR Part 97) in the public domain; the converted packs are released `CC0-1.0`.
See [PROVENANCE.md](PROVENANCE.md) for the full source + license record.

Each deck id (`us-technician-2018-2022`, …) derives from the pool filename, so a
regenerated corpus keeps the same id and re-importing reuses cards instead of
duplicating them.

## The labeling — the subelement topic

Every card carries **one tag: its subelement topic**, slugged from the topic's
name — `fcc-rules`, `electrical-principles`, `antennas-and-feed-lines`. The
subelement is the question id's first two characters (`T5D03` → `T5`, `E7A05` →
`E7`), and each deck declares its ten topics once at deck level in
`tag_definitions`, the label being the subelement's own title from the NCVEC pool
document — `{"slug": "electrical-principles", "label": "Electrical Principles"}`
— so a display reads the title and not the slug. The question **group** code
(`T5D` → `t5d`) these packs briefly carried was retired: a pool's own numbering is
not a topic a student recognises. There is **no tag hierarchy** — no second tag
level. Each deck declares **one designed order, and no second edge**: its
components topic waits on electrical principles (Technician `electrical-components`
requires `electrical-principles`; General and Extra `circuit-components` requires
`electrical-principles`), and nothing else is gated — the rest of each deck stays
free. The pools are *sectioned*, not ordered, so the edge is an editorial
judgement, not a derived fact ([PROVENANCE.md](PROVENANCE.md)). A card is addressed
by its stable id (`T1A01`, …) as well as its topic.

## The format

This is the learn_me **JSON deck document** — the same shape the engine's
`JsonDeckParser` reads and its `InterchangeDeckFileExporter` writes
(`packages/parser-json`). One document, one field mapping; a deck can go out and
come back the same deck. It states its own marker at the top — `spec`
(`learn-me-deck-document`) and `version` (`1`) — so a consumer tells a deck
document from a pack manifest (`learn-me-pack-manifest`).

```json
{
  "spec": "learn-me-deck-document",
  "version": 1,
  "deck": "us-extra-2020-2024",
  "source_license": "CC0-1.0",
  "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
  "source": "NCVEC FCC Extra Question Pool (2020-2024)",
  "provenance": {
    "source_url": "https://www.ncvec.org/index.php/amateur-question-pools",
    "sources": ["fcc-pool:US-Extra-2020-2024.json"]
  },
  "tag_definitions": [
    {"slug": "electrical-principles", "label": "Electrical Principles"}
  ],
  "tag_dependencies": {
    "circuit-components": {"requires": ["electrical-principles"]}
  },
  "cards": [
    {
      "id": "E5C10",
      "front": {
        "text": "Which point on Figure E5-1 best represents the impedance …",
        "media": [
          {
            "kind": "image",
            "mime_type": "image/png",
            "data": "<base64 bytes>"
          }
        ]
      },
      "options": [
        {"label": "A", "text": "…", "correct": false},
        {"label": "B", "text": "…", "correct": true},
        {"label": "C", "text": "…", "correct": false}
      ],
      "tags": ["electrical-principles"],
      "bok_references": "97.301",
      "figure_dependent": true
    }
  ]
}
```

### Card fields

| Field | Means |
|-------|-------|
| `id` | FCC pool serial (e.g. `T1A01`, `G7A09`); the card's stable identity — re-import reuses the card. |
| `front` | The question — its text, or `{text, media}` when the question carries a figure. |
| `options` | Answer choices, each with a `correct` flag (each FCC question has a single correct choice). |
| `tags` | The card's one label — its subelement topic, slugged (`electrical-principles`). Declared once at deck level in `tag_definitions`. |
| `bok_references` | The FCC rulebook (CFR Part 97) citation, e.g. `97.301(d)`. |
| `figure_dependent` | `true` when the answer needs the figure in the question. |

### How figures travel

A card side in learn_me is its words, its media, or both — so a question that
carries a figure is a `front` **object** holding its `text` and a `media` list,
each entry the figure's bytes (base64) with its MIME type. No image is lost: the
bytes are the pack. The engine **withholds** a `figure_dependent` card when no
asset is attached ("skipped rather than asked blind"); these packs attach the
asset, so a serving surface that renders a side's media can serve the cards.

### Why JSON (not YAML)

This is the house convention. `breadalone_packs` ships JSON packs validated by
JSON Schema; the learn_me engine's native interchange is the JSON `DeckDocument`
above, which a JSON pack maps onto one-to-one with **zero schema to maintain** —
the parser already enforces it. YAML would have invented a *second* schema to
keep in sync instead of reusing the one the app already reads.

## Source

Packs are built with the pack builder in `learn_me_core`
(`packages/pack-builder/`, `fcc-pool` adapter). Source pools are the
FCC/NCVEC public-domain question pools, parsed into JSON by
[BaksiLi/RadioExamToolkit](https://github.com/BaksiLi/RadioExamToolkit) (which
also carries the figure images, in `data/us/images/`); the
[jrf/anki_amateur_radio](https://github.com/jrf/anki_amateur_radio) repo embeds
the same figures in SVG form for the newer pools. NCVEC rotates pools on a
4-year cycle (July 1).

Full source + license record: [PROVENANCE.md](PROVENANCE.md).

## See also

- [learn_me `parser-json`](https://github.com/taybiz/learn_me) — the reader/writer
  of this format.
- `breadalone_packs` — the sibling pack-source repo whose layout this mirrors
  (JSON packs + `schema/` + `FORMAT.md`, no per-pack code).
- [NCVEC Amateur Question Pools](https://www.ncvec.org/index.php/amateur-question-pools)
