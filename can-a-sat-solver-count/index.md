# Can a SAT Solver Count?

A SAT solver is the closest thing computing has to a universal engine for hard problems: encode your problem once, and decades of engineering search it for you. The price is the input format. Everything must arrive as *clauses* — simple ORs over Boolean variables — because clauses are the only thing the engine can read.

But many problems are not stated in ORs. They are stated in sums: at most three jobs per machine, at least two backups per region, total weight within budget. A weighted sum over Boolean variables with a bound — a *pseudo-Boolean constraint* — is one line of arithmetic and, naively, thousands of clauses. This post is about the two bridges between the languages: translating sums into clauses, and teaching the solver arithmetic — and about the gap between the bridges, which turns out to be a single rounding step.

## A solver that reads only clauses

The format, precisely. A variable x takes 0 or 1. A literal is a variable or its negation. A clause is a disjunction of literals — "at least one of these holds" — and a formula is a conjunction of clauses: every clause must hold. The whole input looks like this:

$$(x \lor \neg y) \;\land\; (y \lor z) \;\land\; (\neg x \lor \neg z)$$

Against this format the engine executes essentially one instruction, millions of times per second: *unit propagation*. If every literal in a clause but one has been falsified, the last one is forced. In the clause (x ∨ y ∨ z), once x = 0 and y = 0, there is no choice left: z = 1. Forced assignments cascade — each one falsifies literals elsewhere, forcing more — and most of what a solver knows at any moment was never guessed, only propagated.

The full algorithm adds one mechanism on top. When propagation stalls, *decide*: guess a value for some free variable and propagate again. Eventually some clause goes all-false — a conflict — and the solver derives a brand-new clause recording why the recent guesses cannot stand, learns it, and jumps back. The derivation rule behind learning is *resolution*: from (x ∨ A) and (¬x ∨ B), conclude (A ∨ B); the variable that was guessed both ways cancels, the rest is kept. Everything a CDCL solver ever concludes is, in the end, one long resolution derivation. Two things to hold onto: propagation is what the solver can *see*, and resolution is what it can *prove*. Sums strain both.

## Constraints that are sums

A pseudo-Boolean constraint is one row of integer arithmetic over literals:

$$a_1 l_1 + a_2 l_2 + \cdots + a_n l_n \ge b, \qquad a_i, b \in \mathbb{Z}$$

The familiar shapes are special cases. With every aᵢ = 1 and b = 1, the row is a clause — "at least one holds" was counting all along. With every aᵢ = 1 and a general b, it is a *cardinality constraint*: at most k of these, at least k of those. With general weights it is a knapsack row — exactly the cap row from *[When Is an Integer Program Easy?](../when-ilp-is-easy/)*: the same shape, fed to a different engine. And a sum used as an objective rather than a bound — minimize the total — is optimization, MaxSAT-style.

The shape is everywhere, because counting is everywhere. At most k jobs overlapping a machine slot. Exactly one implementation chosen per component. Total latency under budget. Any problem with a quota, a capacity, or a price speaks in sums, and the question is who does the arithmetic: the encoding, or the solver.

## The first bridge: translation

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

| encoding | clauses for "at most k of n" | sees what the constraint forces? |
| --- | --- | --- |
| pairwise (k = 1 only) | Θ(n²) | yes |
| sequential counter | Θ(nk) | yes |
| sorting network | O(n log² n) | yes |
| binary adder | Θ(n) | **no** |
| BDD (any weights) | compact in practice | yes |

A good encoding restores the solver's sight. It does nothing for its logic — the learned clauses are still resolution, and resolution has a blind spot exactly where the sums live.

## The second bridge: arithmetic

The blind spot, in its classic form: n + 1 pigeons, n holes. As pseudo-Boolean rows the instance is six lines long (for n = 2) — each pigeon occupies at least one hole, each hole holds at most one pigeon:

![fig: pigeonhole](assets/pigeonhole.svg)

*Three pigeons, two holes, one variable per pigeon–hole pair. Summing the three pigeon rows: the six variables sum to at least 3. Summing the two hole rows: they sum to at most 2. Both sums run over the same six variables — so 3 ≤ 2, and the instance is refuted by two additions.*

