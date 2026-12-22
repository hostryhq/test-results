# Second UI re-check of restaurant demo UX fixes (manual, browser)

Bundle `assets/index-lf8S9CJw.js`, app-restaurant e73c97e with ui-kit f029211. Claude in Chrome; iframes of 1366x768, 1366x650, 800x1280, 360x740. Seeded demo data only. Times in summary.json: start is approximate.

Result: fail on one item. 8 partly findings, RC-1..15, H1..H5, M1, M3, M5 closed. M4 partly (counted as failed). M2 not checkable (skipped).

First failure:
- M4 / R2-2: exception row shows -₹27.00 for a discount approved as -₹72.00.

Other new defects: R2-3 (Medium, fully paid table still reads Billed), R2-1 (Low, bill lines hidden on Pay after widening from phone width). Full table: `docs/reviews/2026-12-23-restaurant-demo-ux-recheck-2.md` in the hostry repo.

Artifacts: `artifacts/`.
