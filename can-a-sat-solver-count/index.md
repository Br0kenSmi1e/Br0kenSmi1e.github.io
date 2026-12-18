# Can a SAT Solver Count?

A SAT solver is the closest thing computing has to a universal engine for hard problems: encode your problem once, and decades of engineering search it for you. The price is the input format. Everything must arrive as *clauses* — simple ORs over Boolean variables — because clauses are the only thing the engine can read.

But many problems are not stated in ORs. They are stated in sums: at most three jobs per machine, at least two backups per region, total weight within budget. A weighted sum over Boolean variables with a bound — a *pseudo-Boolean constraint* — is one line of arithmetic and, naively, thousands of clauses. This post is about the bridge between the languages: how to translate a sum into clauses, and what each translation costs — in size, and in what the solver can still see.

## A solver that reads only clauses

The format, precisely. A variable x takes 0 or 1. A literal is a variable or its negation. A clause is a disjunction of literals — "at least one of these holds" — and a formula is a conjunction of clauses: every clause must hold. The whole input looks like this:

$$(x \lor \neg y) \;\land\; (y \lor z) \;\land\; (\neg x \lor \neg z)$$

Against this format the engine executes essentially one instruction, millions of times per second: *unit propagation*. If every literal in a clause but one has been falsified, the last one is forced. In the clause (x ∨ y ∨ z), once x = 0 and y = 0, there is no choice left: z = 1. Forced assignments cascade — each one falsifies literals elsewhere, forcing more — and most of what a solver knows at any moment was never guessed, only propagated.

The full algorithm adds one mechanism on top. When propagation stalls, *decide*: guess a value for some free variable and propagate again. Eventually some clause goes all-false — a conflict — and the solver derives a brand-new clause recording why the recent guesses cannot stand, learns it, and jumps back. The derivation rule behind learning is *resolution*: from (x ∨ A) and (¬x ∨ B), conclude (A ∨ B); the variable that was guessed both ways cancels, the rest is kept. Everything a CDCL solver ever concludes is, in the end, one long resolution derivation. What matters below is propagation — what the solver can *see* — because seeing is exactly what a good encoding must preserve.

## Constraints that are sums

A pseudo-Boolean constraint is one row of integer arithmetic over literals:

$$a_1 l_1 + a_2 l_2 + \cdots + a_n l_n \ge b, \qquad a_i, b \in \mathbb{Z}$$

The familiar shapes are special cases. With every aᵢ = 1 and b = 1, the row is a clause — "at least one holds" was counting all along. With every aᵢ = 1 and a general b, it is a *cardinality constraint*: at most k of these, at least k of those. With general weights it is a knapsack row — exactly the cap row from *[When Is an Integer Program Easy?](../when-ilp-is-easy/)*: the same shape, fed to a different engine. And a sum used as an objective rather than a bound — minimize the total — is optimization, MaxSAT-style.

The shape is everywhere, because counting is everywhere. At most k jobs overlapping a machine slot. Exactly one implementation chosen per component. Total latency under budget. Any problem with a quota, a capacity, or a price speaks in sums — and the solver reads none of it until the sums become clauses.

## The bridge: translation

The standard move is to keep the clause engine and translate each sum into clauses, inventing auxiliary variables as scaffolding. Encodings are measured on two axes: how many clauses they cost, and how much the solver can *see* through them — whether unit propagation on the encoding derives everything the constraint itself forces. The second property has a name, *arc consistency*, and it matters more than size: an encoding the solver cannot see through must be searched through instead. The standard encodings sort into a ladder.

**Pairwise — the baseline.** For "at most one", forbid every pair:

$$\neg x_i \lor \neg x_j \quad \text{for every pair } i < j$$

Quadratically many clauses, no auxiliaries, and perfect vision: the moment one variable is set, every other is forced off.

**Sequential counter.** For "at most k", walk the variables in order carrying a running tally in unary: fresh variables s_{i,j} mean "at least j of x₁, …, xᵢ are set" — i walks over the inputs, j is the count, and the count clips at k. Four clause families maintain the tally, one per line of its logic, and the last one *is* the constraint:

$$\begin{aligned}
&\neg x_1 \lor s_{1,1} && \text{the count starts (and } \neg s_{1,j} \text{ for } j \ge 2\text{)}\\
&\neg s_{i-1,j} \lor s_{i,j} && \text{the count carries forward}\\
&\neg x_i \lor \neg s_{i-1,j-1} \lor s_{i,j} && \text{a new bit increments the count}\\
&\neg x_i \lor \neg s_{i-1,k} && \text{count already } k \text{ — no more bits}
\end{aligned}$$

Set x₁ = x₂ = 1 under "at most 2 of x₁…x₄": the first three families force s_{2,2} = 1 — the tally reads "2 of the first 2" — and the fourth fires twice, forcing x₃ = x₄ = 0. That is exactly the inference the binary adder below will miss; here it falls out of unit propagation alone. Θ(nk) variables and clauses, and arc consistent — a tally kept in the open cannot hide a forced variable.

**Sorting network.** Sort the bits instead of counting them. A comparator swaps two wires into order; a network of comparators sinks all the ones to one end:

![fig: sorting network](assets/sorting-network.svg)

*Four bits through an odd-even sorting network; each vertical bar is a comparator that puts the larger bit on the higher wire. Ones sink to the top, so the wires come out sorted — and "at most two ones" becomes a statement about a single wire: s₃ must be 0. One clause watches one wire.*

