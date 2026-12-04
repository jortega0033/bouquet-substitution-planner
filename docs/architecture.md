# Architecture

Compile each allowed role combination into an exact stock-use vector and rational or integer cost. Check positive role totals, allowed kinds and forbidden pairs within a bouquet. Keep the cheapest canonical assignment among recipes with identical vectors. Derive a stable recipe signature including roles, substitutions and exclusions. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `bouquet_substitution_planner/contracts.py` | #2 BS-01 | 1 | Define contracts and compile exact recipes. |
| `bouquet_substitution_planner/recipes.py` | #2 BS-01 | 1 | Define contracts and compile exact recipes. |
| `bouquet_substitution_planner/allocation.py` | #3 BS-02 | 1 | Build the baseline and exhaustive oracle. |
| `bouquet_substitution_planner/oracle.py` | #3 BS-02 | 1 | Build the baseline and exhaustive oracle. |
| `bouquet_substitution_planner/pruning.py` | #4 BS-03 | 1 | Add bounds, symmetry and dominance pruning. |
| `bouquet_substitution_planner/benchmark.py` | #5 BS-04 | 1 | Verify and time the large generated cases. |
| `bouquet_substitution_planner/browser.py` | #6 BS-05 | 1 | Build the offline order review. |
| `bouquet_substitution_planner/verification.py` | #7 BS-06 | 1 | Save, reopen and export checked plans. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
