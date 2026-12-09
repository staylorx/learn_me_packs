# Provenance — quantum foundations pack

## What the deck is

A graduate-level concept deck for the **foundations of quantum mechanics**: 162
one-fact cards grouped into eight topic scopes, in the learn_me `DeckDocument`
interchange format. It covers wave–particle duality, the time-dependent and
time-independent Schrödinger equations, one-dimensional potential wells, and the
linear-algebraic structure of the theory (Hilbert space, linear operators,
orthogonality, normalisation, completeness).

## Sources

The deck is a **hand-authored curation**: the physics is standard and appears in
every graduate text; the prompts and answers were written for this deck rather
than copied from any single source. The following texts are the conceptual
references:

- **Griffiths**, *Introduction to Quantum Mechanics* (2nd ed.) — duality,
  the Schrödinger equation, the square well, the Born rule.
- **Shankar**, *Principles of Quantum Mechanics* (2nd ed.) — the
  Hilbert-space/operator formalism, the postulates, time evolution.
- **Sakurai & Napolitano**, *Modern Quantum Mechanics* — Dirac notation,
  operators, the spectral structure, angular momentum.
- **Cohen-Tannoudji, Diu & Laloë**, *Quantum Mechanics* — bound and scattering
  states, wells, complementarity.
- **Hall**, *Quantum Theory for Mathematicians* (GTM 267) — self-adjointness,
  spectral theorem, bounded vs. unbounded operators, the rigged Hilbert space.
- **Wikipedia**, *Mathematical formulation of quantum mechanics* — the open
  reference URL recorded at deck level, used as the accessible grounding.

## Conversion record

- **Tool:** hand-authored directly in the learn_me `DeckDocument` JSON
  interchange format (`packages/parser-json`), then checked by importing it
  through the engine. No upstream source adapter was used, because the corpus is
  curated concept cards rather than a scraped question pool.
- **Deck id:** `quantum-foundations` (stable — a regenerated corpus keeps the
  same id).
- **Card ids:** `quantum-foundations-<slug>`, unique and stable per fact.
- **Scopes:** `duality`, `schrodinger`, `well`, `orthogonality`,
  `normalization`, `completeness`, `operators`, `hilbert`.
- **License:** `CC0-1.0` (facts, in original wording).

## Verification

Imported end-to-end through the engine's own `JsonDeckParser` into a scratch
store: all 162 cards imported with no issues, and the deck re-imports by stable
id without duplicating cards.
