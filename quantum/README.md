# Foundations of Quantum Mechanics pack

A graduate-level concept deck for the foundations of quantum mechanics, in the
learn_me `DeckDocument` interchange format — one JSON file. A pack is exactly
what `learn_me deck import --format json` reads, so any learn_me install can
consume it without a custom import path.

**Audience: engineers, scientists and programmers.** The deck presents the
formalism as *usable linear algebra* — states as vectors, observables as
Hermitian matrices, measurement as projection, evolution as a unitary matrix —
and carries the bridge to computation and to the systems a technical reader will
actually meet (the atom, the qubit). It is not a physics-major course, and it
assumes no physics beyond the motivation.

## Packs

| Pack | License | Cards |
|------|---------|-------|
| `packs/quantum-foundations.json` | `CC0-1.0` | 432 |

## What is in it

The deck teaches the **conceptual and linear-algebraic core** of quantum
mechanics, one fact per card, grouped into fourteen topics, each its own tag a
student can study independently:

| Tag | Topic | Cards |
|-------|-------|-------|
| `duality` | Wave–particle duality, de Broglie, complementarity, the classical limit | 50 |
| `schrodinger` | The time-dependent and time-independent Schrödinger equation, stationary states, bound vs. scattering states | 36 |
| `well` | The 1-D infinite and finite square wells, the 3-D box, zero-point energy, degeneracy, parity | 46 |
| `orthogonality` | Orthogonality and orthonormality of eigenfunctions, Sturm–Liouville, degeneracy | 26 |
| `normalization` | The Born rule, the normalisation condition, unitary norm conservation | 30 |
| `completeness` | Completeness and closure, the resolution of the identity, Parseval | 21 |
| `operators` | Linear and Hermitian operators, commutators, uncertainty, the spectral theorem | 57 |
| `hilbert` | The Hilbert space of states, the inner product, rays, tensor products, density operators | 40 |
| `spin` | Spin-½: the spin operators, Pauli matrices, spinors, Stern–Gerlach, the magnetic moment | 24 |
| `perturbation` | Time-independent and degenerate perturbation theory, the variational principle, Fermi's golden rule, electric-dipole selection rules | 25 |
| `qinfo` | Quantum information and computing: qubits, the Bloch sphere, gates, entanglement, no-cloning, teleportation, Grover and Shor | 25 |
| `computational` | Numerical quantum mechanics: the discrete Hamiltonian, finite differences, FFT/momentum space, sparse diagonalization, time evolution | 21 |
| `hydrogen` | The hydrogen atom: the radial equation, quantum numbers, `Eₙ = −13.6/n²`, degeneracy `n²`, spectra, allowed transitions | 25 |
| `constants` | The physical constants: ε₀, h, ħ, c, e, mₑ, m_p, k_B, the electronvolt, and hc | 10 |

## The card shapes

Every card is a direct prompt with one unambiguous answer, and a concept is
usually quizzed in **both directions** — from the name to its statement, and
from a description (or the equation itself) back to the name — so the deck
builds recall rather than recognition:

| Card | Front | Back | Why |
|------|-------|------|-----|
| **recognise the equation** | *I₁₂ = I₁ + I₂ + 2√(I₁I₂)·cos δ* | *The two-slit interference intensity (the fringe pattern) …* | the equation is the prompt |
| **state the equation** | *"State the de Broglie relation between a particle's momentum and its wavelength."* | *λ = h/p …* | produce the formula |
| **name** | *"Which effect (1923) demonstrated that X-ray photons carry momentum…?"* | *The Compton effect, …* | description → term |
| **compute** | *"What is the first excited state energy of the infinite well, relative to the ground state?"* | *E₂ = 4·E₁ …* | a quantity, not a definition |
| **distinguish** | *"Distinguish completeness from orthogonality."* | *Orthogonality: … Completeness: …* | contrast the two ideas that get conflated |
| **drill** | *"An electron accelerates through 50 V. Find its de Broglie wavelength."* | *λ = h/√(2mₑE) ≈ 0.173 nm.* | a number, worked out |
| **connector** | *"Connect the commutator to (a) the uncertainty relation and (b) simultaneous measurability."* | *ΔA·ΔB ≥ ½\|⟨[Â,B̂]⟩\|; and [Â,B̂]=0 ⇔ a shared eigenbasis ⇔ simultaneous measurement.* | several facts woven into one answer |

