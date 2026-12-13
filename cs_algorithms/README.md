# Computer Science Algorithms pack

A curated undergraduate concept deck for **computer science algorithms**, in the
learn_me `DeckDocument` interchange format — one JSON file. A pack is exactly
what `learn_me deck import --format json` reads, so any learn_me install can
consume it without a custom import path.

**Audience: undergraduate CS students (and anyone returning to the material).**
The deck is aligned to the **CU Boulder CSCI 3104 / CSPB 3104 "Algorithms"**
core — the seven standards that course is built on (big-O and complexity,
divide and conquer, graph traversal, greedy, max flow, dynamic programming, hash
tables and P vs NP), plus the data structures, hashing, linear programming and
approximation material its catalogue description also lists. It presents
algorithms as *provable procedures* — state the problem, give the algorithm,
argue correctness, bound the cost — rather than tying anything to one
programming language, which is how the course itself is run.

## Packs

| Pack | License | Cards |
|------|---------|-------|
| `packs/cs-algorithms.json` | `CC0-1.0` | 495 |

## What is in it

The deck teaches the **algorithmic core** of an undergraduate algorithms course,
one fact per card, grouped into eighteen topics, each its own tag a student can
study independently:

| Tag | Topic | Cards |
|-------|-------|-------|
| `foundations` | What an algorithm is, pseudocode, correctness and loop invariants, the RAM cost model, best/worst/average case | 24 |
| `complexity` | Asymptotic notation (O, Ω, Θ, o, ω), growth-rate ordering, proving bounds, summations, amortized analysis, space complexity | 31 |
| `recurrences` | Recursion trees, the substitution method, the Master theorem and its three cases, change of variable | 25 |
| `divide-conquer` | The divide-and-conquer paradigm, induction, merge sort, binary search, Strassen, closest pair, FFT | 29 |
| `sorting` | Comparison sorts (insertion, selection, bubble, merge, heap, quick), non-comparison sorts (counting, radix, bucket), stability, in-place, the Ω(n log n) lower bound | 39 |
| `order-statistics` | Selection, quickselect, median-of-medians, deterministic Θ(n) selection | 16 |
| `data-structures` | Arrays, linked lists, stacks, queues, binary heaps and priority queues, BSTs, AVL/red-black trees, B-trees, union-find | 35 |
| `hashing` | Hash functions, chaining, open addressing, load factor, universal and perfect hashing, pigeonhole, the birthday paradox | 26 |
| `greedy` | The greedy paradigm, the exchange argument, interval scheduling, Huffman coding, fractional knapsack, matroids, failure cases | 26 |
| `dynamic-programming` | Memoization vs. tabulation, optimal substructure, overlapping subproblems, LCS, edit distance, knapsack, matrix-chain, LIS, coin change, DP on DAGs | 36 |
| `graphs` | Graph terminology, directed/undirected, paths and cycles, connectivity, trees and forests, DAGs, bipartiteness, adjacency list vs. matrix | 29 |
| `graph-traversal` | BFS, DFS, edge classification, connected components, strongly connected components, topological sort | 29 |
| `shortest-paths` | Relaxation, BFS, Dijkstra, Bellman-Ford, DAG shortest paths, Floyd-Warshall, negative-cycle detection | 26 |
| `mst` | The minimum-spanning-tree problem, the cut and cycle properties, Kruskal, Prim, complexities, uniqueness | 20 |
| `max-flow` | Flow networks, residual graphs, augmenting paths, Ford-Fulkerson, Edmonds-Karp, the max-flow min-cut theorem, bipartite matching | 26 |
| `linear-programming` | LP formulation, standard form, feasible region, vertices, LP relaxation, integer programming, duality, the simplex idea | 19 |
| `approximation` | Approximation ratio, the vertex-cover 2-approximation, greedy set cover, metric TSP, PTAS/FPTAS, LP rounding | 17 |
| `np-completeness` | Decision problems, P, NP, verifiers, reductions, NP-hard vs. NP-complete, Cook-Levin, SAT/3-SAT, the classic complete problems, co-NP, P vs NP | 42 |

## The card shapes

Every card is a direct prompt with one unambiguous answer, and a concept is
usually quizzed in **both directions** — from the name to its statement, and
from a description (or the formula itself) back to the name — so the deck builds
recall rather than recognition:

