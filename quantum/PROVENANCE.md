# Provenance — quantum foundations pack

## What the deck is

A graduate-level concept deck for the **foundations of quantum mechanics**: 306
one-fact cards grouped into eight topic scopes, in the learn_me `DeckDocument`
interchange format. It covers wave–particle duality, the time-dependent and
time-independent Schrödinger equations, one-dimensional potential wells, and the
linear-algebraic structure of the theory (Hilbert space, linear operators,
orthogonality, normalisation, completeness). Every key equation appears on its
own card, in Unicode maths, in both directions (recognise the equation, and
state it from the name), and each topic carries numerical **drill** cards with
worked values.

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
- **Card ids:** `quantum-foundations-<slug>`, unique and stable per fact;
  equation cards add `-identify` (front = the equation) and, where the formula is
  not already asked for by a prose card, `-state` (front = the prompt).
- **Scopes:** `duality`, `schrodinger`, `well`, `orthogonality`,
  `normalization`, `completeness`, `operators`, `hilbert`.
- **License:** `CC0-1.0` (facts, in original wording).

## Revision — concept, then maths, then drills, then connectors (2026-12-09)

The first cut stated formulas in ASCII (`hbar`, `psi`, `E_n`). The second put
every formula on its own card in proper Unicode notation and added a
recognise-the-equation card per formula. The third added numerical **drill**
cards (a computed value per topic) plus four constant cards. The fourth filled
structural gaps — the **postulates** (state, observables, measurement,
dynamics), commutator algebra, adjoint/variance rules, parity, the harmonic
oscillator, the probability continuity equation, kets/bras and the position
basis — and added **connector** cards that weave several facts into one answer.
Card ids are the file's `id` (the engine matches on it), so a re-import refreshes
the facts of the existing cards in place and adds the new ones — no duplicates.

## Verification

Imported end-to-end through the engine's own `JsonDeckParser` into a scratch
store: all 306 cards imported with no issues; each of the eight scopes reads
independently (`--scope`); and the update path was measured at every revision —
importing each earlier file in turn reuses every existing card (facts refreshed
in place) and adds only the new ones, ending at 306 with no duplicated cards.
