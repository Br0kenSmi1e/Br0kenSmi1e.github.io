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

The standard move is to keep the clause engine and translate each sum into clauses, inventing auxiliary variables as scaffolding. A translation is measured on two axes: how many clauses it costs, and how much the solver can *see* through it — whether unit propagation on the encoding derives everything the constraint itself forces. The second property has a name, *arc consistency*, and it matters more than size: an encoding the solver cannot see through must be searched through instead.

**The naive attempt: compile to a circuit.** A linear constraint is arithmetic, and hardware already does arithmetic — so build the constraint as a digital circuit: split the weights into binary digits, sum the bits with adder gates, compare the output bits against the bound's digits. Then the generic circuit-to-clauses compiler, Tseitin's transformation, takes over: one fresh variable per gate output, a few clauses per gate pinning down its truth table — z = x ∧ y becomes (¬x ∨ ¬y ∨ z), (x ∨ ¬z), (y ∨ ¬z). Correctness is automatic, size is Θ(n) — as cheap as an encoding gets. If clauses were the whole story, the problem would end here.

But Tseitin preserves truth, not visibility. A gate's clauses fire only when its inputs are pinned enough to fix the output — a gate with an unknown input concludes nothing — and in an adder every output bit sits downstream of a carry chain that touches *every* input, so partial assignments pin almost nothing. Take "at most 2 of x₁…x₄" with x₁ = x₂ = 1: arithmetically, x₃ and x₄ are forced to 0. In the circuit, the first adder's carry is known, but every downstream gate still has an unset input — no clause fires, nothing propagates, and the solver must *guess* what it should have seen, paying one conflict per guess. The arithmetic was right there; the circuit hid it. Worse, it hid it unnameably: the fact "two inputs in this column are already set" is not any variable's value, so no clause can even state it.

**The watchdog: the adder, cured.** The fix — what solver libraries ship for general sums — keeps the circuit and redesigns it for visibility. Split each weight into binary digits and put the literal into one *bucket* per 1-bit: a bucket for the 1s, one for the 2s, the 4s, and so on. But count each bucket *in unary*: fresh tally variables s₁, s₂, …, where sⱼ means "at least j of the bucket's inputs are set". These are the names the adder lacked — auxiliary variables are not overhead, they are vocabulary — and the tally's clauses fire as soon as j inputs are known, so unit propagation reads the count exactly. Each bucket emits its parity as one bit of the total and passes its pairs upward as a carry:

![fig: watchdog](assets/dpw.svg)

*Encoding 2x₁ + 3x₂ + x₃ ≤ 3. x₂ has weight 3 = 2 + 1, so it enters both buckets. Each bucket counts its inputs in unary; the parity is a bit of the total, the pairs carry upward. The carry out of the top bucket is the watchdog ω: it fires exactly when the total reaches 4, which the bound forbids — so the encoding assumes ω = 0. (A constant offset inside the buckets shifts an arbitrary bound onto the top carry; the wiring is otherwise unchanged.)*

One variable at the top does the work the adder could not. The carry out of the last bucket — the *watchdog* ω — fires exactly when the total overshoots the bound, and enforcing the constraint is a single assumption: ¬ω. Propagation now flows *backwards* through the structure. A bucket whose carry is forbidden may not let its tally reach 2 — it has become an at-most-one constraint, and tallies propagate. Set x₂ = 1: x₂ sits in both buckets. Bucket 1's tally may not reach 2, so with x₂ in, x₁ is forced out and bucket 0's carry is forbidden; bucket 0's tally may not reach 2 either, so x₃ follows. Arithmetically, x₂ spends the whole budget of 3 and leaves room for nothing — the encoding derives exactly that, one capped bucket at a time.

So far the bound is hardwired into which carry is forbidden. The *dynamic* part removes that: the bound is wired in through assumption literals, so tightening it — solve, get a better bound, solve again — costs a new assumption, not a new encoding. That is why this is the encoding inside incremental MaxSAT and PB pipelines: polynomial in size always, propagation bought back through the buckets, and a bound that moves. Full arc consistency — every forcing the arithmetic implies, not just those that reach the carries — is available at a heavier price, one watchdog per position; the shipped form is the one above.

## The litmus

When to reach for this machinery is a property of the model, and there is a fast way to ask. *Is the arithmetic decoration on top of the choices, or is the arithmetic the problem?* Decoration — a scheduling instance with a few at-most-k rows: encode, one watchdog per row, and keep the clause engine. Sums all the way down — knapsack bounds everywhere, an objective on top: clauses may be the wrong target language, and solvers that reason over the rows directly, by arithmetic rather than resolution, exist for exactly that case. That bridge is a story of its own.

The previous post asked which rows keep an integer program easy; this one asked what it costs a clause engine to count. The two meet in the cap row — the same sum that bent the polytope there is the sum that strains propagation here. Whatever the engine, the question is what it can see.

## Background

- Eén & Sörensson, *Translating Pseudo-Boolean Constraints into SAT* (JSAT 2006) — the classic catalog of alternatives: adders, sorting networks, BDDs
- Bailleux, Boufkhad & Roussel, *New Encodings of Pseudo-Boolean Constraints into CNF* (SAT 2009); Paxian, Reimer & Becker, *Dynamic Polynomial Watchdog Encoding* (SAT 2018) — the watchdog, and its incremental form

*Written with AI assistance from the discussions that preceded it. Figures were drawn for this post. The example encodings are illustrative, not solver output.*
