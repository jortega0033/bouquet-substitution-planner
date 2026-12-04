# Bouquet Substitution Planner

Small florist order and stem substitution planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8859/ in Chrome.

    python -m bouquet_substitution_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline multi-order substitution planner that compiles allowed bouquet recipes into exact stock uses. Extend it to substitutions across several days, private stock reservations and replayable fulfillment plans.

**Score.** Count wrong maximum fulfillment, substitution costs and invalid stock usage against independent exhaustive order sets. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Fill the most bouquet orders from shared stock and explain substitutions. Match the exact filled count and substitution cost on 250 exhaustive cases. The worked plan fills two orders, with cost one. | 84 | [#1](https://github.com/jortega0033/bouquet-substitution-planner/issues/1) |
| 2 | Timed stem availability. Sixty short supply histories match independent allocations. | 86 | [#9](https://github.com/jortega0033/bouquet-substitution-planner/issues/9) |
| 3 | Locked order reservations. Fifty pinned work sets preserve existing stock promises. | 87 | [#10](https://github.com/jortega0033/bouquet-substitution-planner/issues/10) |
| 4 | Rare-stem priorities. Seventy bounded cases match exhaustive rank and stock use. | 89 | [#11](https://github.com/jortega0033/bouquet-substitution-planner/issues/11) |
| 5 | Uncertain supplier shipments. Sixty arrival scenarios reproduce their served-order counts. | 91 | [#12](https://github.com/jortega0033/bouquet-substitution-planner/issues/12) |
| 6 | Multi-day shop bundles. Thirty reports replay all order and stem balances. | 90 | [#13](https://github.com/jortega0033/bouquet-substitution-planner/issues/13) |

Phase 1 is estimated at 84 engineer hours. The full program is estimated at 527 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/bouquet-substitution-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
