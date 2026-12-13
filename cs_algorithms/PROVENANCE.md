# Provenance — computer science algorithms pack

## What the deck is

An undergraduate concept deck for **computer science algorithms**: 495 one-fact
cards grouped into eighteen topic scopes, in the learn_me `DeckDocument`
interchange format. Written for **undergraduate CS students**, and aligned to
the **CU Boulder CSCI 3104 / CSPB 3104 "Algorithms"** course — the seven
standards it is built on (big-O and complexity, divide and conquer, graph
traversal, greedy, max flow, dynamic programming, hash tables and P vs NP) plus
the extra material its catalogue description lists (advanced data structures,
sorting and order statistics, linear and integer programming, approximation
algorithms).

The deck presents algorithms as provable procedures: state the problem, give
the algorithm, argue correctness, bound the cost. Every key formula and
definition appears on its own card, several are quizzed in both directions
(recognise the term, state the definition), the algorithmic scopes carry cards
that **execute** an algorithm on a small instance or **solve** a particular
recurrence with a worked answer, and a layer of connector cards weaves several
facts into one answer (the Master-theorem cases, the exchange argument, the cut
and cycle properties, Dijkstra vs. Bellman-Ford, LP duality and approximation).

## Curriculum alignment (CU Boulder CSCI 3104)

The scope set follows the course's own topic list and its seven graded
standards. Mapping from the course topics to this deck's scopes:

| CU Boulder topic / standard | Deck scope(s) |
|-----------------------------|---------------|
| A — Big-O and Complexity | `foundations`, `complexity` |
| B — Divide and Conquer (induction, recurrences) | `recurrences`, `divide-conquer` |
| Sorting and Order Statistics | `sorting`, `order-statistics` |
| Advanced Data Structures (heaps, balanced trees, hash functions) | `data-structures`, `hashing` |
| D — Greedy Algorithms (incl. minimum spanning tree) | `greedy`, `mst` |
| Dynamic Programming | `dynamic-programming` |
| C — Graph Traversal; Shortest Paths | `graphs`, `graph-traversal`, `shortest-paths` |
| E — Max Flow | `max-flow` |
| Linear and Integer Programming | `linear-programming` |
| Approximation Algorithms | `approximation` |
| G — P vs NP (hash tables, reducibility) | `np-completeness` |

## Sources

The deck is a **hand-authored curation**: the algorithms, theorems and
complexity results are standard and appear in every undergraduate algorithms
text; the prompts and answers were written for this deck rather than copied from
any single source. The conceptual references are:

- **Cormen, Leiserson, Rivest & Stein**, *Introduction to Algorithms* (CLRS) —
  the standard course text for CSCI/CSPB 3104: complexity analysis, sorting and
  order statistics, data structures, graph algorithms, network flow, NP-complete-
  ness, approximation.
- **Kleinberg & Tardos**, *Algorithm Design* — greedy algorithms and exchange
  arguments, divide and conquer, dynamic programming, network flow, NP and
  computational intractability.
- **Roughgarden**, *Algorithms Illuminated* — asymptotic analysis, the Master
  theorem, graph and DP formulations.
- **Erickson**, *Algorithms* (freely available course notes) — the accessible
  open reference; used as the grounding complement to CLRS.
- **CU Boulder**, CSCI/CSPB 3104 course description and syllabus — the topic
  list and the seven graded standards the scope set is aligned to. Recorded at
  deck level as `provenance.source_url`.

## Conversion record

- **Tool:** hand-authored in the learn_me `DeckDocument` JSON interchange
  format (`packages/parser-json`), then checked by importing it through the
  engine. No upstream source adapter was used, because the corpus is curated
  concept cards rather than a scraped question pool.
- **Deck id:** `cs-algorithms` (stable — a regenerated corpus keeps the same id).
- **Card ids:** `cs-algorithms-<scope>-<slug>`, unique and stable per fact.
  Definition/formula cards add `-identify` (front = the term or formula) and,
  where the fact is not already asked for by a prose card, `-state`
  (front = the prompt).
- **Scopes:** `foundations`, `complexity`, `recurrences`, `divide-conquer`,
  `sorting`, `order-statistics`, `data-structures`, `hashing`, `greedy`,
  `dynamic-programming`, `graphs`, `graph-traversal`, `shortest-paths`, `mst`,
  `max-flow`, `linear-programming`, `approximation`, `np-completeness`.
- **License:** `CC0-1.0` (facts, in original wording).

### Card counts by scope

| Scope | Cards | Scope | Cards |
|-------|-------|-------|-------|
| `foundations` | 24 | `dynamic-programming` | 36 |
| `complexity` | 31 | `graphs` | 29 |
| `recurrences` | 25 | `graph-traversal` | 29 |
| `divide-conquer` | 29 | `shortest-paths` | 26 |
| `sorting` | 39 | `mst` | 20 |
| `order-statistics` | 16 | `max-flow` | 26 |
| `data-structures` | 35 | `linear-programming` | 19 |
| `hashing` | 26 | `approximation` | 17 |
| `greedy` | 26 | `np-completeness` | 42 |

**Total: 495 cards.**

## Revision history

1. First cut: eighteen scopes covering the CU Boulder CSCI 3104 topic list, one
   fact per card, with both-directions cards for the key formulas and
   definitions, execute/solve drill cards with worked answers, and connector
   cards that tie several facts into one answer.
2. Mathematics re-set in **LaTeX**: every mathematical expression in the deck
   (356 of the 493 cards carry one) was moved from Unicode symbols plus the
   interim `_{…}` / `^{…}` / `^(…)` script markup to LaTeX inside `$…$` runs, so
   each formula is typeset by the app's bundled math engine rather than shown as
   flat text. The card ids, wording, answers and card counts are unchanged —
   only the notation moved.
3. Added two `foundations` cards separating the two asymptotic axes: an
   operator map ($O \leftrightarrow \le$, $\Omega \leftrightarrow \ge$,
   $\Theta \leftrightarrow =$, $o \leftrightarrow <$, $\omega \leftrightarrow >$)
   and a card stating that case (best/worst/average) and bound
   ($O$/$\Omega$/$\Theta$) are independent axes — the notation does not pick the
   case, and any case can be written in any notation. 493 → 495 cards.
4. **Scope order declared** (2026-12-11): a deck-level `scope_prerequisites`
   floor. `foundations` is the root (no prerequisites); the other seventeen
   scopes require it, so the vocabulary is introduced before the algorithms that
   use it. Deliberately shallow — a floor, not a curriculum. Card ids, wording
   and the 495 count are unchanged.
5. **The one-label rewrite** (2026-12-13): the engine folded `scope`/`domain`
   into one slug vocabulary and the document gained its own marker, so each
   card's `domain` + `scope` pair is now a single `tags` label (the topic,
   slugged) and the deck-level `scope_prerequisites` floor became
   `tag_dependencies` — the same graph, now keyed by tag. The eighteen topics are
   declared once in `tag_definitions`. The document is marked
   `"spec": "learn-me-deck-document"` + `"version": 1`. Card ids, wording, the 495
   count and the graph are unchanged.

Card ids are the file's `id` (the engine matches on it), so a re-import
refreshes the facts of the existing cards in place and adds the new ones — no
duplicates.

## Verification

Imported end-to-end through the engine's own `JsonDeckParser` into a scratch
store (`LEARN_ME_DB_PATH` pinned to a temp dir): all 493 cards imported with no
issues; each of the eighteen scopes reads independently (`--scope`) and the
per-scope counts sum to 495; the imported cards schedule on **SM-2** (the
engine's default when a pack states no algorithm), matching the house
`sm2` convention.