| Card | Front | Back | Why |
|------|-------|------|-----|
| **recognise the term** | *Adjacency list* | *A graph representation storing, for each vertex, a list of its neighbours; total space $\Theta(V + E)$.* | the term is the prompt |
| **state the equation** | *"State the Master Theorem for $T(n) = a \cdot T(n/b) + f(n)$."* | *Let $\log_b a = c$. Case 1: … Case 2: … Case 3: …* | produce the formula |
| **state a definition** | *"State the formal definition of $O(f(n))$."* | *$g(n) \in O(f(n))$ iff $\exists$ constants $c > 0$ and $n_0 \ge 0$ such that $0 \le g(n) \le c \cdot f(n)$ for all $n \ge n_0$.* | produce the formal statement |
| **compute** | *"What is the worst-case number of comparisons binary search performs on a sorted array of n elements?"* | *$\lceil \log_2 n \rceil + 1$ comparisons, i.e. $\Theta(\log n)$.* | a quantity, not a definition |
| **execute** | *"Execute BFS from vertex A on edges A–B, A–C, B–D, C–D, D–E. Give the discovery distances from A."* | *$\mathrm{dist}[A] = 0$, $\mathrm{dist}[B] = 1$, $\mathrm{dist}[C] = 1$, $\mathrm{dist}[D] = 2$, $\mathrm{dist}[E] = 3$.* | run the algorithm on a small instance |
| **solve** | *"Solve $T(n) = 2T(n/2) + n^2$."* | *Case 3 ($\log_b a = 1$, $f(n) = \Omega(n^{1+\varepsilon})$): $T(n) = \Theta(n^2)$.* | apply the theorem to a concrete recurrence |
| **connect** | *"Connect the cut property to Kruskal's algorithm."* | *Kruskal's edge choice is safe precisely by the cut property: the lightest edge joining two components is a minimum-weight edge across the cut separating them. …* | several facts woven into one answer |

**Execute and solve cards.** Alongside the concept cards, every algorithmic
topic carries cards that ask for a *worked result* rather than a definition:
run BFS/DFS/Dijkstra/a max-flow on a small graph and report the discovery
order or distances, sort a five-element list and give the comparison sequence,
solve a particular recurrence, or count the vertices of an LP's feasible region.
They are the deck's problem-solving layer, and the answer always shows the work.

**Connect cards.** A set of cards whose prompts and answers deliberately draw on
**more than one fact at once** — the relations between ideas rather than the
ideas alone: how the Master-theorem cases are chosen by comparing $f(n)$ with
$\log_b a$, how the exchange argument proves both interval scheduling's
correctness and a greedy algorithm's failure mode, how the cut property backs
Kruskal while the cycle property explains the edge it rejects, how Dijkstra's
non-negative-weight requirement is exactly what Bellman-Ford relaxes, how LP
relaxation and duality underwrite the approximation ratios. They are the deck's
recap layer.

**Mathematics.** Every key formula appears **on its own card**, ready to
recognise or to reproduce, as **real typeset mathematics**. Each mathematical
expression is a LaTeX `$…$` run that the learn_me app renders with its bundled
math engine (`flutter_math_fork`, a KaTeX port): a summation grades its limits, a
fraction gets a real bar, and bounds carry true sub- and superscripts — rather
than flat `_{…}` / `^{…}` markup or ASCII transliteration. So a student meets the
recursion-tree bound $T(n) = a\,T(n/b) + f(n)$, the Master theorem's three
cases, the arithmetic and geometric sums ($\sum_{i=1}^{n} i = n(n+1)/2$,
$\sum_{i=0}^{n} r^{i}$), the $\Omega(n \log n)$ comparison lower bound,
Strassen's recurrence
($T(n) = 7T(n/2) + \Theta(n^2) \to \Theta(n^{2.807})$) and the max-flow
min-cut statement as things to be read and written, not merely described. The
maths sits inside ordinary prose — the words around each formula stay plain
text, so a card reads as a sentence with formulas in it.

