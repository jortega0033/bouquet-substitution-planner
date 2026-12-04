# Bouquet Substitution Planner

Phase 1 of [the program](https://github.com/jortega0033/bouquet-substitution-planner/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| As a florist, I want to fill as many orders as possible with shared stems | Choose the best feasible combination of whole orders and role substitutions | The 250 small cases and planted large cases agree exactly |
| As a florist, I want to trust a large allocation | Check stock accounting, branch bounds, symmetry and state dominance | The pruned and unpruned small runs give the same objective |
| As a florist, I want to use and share the result offline | Save the checked allocations and export every used stem and substitution | The saved plan reopens with the same witness and score |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable scenario revisions and exact saved results.

Phase 1 targets up to 200 orders, 40 stem kinds and three roles per bouquet, with whole stock counts and exact nonnegative substitution costs. Timed stock is later work.

### Core method

1. Compile each allowed role combination into an exact stock-use vector and rational or integer cost. Check positive role totals, allowed kinds and forbidden pairs within a bouquet. Keep the cheapest canonical assignment among recipes with identical vectors. Derive a stable recipe signature including roles, substitutions and exclusions.
2. Implement a baseline memoized search over (next order, remaining stock vector). For each order take one legal recipe or leave it open. Maximize filled orders and then minimize substitution cost. Compare against a separately implemented exhaustive tiny enumerator. Keep original IDs in deterministic ties.
3. Add branch-and-bound with a stock-relaxation upper bound. Ignore kind compatibility and use the smallest remaining stem demand per order to bound additional fulfilled orders under aggregate stock. Apply the same bound to disjoint order-kind components where available. Nonnegative accrued cost provides a lower bound when filled count can tie. Merge symmetric orders only when their full recipe and cost signatures match, then restore stable original keys. For an equal stage and remaining stocks, dominate only a state with fewer filled orders or equal fills and higher cost. Preserve canonical ties.
4. Record each bound and its input evidence. Independently validate role assignments, forbidden pairs, aggregate stock and one exact substitution charge per choice. Compare objective with pruning both enabled and disabled on the 250 small cases. A capped search reports the best feasible result and the unresolved bound.

### Data contracts

- Catalog has stem IDs and whole counts. Orders have role counts, costs, permitted kinds and forbidden pairs. Recipe candidates retain exact counts and per-role source IDs.
- A result has filled count, exact substitution cost, assignments and stock left, proof status and its revision.

### Benchmark case

Use BS-Large with 20 disjoint groups of 10 orders each, two stem kinds per group and three roles per order. Supply 18 A stems and nine B stems per group. Roles one and two require A. Role three allows A at zero or B at cost one. Any filled order consumes three stems, so 27 stems cap each group at nine orders. Nine require all nine B stems and cost nine. The whole case proves 180 filled orders at cost 180. Run canonical and seeded shuffled inputs on the recorded CPU. Phase 1 targets a proof within 120 seconds per run.

### Local workflow and failure boundaries

Keep the exact CLI allocation and the independent checker usable offline. The browser shows a thin saved view of the selected plan, its proof status and the stock changes. Save, reopen and export the validated allocation.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. Two orders each need a focal stem and filler, with one red, one white and two fillers. A allows white at cost one or red at zero. B allows only red. Fill both with cost one and red assigned to B.
2. Removing one filler lowers the best filled count to one. An unapproved substitute or duplicated substitution charge fails independent validation.
3. Pruning both on and off returns identical filled count and cost on every small reference fixture.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/bouquet-substitution-planner/issues/1) lists the finish line. Estimated effort is 111 engineer hours.

1. Match filled count and substitution cost on 250 independent exhaustive small cases, with pruning enabled and disabled.
2. Independently verify every returned role, stem total and charge. A duplicate stem charge or unapproved substitute fails validation.
3. Prove 180 filled orders at cost 180 on the 200-order and 40-kind BS-Large fixture and its seeded shuffle within 120 seconds per run on the recorded CPU.
4. In offline Chrome, review and save a plan, restart and export the same checked assignments. Run the Python suite on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 BS-01 | Define contracts and compile exact recipes | Current scaffold | 18 |
| #3 BS-02 | Build the baseline and exhaustive oracle | #2 | 21 |
| #4 BS-03 | Add bounds, symmetry and dominance pruning | #3 | 21 |
| #5 BS-04 | Verify and time the large generated cases | #4 | 19 |
| #6 BS-05 | Build the offline order review | #5 | 16 |
| #7 BS-06 | Save, reopen and export checked plans | #6 | 16 |

BS-01 freezes recipe vectors. BS-02 establishes exact baseline and reference comparisons. BS-03 adds and checks pruning before BS-04 times the planted cases. BS-05 and BS-06 make up the final browser, save and export session.
