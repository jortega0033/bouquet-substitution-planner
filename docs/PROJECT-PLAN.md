# Bouquet Substitution Planner

Phase 1 of [the program](https://github.com/jortega0033/bouquet-substitution-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Fill more orders from shared stock | Choose substitute stems across all orders together | The worked case saves red for B |
| Keep shop recipe rules | Apply role choices and forbidden pairs | An incompatible filler is never paired |
| Share the filled orders | Export role decisions and remaining stock | The saved revision and download agree |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses up to 12 orders, 10 stem kinds, three roles per bouquet and whole stock counts. Allowed pairs and substitution costs are supplied by the shop.

### Core method

1. Each order has a count for named roles, allowed stem kinds for each role and optional forbidden kind pairs within one bouquet. Compile recipes by enumerating the allowed count splits per role. Emit a stock vector, role assignments and exact substitution cost. Keep the least-cost witness for each identical stock vector.
2. Process orders by stable key and memoize by order index and remaining stock tuple. For each order take one admissible recipe with stock available or leave the order open. Maximize filled orders and then minimize sum of substitution cost. Break objective ties with canonical order and role keys.
3. Subtract each chosen vector once and retain the role assignment. Verify all pairs and stock limits independently. Compare with direct enumeration of complete tiny order allocations. A declared state cap yields an unfinished status if the optimum is unproved.

### Data contracts

- Stock has stable stem keys and whole counts. Order holds role counts, allowed kinds and costs and forbidden pairs.
- Plan has chosen recipe per order, remaining stock, filled count, exact cost and revision.

### Local workflow and failure boundaries

Open the red and white example, inspect the substitution, then remove a filler and save the changed order plan. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Two orders each need one focal stem and one filler. Stock has one red, one white and two fillers. Order A allows red at zero or white at one. Order B allows only red. Both fit with white for A, red for B and total cost one.
2. If red and a specified filler are forbidden in one order, that pair cannot be used even if stock is available.
3. Removing one filler lowers the best filled count to one.

Match the exact filled count and substitution cost on 250 exhaustive cases. The worked plan fills two orders, with cost one.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/bouquet-substitution-planner/issues/1) lists the finish line. Estimated effort is 84 engineer hours.

1. Match the exact filled count and substitution cost on 250 exhaustive cases. The worked plan fills two orders, with cost one.
2. Verify allowed role assignments, forbidden pairs and total stock use independently. A duplicated stem cost or unapproved substitute fails validation.
3. In offline Chrome, compare the two order options, reduce filler stock, save and reopen the same plan and export.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 BS-01 Define stem stock, roles and options | The current scaffold | 13 |
| 2 | #3 BS-02 Compile admissible stem-use vectors | #2 BS-01 | 15 |
| 3 | #4 BS-03 Allocate shared stock across all orders | #3 BS-02 | 16 |
| 4 | #5 BS-04 Check small orders independently | #2 BS-01 | 14 |
| 5 | #6 BS-05 Build order and substitution review views | #4 BS-03 | 13 |
| 6 | #7 BS-06 Connect offline plan replay and export | #5 BS-04, #6 BS-05 | 13 |

Freeze inputs in BS-01. The engine follows BS-02 and BS-03. Reference work in BS-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
