# When Is an Integer Program Easy?

Integer programming is NP-hard — a statement about the worst case over all instances. In practice the spread is enormous: some integer programs solve to proven optimality in seconds, while smaller ones run for days. The difference is not the solver and not the size. It is the shape of the constraints.

This post is about one shape that makes an integer program easy — selections on a partial order — and about the geometry of what happens when other shapes are added on top.

## A partial order of candidates

The problems I have in mind share one skeleton. There is a collection of things you might select — call them elements — and each one carries its own price, known in advance. The only complication is that some elements depend on others: to take X, you must also take B, because X is built out of B, or requires B done first. Choose a subset that respects every dependency, at minimum total price — that is the whole problem.

This setup is more common than it looks. Selecting a portfolio of projects with prerequisites between them. Selecting which packages to install when packages declare what they need. Selecting which intermediate results to compute when each intermediate is assembled from smaller ones. In every case the individual choice is trivial — an element and its price tag — and the entire difficulty lives in the web of dependencies between the choices.

The dependencies deserve a closer look, because they carry the whole structure. Two observations. First, no cycles: if X requires B and B requires X, the two can never be selected apart — merge them into one element, or the instance is infeasible. Quotienting away these mutual knots, the relation is acyclic. Second, dependence is transitive: if X requires B and B requires D, then taking X commits you to D as well. An acyclic, transitive relation is a partial order — so the input is not just a bag of elements, it is a fixed map of *what requires what*, given before any decision is made. Nothing about the order is chosen; only the selection is.

A legal selection is one that respects the dependencies. Whenever X is in, everything below X is in. In the language of the order, that is a *downward-closed set* — an order ideal:

![fig: poset](assets/poset.svg)

*A selection is legal exactly when it is closed: whatever you take, you take its whole downward cone. Right panel: one violated edge — X is in, but B, which X requires, is out.*

Encode it as an integer program:

$$\text{minimize } \sum_e c_e x_e \quad \text{subject to } x_X \le x_B \text{ for every dependency } X \to B, \quad x_e \in \{0, 1\}$$

Each element carries its own price, and each dependency edge contributes one row. This is a full integer program. And it has a secret, visible already in the rows: each one contains exactly one +1 and one −1. A row never says anything but "this cannot exceed that." Everything that follows is about what that shape buys.

## The relaxation never branches

The standard trick is to drop integrality and keep the rows:

$$x_e \in \{0, 1\} \quad \rightarrow \quad 0 \le x_e \le 1$$

That is a linear program, and linear programs are fast. The danger is fractional answers — half-selecting an element is legal in the relaxation and meaningless as a decision. When the optimum comes back fractional, the solver must branch: force a variable to 0 or to 1, re-solve, recurse. That recursion is where integer programs spend their time.

So the whole question is geometric. An objective is a family of parallel lines, and solving the LP means pushing the line as far as it can go: it last touches the feasible region at a corner — or along a whole edge, when the objective is parallel to it, but then that edge's corners are optimal too. Either way, some corner is always optimal. So: can a corner be fractional?

![fig: closure polytope](assets/polytope-closure.svg)

*Each axis is one selection variable — 0 not taken, 1 taken, anything between a fractional blend. The green triangle is every relaxed solution satisfying the closure row x_A ≤ x_B. Push the objective line as far as it can go and it last touches at a corner; every corner here is integer — so the relaxation solves the original problem outright. The red point (0.5, 0.8) is a legal relaxed solution but never an optimum: it slides along the dashed segment in either direction without breaking any row, so it is not a corner.*

For closure rows the answer is no. A fractional value shared by a group of elements can slide up or down together — the constraints only compare values, and equal values are mutually compatible — so a fractional point is never pinned. Corners exist only where every layer has slammed into a hard boundary, and the only hard boundaries here are 0 and 1. The relaxation's optimum is therefore always integer, and it is a true answer to the original problem. No branching, no search: one linear solve, exact result.

The formal name for what just happened: a matrix of closure rows is *totally unimodular*, and total unimodularity implies integer vertices. The chain is sufficiency only — closure rows ⇒ total unimodularity ⇒ integral relaxation — and no converse is claimed; some non-unimodular models are integral for other reasons.

## Taxing the other rows

Pure closure models are the idealized core. Real models add rows of other shapes, and each new row is a new wall in the polytope. The question for every wall is the same: does it cut through clusters of integer points? If it only trims fractional garbage, integrality survives. If it slices through a cloud of integer solutions, it creates fractional corners between them — and each fractional corner is a place where the relaxation fails and branching begins. Rows sort into a ladder, by the damage they do.

**Local menu rows — small damage.** "Each selected element must be obtained in exactly one of a few enumerated ways." Give each recipe its own variable: for element X and recipe r in its menu, y_r ∈ {0,1} means "X is obtained by recipe r." Two row types then make the menu precise:

$$\sum_r y_r = x_X \quad \text{(if X is selected, exactly one recipe is used)}, \quad y_r \le x_B \text{ for every block } B \text{ that } r \text{ needs}$$

The second row is closure-shaped; the first is not. And the equality does hand the relaxation something meaningless: a blend of half of one recipe and half of another. But unlike the cap row's damage, the blend is confined to a single segment inside one element's neighborhood:

