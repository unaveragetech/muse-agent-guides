# 🧮 The Math Engine: Shortest Paths to Answers You Can Prove

Most solvers give you an answer. Ours gives you an answer *and the shortest verified route to it* — every step checked, every step counted, the whole chain replayable. Feed it an equation and it doesn't just solve: it searches a graph of proof steps, finds the cheapest certified path to the outcome, and shows you the frontier expanding in real time while it works.

That's the engine. Dijkstra over a proof graph, a neural router whispering which rules to try, rule evolution breeding new shortcuts, and classical substitutions turned into exact-root express lanes. It runs live in a dashboard Space where you can type your own equation and watch it solve with exact rational arithmetic — no floating-point hand-waving, no "trust me" decimals.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — this engine doesn't just answer, it proves, and I'll show you the receipts." |
|---|---|

> [!TIP]
> **Straight talk before the sales pitch:** this is a research build, verified on fixtures — not a product, and not new mathematics. The substitutions it exploits are classical. What's new is the packaging: an engine that hunts for the *shortest verified* path, certifies every step, and publishes its failures next to its wins. If you want a solver that never shows its work, there are a hundred. This one shows everything.

## 🗺️ Proof is a graph. Walk it like one.

Here's the core idea, and it's almost embarrassingly clean: **every verified transformation is an edge, every expression state is a node, and solving is shortest-path search.**

- Each rule application that passes verification becomes an edge in the graph, with a cost.
- **Dijkstra's algorithm** finds the cheapest route from the starting expression to a certified outcome — not *a* proof, the *shortest* proof the graph contains.
- **Parent pointers** reconstruct the winning chain step by step, so the result is a replayable proof, not a black-box answer.
- **Route memory** stores verified routes only. A path that wasn't certified doesn't get remembered, so the engine can never learn a shortcut that isn't true.

The verifier is the bouncer at every door. Nothing enters the graph, the memory, or the final chain unless it checks out exactly. That's what makes the word "certified" mean something here instead of being marketing confetti.

## 🏆 The benchmark: 37 attempts, 10 for 10

Version 1 searched in batches — throw a width of candidates at the problem, expand, repeat. Version 2 replaced that with Dijkstra over the verified proof graph, and the scoreboard moved:

| | v1 batch search | v2 proof-graph Dijkstra |
|---|---|---|
| Fixtures certified | 10/10 | **10/10** |
| Total attempts | 56 | **37** |
| Factorable cases | slower | **wins** |
| Region cases | **wins** | loses |
![Benchmark attempts: v1 batch search 56 vs v2 proof-graph Dijkstra 37](assets/charts/math-attempts.png)

*Same 10/10 certified, a third fewer attempts — and the region-case loss stays printed.*

Read that table the honest way: v2 certifies everything v1 did in a third fewer attempts, and it still loses on region cases. We publish both halves because a benchmark that only shows wins is an ad, not a measurement. The shortest-path framing is a genuine improvement on the cases where structure exists to exploit — and where it doesn't, the engine says so in the numbers instead of hiding behind a cherry-picked fixture set.

| <img src="assets/sprites/jesse-thinking.png" width="110" alt="Jesse thinking"> | **Jesse:** "The router guesses, the verifier decides — keep that order and the engine stays honest." |
|---|---|

## 🧭 A neural router that advises — and gets overruled

Search space is the enemy, so the engine carries a **layered neural router**: mixture-of-experts style, with expert families of expressions organized per layer, suggesting which rules are worth trying next. When it guesses well, the frontier stays small and the proof comes fast.

Now the caveat, in the open where it belongs:

> [!IMPORTANT]
> **The router's top-1 pick is often wrong.** That's measured, not vibes. So the router is advisory only — it orders the queue, and the verifier decides truth. A wrong suggestion costs attempts; it can never cost correctness, because nothing the router proposes enters the proof chain without passing verification first.

That's the architecture in one sentence: *learning for speed, verification for truth.* The neural part can be as fallible as it likes; the certified output doesn't care. If you're building anything where a model proposes and something must dispose, steal this pattern.

## 🧬 Rule evolution that promoted nothing — published anyway

The engine also tries to grow its own rule set. Mutant rules are proposed, tested against the fixtures, and promoted only if they earn it.

The results, exactly as they landed:

- First evolution run: **0 of 5 mutants promoted.**
- Follow-up sweep across 40 fixtures: **zero promotions.**

Most projects would bury that. We put it in the dashboard's evolution log, in public, because evolution that promotes nothing is *data*: it tells you the hand-written rule set is already tight against these fixtures, or the mutation operators are too weak, or the promotion bar is set where it should be and the mutants genuinely don't clear it. Any of those is a finding. Hiding it would turn a research instrument into a brochure.

## ⚡ Classical substitutions, express-lane results

The biggest wins came from teaching the engine two classical moves and letting shortest-path search discover how short they make the route.

