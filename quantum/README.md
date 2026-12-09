# Foundations of Quantum Mechanics pack

A graduate-level concept deck for the foundations of quantum mechanics, in the
learn_me `DeckDocument` interchange format — one JSON file. A pack is exactly
what `learn_me deck import --format json` reads, so any learn_me install can
consume it without a custom import path.

## Packs

| Pack | License | Cards |
|------|---------|-------|
| `packs/quantum-foundations.json` | `CC0-1.0` | 162 |

## What is in it

The deck teaches the **conceptual and linear-algebraic core** of quantum
mechanics, one fact per card, grouped into eight scopes a student can study
independently (`--scope <name>`):

| Scope | Topic | Cards |
|-------|-------|-------|
| `duality` | Wave–particle duality, de Broglie, complementarity, the classical limit | 25 |
| `schrodinger` | The time-dependent and time-independent Schrödinger equation, stationary states, bound vs. scattering states | 20 |
| `well` | The 1-D infinite and finite square wells, the 3-D box, zero-point energy, degeneracy | 26 |
| `orthogonality` | Orthogonality and orthonormality of eigenfunctions, Sturm–Liouville, degeneracy | 14 |
| `normalization` | The Born rule, the normalisation condition, unitary norm conservation | 13 |
| `completeness` | Completeness and closure, the resolution of the identity, Parseval | 13 |
| `operators` | Linear and Hermitian operators, commutators, uncertainty, the spectral theorem | 27 |
| `hilbert` | The Hilbert space of states, the inner product, rays, tensor products, density operators | 24 |

## The card shapes

Every card is a direct prompt with one unambiguous answer, and a concept is
usually quizzed in **both directions** — from the name to its statement, and
from a description back to the name — so the deck builds recall rather than
recognition:

| Card | Front | Back | Why |
|------|-------|------|-----|
| **state** | *"State the de Broglie relation between a particle's momentum and its wavelength."* | *lambda = h/p …* | the fact is asked, not the formula's name |
| **name** | *"Which effect (1923) demonstrated that X-ray photons carry momentum…?"* | *The Compton effect, …* | description → term |
| **compute** | *"What is the first excited state energy of the infinite well, relative to the ground state?"* | *E_2 = 4*E_1 …* | a quantity, not a definition |
| **distinguish** | *"Distinguish completeness from orthogonality."* | *Orthogonality: … Completeness: …* | contrast the two ideas that get conflated |

**Scope = topic.** Each card carries `domain: quantum-mechanics` and a `scope`
naming one of the eight topics above. A deck that mixes scopes is read one scope
at a time (`learn_me … study due --deck quantum-foundations --scope well`); the
scope is the unit the deck is studied under.

The deck id (`quantum-foundations`) is stable, so a regenerated corpus keeps the
same id and re-importing reuses cards instead of duplicating them.

## The format

This is the learn_me **JSON deck document** — the same shape the engine's
`JsonDeckParser` reads and its `InterchangeDeckFileExporter` writes
(`packages/parser-json`). One document, one field mapping; a deck can go out and
come back the same deck.

```json
{
  "deck": "quantum-foundations",
  "source_license": "CC0-1.0",
  "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
  "source": "Curated graduate-level foundations of quantum mechanics …",
  "provenance": {
    "source_url": "https://en.wikipedia.org/wiki/Mathematical_formulation_of_quantum_mechanics",
    "generated_by": "learn_me pack curator (hand-authored DeckDocument)",
    "sources": ["texts:Griffiths, Introduction to Quantum Mechanics", "…"]
  },
  "cards": [
    {
      "id": "quantum-foundations-tise",
      "front": "Write the time-independent Schrodinger equation.",
      "back": "-(hbar^2/2m)*d^2psi/dx^2 + V(x)*psi = E*psi, i.e. H*psi = E*psi.",
      "domain": "quantum-mechanics",
      "scope": "schrodinger"
    }
  ]
}
```

### Card fields

| Field | Means |
|-------|-------|
| `id` | `<deck>-<slug>`, stable per fact so a re-import reuses the card. |
| `front` | The prompt. |
| `back` | The answer. |
| `domain` | `quantum-mechanics` for every card in this deck. |
| `scope` | One of the eight topic scopes the deck studies under. |

Equations are written in plain ASCII (`hbar`, `psi`, `^2`, `sqrt`, `sum_n`,
`integral`) so they read correctly on a surface that cannot typeset LaTeX.

### Why JSON (not YAML)

This is the house convention. The learn_me engine's native interchange is the
JSON `DeckDocument` above, which a JSON pack maps onto one-to-one with **zero
schema to maintain** — the parser already enforces it. YAML would have invented
a *second* schema to keep in sync instead of reusing the one the app already
reads.

## Source

Hand-curated from standard graduate quantum-mechanics texts:

- Griffiths, *Introduction to Quantum Mechanics*
- Shankar, *Principles of Quantum Mechanics*
- Sakurai & Napolitano, *Modern Quantum Mechanics*
- Cohen-Tannoudji, Diu & Laloë, *Quantum Mechanics*
- Hall, *Quantum Theory for Mathematicians*

Full source + license record: [PROVENANCE.md](PROVENANCE.md).

## See also

- [learn_me `parser-json`](https://github.com/taybiz/learn_me) — the reader/writer
  of this format.
- [Mathematical formulation of quantum mechanics](https://en.wikipedia.org/wiki/Mathematical_formulation_of_quantum_mechanics)
