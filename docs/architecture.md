# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `bouquet_substitution_planner/server.py` | BS-01 | Loopback entry point and static resource allowlist. |
| `bouquet_substitution_planner/contracts.py` | BS-01 | Define stem stock, roles and options. |
| `bouquet_substitution_planner/recipes.py` | BS-02 | Compile admissible stem-use vectors. |
| `bouquet_substitution_planner/allocation.py` | BS-03 | Allocate shared stock across all orders. |
| `bouquet_substitution_planner/oracle.py` | BS-04 | Check small orders independently. |
| `bouquet_substitution_planner/browser.py` | BS-05 | Build order and substitution review views. |
| `bouquet_substitution_planner/verification.py` | BS-06 | Connect offline plan replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
