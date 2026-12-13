# Provenance — quantum foundations pack

## What the deck is

A graduate-level concept deck for the **foundations of quantum mechanics**:
432 one-fact cards grouped into fourteen topic scopes, in the learn_me
`DeckDocument` interchange format. Written for **engineers, scientists and
programmers**: the formalism as usable linear algebra, carried through the
canonical solvable systems (wells, the oscillator, the hydrogen atom), the
modern applications (spin, qubits and quantum computing) and the computational
bridge (the discrete Hamiltonian, FFT, diagonalization). Every key equation
appears on its own card, in LaTeX inside `$…$` runs, in both directions (recognise
the equation, and state it from the name), each topic carries numerical **drill**
cards with worked values, and a set of connector cards weaves several facts into
one answer.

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
- **CU Boulder** — the `constants` scope comes from a Physical Constants course
  sheet. Its values, and its notation (`q` for the electronic charge, the
  subscript `o` on the permittivity and electron mass, `k_B`), are reproduced
  verbatim.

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
  `normalization`, `completeness`, `operators`, `hilbert`, `spin`, `perturbation`,
  `qinfo`, `computational`, `hydrogen`, `constants`.
- **License:** `CC0-1.0` (facts, in original wording).

## Revision history (2026-12-09)

1. First cut: formulas stated in ASCII (`hbar`, `psi`, `E_n`).
2. Maths pass: every formula on its own card in Unicode notation, plus a
   recognise-the-equation card per formula.
3. Drills: numerical cards (a computed value per topic) plus four constant cards.
4. Once-over: filled structural gaps — the postulates (state, observables,
   measurement, dynamics), commutator algebra, adjoint/variance rules, parity,
   the harmonic oscillator, the continuity equation, kets/bras, the position
   basis — and added connector cards that weave several facts into one answer.
5. All remaining suggestions: the **spin** scope (spin-½, Pauli matrices,
   spinors, Stern–Gerlach, the magnetic moment, Zeeman) and the **perturbation**
   scope (first/second-order and degenerate perturbation theory, the variational
   principle, Fermi's golden rule, electric-dipole selection rules).
6. Final pass, aimed at the declared audience (engineers, scientists,
   programmers): the **qinfo** scope (qubits, Bloch sphere, gates, entanglement,
   no-cloning, teleportation, Grover, Shor), the **computational** scope
   (discrete Hamiltonian, finite differences, FFT, sparse eigensolvers,
   split-operator evolution) and the **hydrogen** scope (the atom, `Eₙ = −13.6/n²`,
   degeneracy, spectra, selection rules). The pack is then closed — further
   topics (scattering, path integrals, relativistic QM) belong in separate packs.
7. Constants: a dedicated **constants** scope holding the physical constants in
   Unicode notation — ε₀, h, ħ, c, e, mₑ, m_p, k_B, the electronvolt and hc
   (values checked against CODATA to three significant figures). The four that
   had lived inside `duality` were moved here under their existing ids, so a
   re-import refreshes them in place rather than duplicating them.
8. Maths re-set in **LaTeX** (2026-12-11): every mathematical expression in the
   deck — 368 of the 432 cards carry one — was moved from Unicode symbols and the
   interim `_{…}` / `^{…}` / `^(…)` script markup to LaTeX inside `$…$` runs, so
   each formula is typeset by the app's bundled math engine rather than shown as
   flat text. Card ids, wording, answers and the 432 count are unchanged — only
   notation moved. The README's "no LaTeX" policy is removed.
9. **Scope order declared** (2026-12-11): the deck now states a deck-level
   `scope_prerequisites` floor, so the symbols are introduced before the
   formulas written in them. `constants` is the root (no prerequisites);
   `hilbert` requires `constants`; `operators` requires `constants` and
   `hilbert`; the other eleven scopes require `constants`. Deliberately shallow —
   a floor, not a curriculum. Card ids, wording and the 432 count are unchanged.
10. **The one-label rewrite** (2026-12-13): the engine folded `scope`/`domain`
   into one slug vocabulary and the document gained its own marker, so each
   card's `domain` + `scope` pair is now a single `tags` label (the topic,
   slugged) and the deck-level `scope_prerequisites` floor became
   `tag_dependencies` — the same graph, now keyed by tag. The fourteen topics are
   declared once in `tag_definitions`. The document is marked
   `"spec": "learn-me-deck-document"` + `"version": 1`. Card ids, wording, the 432
   count and the graph are unchanged.

Card ids are the file's `id` (the engine matches on it), so a re-import refreshes
the facts of the existing cards in place and adds the new ones — no duplicates.

## Verification

Imported end-to-end through the engine's own `JsonDeckParser` into a scratch
store: all 432 cards imported with no issues; each of the fourteen scopes reads
independently (`--scope`); and the update path was measured at every revision —
importing each earlier file in turn reuses every existing card (facts refreshed
in place) and adds only the new ones, ending at 432 with no duplicated cards.