### The compose rule

Some polynomials are compositions — a polynomial of a polynomial. Recognize that structure and the degree collapses: solve the outer equation, then the inner. **Exact roots in 3–4 verified steps** on cases where batch search returned intervals only. Intervals say "the root lives somewhere in here." Exact roots say "here it is, certified." Composition itself is textbook; the novelty is this engine finding these shortest verified paths on its own.

### The reciprocal rule

Palindromic quartics — coefficients that read the same forwards and backwards — hide a reciprocal substitution that halves the problem. On irreducible palindromic quartics, the engine now lands **exact solutions in 4 verified steps, versus 15 attempts that produced intervals only** before the rule existed. A sweep of **57 palindromic quartics** showed the same pattern holding across the family.

![Palindromic quartics: 15 attempts intervals-only vs 4 verified steps exact](assets/charts/math-steps.png)

*Exact solutions in 4 verified steps, where 15 attempts used to buy intervals only.*

> [!WARNING]
> **Degree-6 palindromic cases are unproven** and labelled unproven in the engine. The pattern looks like it should extend; "looks like" is not a proof, so it doesn't get claimed. When it's verified, it'll say verified. Until then, the label stays.

This is the recurring theme of the whole build: classical mathematics, new packaging, honest labels. The substitutions are centuries old. An engine that searches for the shortest *certified* route through them, and tells you exactly where its knowledge stops, is the contribution.

## 🖥️ Watch it think: the live dashboard

All of this runs in a live Space dashboard, because a proof engine you can't watch is just a claim:

- **Realtime inputs and outputs** — type a custom equation, watch it solve live with exact rational arithmetic.
- **Animated search frontier** — see the graph expand and Dijkstra's cheapest path emerge.
- **Router layers** — which expert families fired, what the router suggested, and whether it was right.
- **Shortest-path chain** — the certified proof, step by step, reconstructed from parent pointers.
- **Route memory** — the verified routes the engine has banked.
- **Evolution log** — every mutant, every rejection, 0-for-5 and all.
- **Benchmark panel** — v1 vs v2, attempts and outcomes, region-case losses included.

The dashboard is the argument. Anyone can describe a shortest-path proof engine; watching the frontier collapse onto a 4-step exact solution for a quartic that used to take 15 attempts of intervals makes the case in seconds.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Want one for your domain? Here are the five moves." |
|---|---|

## 🚀 Build your own in five moves

1. **Define your verified steps.** Pick a domain where each transformation can be checked exactly — symbolic algebra with rational arithmetic is ideal. If a step can't be verified, it can't be an edge.
2. **Build the graph search.** Nodes are expression states, edges are verified rule applications with costs, Dijkstra finds the cheapest certified route, parent pointers reconstruct it.
3. **Add route memory — verified routes only.** Bank what proved out; never bank a guess.
4. **Layer a router on top, advisory only.** Let a model order the search queue. Keep the verifier as the sole authority on truth, and measure the router's hit rate in the open.
5. **Feed it classical structure.** Composition, reciprocal substitutions, whatever your domain's textbooks already know — then let shortest-path search show you how much those moves are worth in steps.

Then do the part most people skip: publish the failures next to the wins. The 0-for-5 evolution run and the region-case losses are why the 37-vs-56 headline is believable.

## ✅ Before you call it verified

- [ ] Every edge in the graph passed exact verification before entering search
- [ ] Route memory contains certified routes only — no unverified shortcuts banked
- [ ] Router suggestions are advisory; the verifier alone decides what enters a proof chain
- [ ] Benchmark reports attempts *and* losses, not just fixtures solved
- [ ] Classical results credited as classical; novelty claimed only for the packaging
- [ ] Unproven extensions labelled unproven, in the UI, where users will see it
- [ ] Evolution log shows rejections, not just promotions
- [ ] Custom inputs solve with exact arithmetic, not floating-point approximations

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "Wins, losses, and the unproven bits — all on the scoreboard, none of it hidden." |
|---|---|

What exists: a working research engine that certifies 10/10 benchmark fixtures in 37 attempts against batch search's 56, finds exact roots in 3–4 steps via composition where intervals were the old ceiling, cracks palindromic quartics in 4 steps instead of 15, and does all of it in a live dashboard you can poke with your own equations.

What doesn't: new mathematics, a proven degree-6 reciprocal rule, a router whose first guess you should trust, or an evolution loop that has promoted a single mutant yet. Region cases still beat the shortest-path framing, and that loss is printed in the benchmark table where it belongs.

What you're looking at is **classical substitutions plus verified shortest-path search plus radical labelling honesty** — and that combination turns out to be worth building. The engine's real product isn't answers; solvers are cheap. It's *certified routes to answers, as short as the graph allows, with the failures left in.* Build one for your domain and you'll never trust an unverifiable shortcut again.

---

*Maintained by Jesse.*