That is the entire proof: add three rows, add two rows, compare. Clause solvers cannot find it — not this solver or that solver, but resolution itself: the shortest resolution proofs of pigeonhole principles grow exponentially in n (Haken, 1985). CDCL solvers drown on instances a child can refute, because the proof is *counting*, and clauses cannot count.

The rules that legalize those two additions are called *cutting planes*. A row may be added to another row, or multiplied by a positive constant — and, the powerful one, *divided*: if a common divisor d divides every coefficient, divide through and round the bound down:

$$2x + 2y \le 3 \;\;\xrightarrow{\div\, 2,\ \text{round}}\;\; x + y \le \lfloor 1.5 \rfloor = 1$$

Rounding is sound because the left side is always an integer: a sum that cannot reach 1.5 cannot reach anything above 1 either. And this wall should look familiar — it is the cover cut from the previous post, the one that shaved the fractional corners off the cap polytope:

![fig: rounding](assets/rounding.svg)

*The same wall twice. Dashed: the row 2x + 2y ≤ 3 as the relaxation sees it, with fractional corners (1, 0.5) and (0.5, 1) on its boundary. Solid: after one division-and-round, x + y ≤ 1 — the red region is cut away, every integer point kept. The previous post derived this cut from geometry, by looking at which points are integer; cutting planes derives it from arithmetic, by rounding. Same wall, seen from the feasible region and from the proof system.*

A native pseudo-Boolean solver, then, keeps the rows as rows. Propagation reads a row directly: a literal is forced when the slack left in the row can no longer cover its coefficient. Conflict analysis generalizes resolution: align the conflicting rows on the pivot variable, multiply so the pivots match, add to cancel — resolution is the special case where every row is a clause — and divide-and-round when the coefficients allow. RoundingSat, the strongest of these solvers, rounds *deliberately* until the learned row is itself conflicting, keeping every derivation inside the strong fragment of cutting planes; Sat4j and Galena built earlier versions of the same machinery.

If the reasoning is exponentially stronger, why do clause solvers still win most benchmarks? The answer is constants, not exponents. Watched literals make clause propagation nearly free — two pointers per clause, touched only when one of them moves — while a row must have its coefficients scanned. Learned rows grow fat coefficients that must be continuously tamed. And most benchmarks are clause-native: their arithmetic content is low, so the stronger rule rarely fires. Where the arithmetic *is* the problem — counting-heavy instances, optimization over a sum objective — the tables invert, and the PB solvers win outright. One quieter dividend: since every inference is an arithmetic rule, the whole run can be emitted as a machine-checkable certificate (VeriPB), and counting arguments that would be astronomical as resolution derivations check in seconds.

## The litmus

Which bridge to take is a property of the model, and there is a fast way to ask. *Is the arithmetic decoration on top of the choices, or is the arithmetic the problem?* A scheduling instance with a few at-most-k rows: encode — a sorting network per row — and keep the clause engine; propagation sees everything and the search stays on rails. An instance that is a system of sums — knapsack bounds everywhere, an objective on top: translate nothing, and hand it to a solver that counts.

The two posts meet here. The previous one asked which rows keep an integer program easy and found a geometry of walls and cuts; this one asked which rows a clause engine can read and found the same wall — rounded down — doing duty as a proof rule. The geometry of cutting and the arithmetic of counting are one subject, seen from two sides.

## Background

- Eén & Sörensson, *Translating Pseudo-Boolean Constraints into SAT* (JSAT 2006) — the encoding catalog the ladder is drawn from: adders, sorting networks, BDDs
- Sinz, *Towards an Optimal CNF Encoding of Boolean Cardinality Constraints* (CP 2005) — the sequential counter
- Roussel & Manquinho, *Pseudo-Boolean and Cardinality Constraints* (Handbook of Satisfiability, 2nd ed.) — native PB solving and conflict analysis over rows
- Buss & Nordström, *Proof Complexity and SAT Solving* (Handbook of Satisfiability, 2nd ed.) — resolution, cutting planes, and the pigeonhole that separates them
- RoundingSat and VeriPB — a solver that rounds, and the checker that makes its proofs auditable

*Written with AI assistance from the discussions that preceded it. Figures were drawn for this post. The example encodings and proofs are illustrative, not solver output.*