**Connector cards.** A set of cards whose prompts and answers deliberately draw
on **more than one fact at once** — the relations between ideas rather than the
ideas alone: which pair of relations ties (E, p) to (ω, k), how normalisation +
orthogonality + completeness make `|cₙ|²` probabilities, how the commutator
underlies both uncertainty and non-simultaneous measurability, why confinement
plus the uncertainty principle forces a zero-point energy, and a match of each
mathematical object (state, observable, outcome, probability, dynamics) to its
role. They are the deck's recap layer.

**Numerical drills.** Alongside the concept cards, each topic carries **drill**
cards that ask for a computed value — the de Broglie wavelength of a 100 eV
electron, `E₁` for an electron in a 1 nm well, the normalisation constant of
`ψ = A·x`, the minimum `Δp` for a given `Δx`, and so on — each with the worked
result. Four constant cards (ħ, hc ≈ 1240 eV·nm, mₑ, 1 eV in joules) give the
numbers the drills need.

**Mathematics.** Every key formula appears **on its own card**, ready to
recognise or to reproduce, written in **LaTeX inside `$…$`** and typeset by the
app's bundled math engine (`flutter_math_fork`) rather than as bare Unicode or
ASCII. So a student meets $\lambda = h/p$, the Schrödinger equation,
$E_n = \frac{n^{2}\pi^{2}\hbar^{2}}{2 m L^{2}}$, the orthonormality integral, the
resolution of the identity $\sum_n |n\rangle\langle n| = \hat{I}$ and the
canonical commutator $[\hat{x}, \hat{p}] = i\hbar$ as things to be read and
written, not merely described.

**Tag = topic.** Each card carries one tag naming one of the fourteen topics
above. The tag is the unit a run is narrowed by; the narrowing is the app's,
chosen by hand and never the default, and no pack-tool verb serves a card — the
tool builds, imports and checks the corpus. The topics form a **holdback graph**
at deck level (`tag_dependencies`): everything waits on `constants`, and
`operators` also waits on `hilbert`, so the mathematical scaffolding is
introduced before the topics that stand on it. The vocabulary itself is declared
once in `tag_definitions`.

The deck id (`quantum-foundations`) is stable, so a regenerated corpus keeps the
same id and re-importing reuses cards instead of duplicating them.

## The format

This is the learn_me **JSON deck document** — the same shape the engine's
`JsonDeckParser` reads and its `InterchangeDeckFileExporter` writes
(`packages/parser-json`). One document, one field mapping; a deck can go out and
come back the same deck.

```json
{
  "spec": "learn-me-deck-document",
  "version": 1,
  "deck": "quantum-foundations",
  "source_license": "CC0-1.0",
  "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
  "source": "Curated graduate-level foundations of quantum mechanics …",
  "provenance": {
    "source_url": "https://en.wikipedia.org/wiki/Mathematical_formulation_of_quantum_mechanics",
    "generated_by": "learn_me pack curator (hand-authored DeckDocument)",
    "sources": ["texts:Griffiths, Introduction to Quantum Mechanics", "…"]
  },
  "tag_definitions": [
    {"slug": "constants", "label": "constants"},
    {"slug": "hilbert", "label": "hilbert"},
    {"slug": "operators", "label": "operators"},
    {"slug": "schrodinger", "label": "schrodinger"}
  ],
  "tag_dependencies": {
    "hilbert": {"requires": ["constants"]},
    "operators": {"requires": ["constants", "hilbert"]}
  },
  "cards": [
    {
      "id": "quantum-foundations-tise",
      "front": "Write the time-independent Schrodinger equation.",
      "back": "$-\frac{\hbar^{2}}{2m} \frac{d^{2}\psi}{dx^{2}} + V(x)\psi = E\psi$, i.e. $\hat{H}\psi = E\psi$.",
      "tags": ["schrodinger"]
    }
  ]
}
```

(`tag_definitions` lists all fourteen topics, one `{slug, label}` per topic;
`tag_dependencies` gives each topic's `requires` — every topic waits on
`constants`, and `operators` also on `hilbert`.)

### Card fields

| Field | Means |
|-------|-------|
| `id` | `<deck>-<slug>`, stable per fact so a re-import reuses the card. |
| `front` | The prompt. |
| `back` | The answer. |
| `tags` | One of the fourteen topic tags the deck studies under. |

Equations are written in **LaTeX inside `$…$`** (inline) and `$$…$$` (display)
runs — `$\hbar$`, `$\psi$`, `$\int$`, `$\sum$`, `$\langle \psi | \phi \rangle$`,
`$\partial$`, `$\otimes$` — so the app's bundled math engine typesets each run
and the English prose around it stays plain text.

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