**Tag = topic.** Each card carries one tag naming one of the eighteen topics
above. The tag is the unit a run is narrowed by; the narrowing is the app's,
chosen by hand and never the default, and no pack-tool verb serves a card — the
tool builds, imports and checks the corpus. The topics form a **holdback graph**
at deck level (`tag_dependencies`): `foundations` is introduced first, and every
other topic waits on it. The vocabulary itself is declared once in
`tag_definitions`.

The deck id (`cs-algorithms`) is stable, so a regenerated corpus keeps the same
id and re-importing reuses cards instead of duplicating them.

## The format

This is the learn_me **JSON deck document** — the same shape the engine's
`JsonDeckParser` reads and its `InterchangeDeckFileExporter` writes
(`packages/parser-json`). One document, one field mapping; a deck can go out and
come back the same deck.

```json
{
  "spec": "learn-me-deck-document",
  "version": 1,
  "deck": "cs-algorithms",
  "source_license": "CC0-1.0",
  "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
  "source": "Curated undergraduate algorithms core aligned to CU Boulder CSCI 3104 …",
  "provenance": {
    "source_url": "https://www.colorado.edu/cs/cspb-3104-algorithms",
    "generated_by": "learn_me pack curator (hand-authored DeckDocument)",
    "sources": ["texts:Cormen, Leiserson, Rivest and Stein, Introduction to Algorithms (CLRS)", "…"]
  },
  "tag_definitions": [
    {"slug": "foundations", "label": "foundations"},
    {"slug": "complexity", "label": "complexity"},
    {"slug": "sorting", "label": "sorting"}
  ],
  "tag_dependencies": {
    "complexity": {"requires": ["foundations"]},
    "sorting": {"requires": ["foundations"]}
  },
  "cards": [
    {
      "id": "cs-algorithms-foundations-big-o-state",
      "front": "State the formal definition of O(f(n)).",
      "back": "$g(n) \\in O(f(n))$ iff $\\exists$ constants $c > 0$ and $n_0 \\ge 0$ such that $0 \\le g(n) \\le c \\cdot f(n)$ for all $n \\ge n_0$.",
      "tags": ["foundations"]
    }
  ]
}
```

(`tag_definitions` lists all eighteen topics, one `{slug, label}` per topic;
`tag_dependencies` gives each topic's `requires` — every topic waits on
`foundations`.)

### Card fields

| Field | Means |
|-------|-------|
| `id` | `cs-algorithms-<tag>-<slug>`, stable per fact so a re-import reuses the card. |
| `front` | The prompt. |
| `back` | The answer. |
| `tags` | One of the eighteen topic tags the deck studies under. |

Formulas are written in **LaTeX inside `$…$`**; the learn_me app typesets each
run with its bundled math engine and leaves the English prose around it as plain
text. `$…$` and `\(…\)` set inline math, `$$…$$` and `\[…\]` a display line —
the same delimiters Anki's math tool writes, so an imported Anki deck renders its
math the same way. A multi-letter name inside maths is set upright with
`\mathrm{}` (e.g. `\mathrm{dist}[v]`, `\mathrm{cost}(I)`), and an ordinary
dollar sign in prose is not treated as math.

### Why JSON (not YAML)

This is the house convention. The learn_me engine's native interchange is the
JSON `DeckDocument` above, which a JSON pack maps onto one-to-one with **zero
schema to maintain** — the parser already enforces it. YAML would have invented
a *second* schema to keep in sync instead of reusing the one the app already
reads.

## Source

Hand-curated from the standard undergraduate algorithms texts:

- Cormen, Leiserson, Rivest & Stein, *Introduction to Algorithms* ("CLRS")
- Kleinberg & Tardos, *Algorithm Design*
- Roughgarden, *Algorithms Illuminated*
- Erickson, *Algorithms* (freely available course notes)

Curriculum alignment: CU Boulder **CSCI/CSPB 3104 — Algorithms**.

Full source + license record: [PROVENANCE.md](PROVENANCE.md).

## See also

- [learn_me `parser-json`](https://github.com/taybiz/learn_me) — the reader/writer
  of this format.
- [CU Boulder — CSPB 3104 Algorithms](https://www.colorado.edu/cs/cspb-3104-algorithms)
- [Jeff Erickson, *Algorithms*](https://jeffe.cs.illinois.edu/teaching/algorithms/)