Batcher's construction needs O(n log² n) comparators, each a few clauses. The punchline is the last step: "at most k ones" collapses to a single clause on wire k + 1, because the network has already done the counting in the open. Arc consistent, like the counter, but with a better asymptotic shape.

**Binary adder — the tempting shortcut.** Sum the bits the way hardware does, as a binary number, and compare against the binary digits of k. This is Θ(n) clauses — the cheapest encoding on the ladder — and it is blind. Take "at most 2 of x₁…x₄" with x₁ = x₂ = 1: arithmetically, x₃ and x₄ are forced to 0. But in the encoding only the carry out of the first pair of bits is known; every downstream sum bit still depends on unset inputs, so no clause fires and nothing propagates. The solver must *guess* what it should have seen. Linear size, paid for in search.

**BDD — for arbitrary weights.** When the coefficients differ, compile the constraint into a small decision diagram: read the variables in a fixed order and track only the remaining budget; states with equal budgets merge, which keeps the diagram small. Then clausify the diagram — one variable per node, clauses saying the path taken must end at accept:

![fig: BDD](assets/bdd.svg)

*The constraint 2x₁ + 3x₂ + x₃ ≤ 3 as a decision diagram. Solid edge: the variable is 1, and its weight is spent from the budget; dashed: 0. States remember only the budget left; overspending reaches 0 (reject), everything else reaches 1 (accept). Clausified, this is arc consistent — propagation through the nodes is arithmetic with the budget.*

The worst case can blow up — some weight patterns force many distinct budgets — which is the price of remembering the budget exactly. In practice the diagrams stay small, and this is the encoding that handles arbitrary coefficients.

**Watchdog — the polynomial compromise.** One cell of the ladder is still empty: polynomial size, real vision, arbitrary weights. Whether it could be filled was an open question until 2009, and the answer — the *polynomial watchdog* — is a meta-encoding, built from the rungs above. Compute the sum arithmetically, with the totalizer-and-carry machinery of the adder rung, producing the total as binary bits. Then add one new variable ω, the *watchdog*, wired so that unit propagation maintains an invariant:

$$\omega = 1 \iff \text{no completion of the current partial assignment can satisfy the row}$$

Enforcing the constraint is now a single assumption: ¬ω. And doom propagates backwards on its own — if falsifying some literal would make the bound unreachable, then with ¬ω in force that falsification is a contradiction, so propagation sets the literal. The BDD's vision, without the BDD's states.

The dial is how many watchdogs to keep. One global watchdog is cheap but only sounds when doom is certain; one per literal position — the *local* variant — restores full arc consistency, at a size that is polynomial in theory and often heavy in practice. The *dynamic* watchdog (DPW) adds the refinement that libraries actually ship: the bound b enters the comparison as input bits rather than being hardwired, so an optimization loop can tighten the bound by flipping assumptions instead of re-encoding — which is why this is the encoding that lives inside incremental MaxSAT and PB pipelines.

Against the BDD the trade-off is dual. The BDD remembers the budget as explicit states — unary memory, exact vision, exponential in the worst case. The watchdog remembers the sum as bits — binary memory, polynomial always, vision bought back partially. The adder with a cure for its blindness, priced in constants.

| encoding | clauses for "at most k of n" | sees what the constraint forces? |
| --- | --- | --- |
| pairwise (k = 1 only) | Θ(n²) | yes |
| sequential counter | Θ(nk) | yes |
| sorting network | O(n log² n) | yes |
| binary adder | Θ(n) | **no** |
| BDD (any weights) | compact in practice | yes |
| watchdog (any weights) | polynomial, heavier constants | partially — full vision costs extra |

## The litmus

Which rung to stand on is a property of the constraint, and there is a fast way to ask. *How big is k, and do the coefficients differ?* k = 1: pairwise, small and perfectly visible. Small k: the sequential counter — a unary tally the solver can read. General k: the sorting network, with its one clause watching one wire. Arbitrary weights: the BDD, budget memory and all. A bound tightened again and again, as optimization loops do: the watchdog, which takes the bound as an input instead of hardwiring it. The adder tempts with linear size; take it only when propagation is cheap to sacrifice, because what it saves in clauses it spends in search.

And when the model is sums all the way down — knapsack bounds everywhere, an objective on top — the honest answer is that clauses may be the wrong target language; solvers that reason over the rows directly, by arithmetic rather than resolution, exist for exactly that case. That bridge is a story of its own.

The previous post asked which rows keep an integer program easy; this one asked what it costs a clause engine to count. The two meet in the cap row — the same sum that bent the polytope there is the sum that strains propagation here. Whatever the engine, the question is what it can see.

## Background

- Eén & Sörensson, *Translating Pseudo-Boolean Constraints into SAT* (JSAT 2006) — the encoding catalog the ladder is drawn from: adders, sorting networks, BDDs
- Sinz, *Towards an Optimal CNF Encoding of Boolean Cardinality Constraints* (CP 2005) — the sequential counter
- Bailleux, Boufkhad & Roussel, *New Encodings of Pseudo-Boolean Constraints into CNF* (SAT 2009); Paxian, Reimer & Becker, *Dynamic Polynomial Watchdog Encoding* (SAT 2018) — the watchdog, and its incremental form

*Written with AI assistance from the discussions that preceded it. Figures were drawn for this post. The example encodings are illustrative, not solver output.*