![fig: menu polytope](assets/polytope-menu.svg)

*Relaxing one menu row, r1 + r2 = 1. The dashed box is the relaxation of {0,1}²; the segment is everything the row allows. The endpoints are integer and real — r1 only, or r2 only. The midpoint is a legitimate point of the relaxation and a meaningless blend: half of each recipe. Every fractional point lives on this one segment, so the fix is cheap — branch once and the segment collapses:*

![fig: menu branch](assets/polytope-menu-branch.svg)

*Branching is the menu row's own remedy, and cheaper than cutting. Fix r1 = 0 and the equality forces r2 = 1: the segment collapses to a point, the blend is gone, and closure rows propagate the choice downward — r2's blocks must now exist. Solvers recognize this pattern (an SOS set) and branch on the menu as one decision rather than variable by variable. Damage: a small branch tree instead of no tree.*

**Global cap rows — medium damage.** A budget over all decisions at once — one row summing over every variable:

$$\sum_e a_e x_e \le b \quad \text{(one coefficient per element, one bound over all of them)}$$

It slices through the whole polytope:

![fig: cap row](assets/polytope-cap.svg)

*Adding one global row, x_A + x_B ≤ 1.2, to the closure rows. The wall cuts through integer points and two new fractional corners appear on the budget boundary (red). The relaxation is no longer exact — but it is one row, solvers carry specialized cuts for this shape, and the tree stays moderate.*

The solver's answer to this damage is *branch-and-cut*. Branching is the recursive splitting from before. Cutting is more surgical: derive a new row that removes a fractional corner without touching any integer point, and add it as a new wall. Knapsack rows come with a family of such cuts — *cover cuts* — read off the row itself. Here is the derivation for the row above. With binary variables, switching both on costs 2 — more than the budget 1.2 — so every integer solution has at most one of them on, and x_A + x_B ≤ 1 follows. Crucially, this row is implied by integrality, not by the original linear rows: continuous points like (0.6, 0.6) satisfy every original row but violate the cut. That is exactly what makes it a cut — it removes fractional points while keeping every integer point:

![fig: cap cut](assets/polytope-cap-cut.svg)

*The same polytope after one cut. The solver derives a cover cut from the cap row itself — x_A + x_B ≤ 1, valid for every integer solution — and the red region, containing both fractional corners from before, is shaved off without touching any integer point. A smaller fractional corner survives, and one branch finishes the job. Shaving keeps the tree small, which is why cap rows are medium damage, not catastrophic.*

**Disjunctive rows — catastrophic damage.** These rows arise from interactions between decisions — the one thing the pure selection problem never needed. An ordering between two elements: either X before Y, or Y before X. An exclusion: at most one of two may be taken. A conditional: if X is in, then Y must be out. Each is an either/or, and either/or is the one thing linear constraints fundamentally cannot say, for a geometric reason: the feasible set of a disjunction is a *union* of two regions, which is not convex — and every polyhedron is convex. So a disjunction must be smuggled in, and the standard smuggling device is a binary switch plus a large constant M that disables one side:

$$x_A \le 0.25 + M\delta, \quad x_B \le 0.25 + M(1 - \delta), \quad \delta \in \{0, 1\}$$

When δ = 0, the first row is real and the second row is silenced by M; when δ = 1, the reverse. But the relaxation also gets to fractionally split δ — and with M huge, the silenced rows let the feasible region balloon far past anything real:

![fig: disjunction](assets/disjunction.svg)

*Feasible set of a disjunction (green), maximizing x_A + x_B. The big-M relaxation (dashed red) covers almost the entire box; its optimum is worth 2.0 while the true optimum is 1.25, and it lands at a fractional point far from anything real. A nearly worthless bound means the branch-and-bound tree must make up the difference — and it explodes combinatorially.*

There is no such remedy here. Big-M rows offer nothing to derive cuts from, so shaving never helps — the tree must do all the work, and it explodes combinatorially. This is the row family where integer programs go to die.

## The litmus

Easiness, then, is a property of row shapes, not of the label "integer program." And there is a fast way to predict which rungs a model will occupy, before writing a single constraint. Ask of every cost and every rule: *is it a property of one choice, or of a combination?*

The price of an element, what it requires, the menu of ways to obtain it — all choice-local, all landing on the first two rungs. A discount when two things happen together, an ordering imposed between pairs — combination-shaped, landing on the third. Hardness enters a model exactly where the answer to that question flips.

## Background

- Picard, *A Survey and Synthesis of Applications of Maximum Flows and Minimum Cuts* — the closure problem as a min-cut computation, across sequencing and scheduling
- Hochbaum, *50th Anniversary Selection* — the closure structure behind famously easy open-pit-mining MIPs
- Vielma, *Mixed Integer Linear Programming Formulation Techniques* (SIAM Review 2015) — ideal formulations, and why big-M is weak
- CSTheory StackExchange, *Which integer linear programs are easy?* — the theory-side catalog: total unimodularity and beyond

*Written with AI assistance from the design discussions that preceded it. Figures were drawn for this post. The example polytopes are illustrative, not solver output.*
