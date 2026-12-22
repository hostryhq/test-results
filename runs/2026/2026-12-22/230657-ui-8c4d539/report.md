# UI re-check of restaurant demo UX findings (manual, browser)

Bundle `assets/index-DkvM1bBs.js`, app-restaurant 8c4d539 with ui-kit PR #4. Claude in Chrome; iframes of 1366x768, 1366x650, 800x1280, 360x740. Seeded demo data only. Times in summary.json: start is approximate.

Result: fail. 27 findings closed, 8 partly (counted as failed): UX-4, 7, 10, 13, 15, 20, 26, 35.

First failures:
- UX-4: item names invisible on tiles at 360x740.
- UX-10: manager approval dialog ignores hardware digits.
- UX-7: at 1366x650 with the cash warning, Settle covers the quick chips.

New defects RC-1..15 and full table: `docs/reviews/2026-12-23-restaurant-demo-ux-recheck.md` in the hostry repo.

Artifacts: `artifacts/`.
