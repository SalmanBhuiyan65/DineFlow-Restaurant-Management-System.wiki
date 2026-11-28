# 8. Nielsen's Usability Heuristics Evaluation

## Tools & Inspection Method
We evaluated the live DineFlow UI (`Floor`, `Kitchen`, `Bookings & Waitlist`, `Menu Analytics`, `Billing`, `Takings`) using **browser accessibility-tree / DOM inspection** and **manual heuristic walkthrough** against **Nielsen's 10 Usability Heuristics**.

## Issues Identified & UI Improvements Implemented
1. **Unassociated Form Labels (Accessibility & Error Prevention):**
   - *Finding:* In `bookings_dashboard.html` (`New Reservation` and `Add Walk-in Party`), `<label>` elements lacked `for`/`id` bindings, and `menu_analytics.html` filter `<select>`s lacked `aria-label` attributes.
   - *Fix:* Added explicit `for`/`id` pairs on all booking/walk-in inputs and `aria-label` attributes on the analytics filter dropdowns.
2. **Low Visual Distinction Between `Empty` and `Eating` Status Badges (Match & Recognition):**
   - *Finding:* Both `empty` and `eating` table pills used similar green/teal hues on the Floor Map.
   - *Fix:* Updated `.status-empty` in `static/css/dineflow.css` to neutral slate-gray (`#cbd5e1`) so occupied `eating` tables (`#6ee7b7` green) stand out immediately.
3. **Active Role Visibility in Header (Visibility of System Status):**
   - *Finding:* The 1-click Role Switcher buttons (`Host`, `Waiter`, `Kitchen`, `Manager`) did not highlight which role was currently active.
   - *Fix:* Highlighted the active role button with `.btn-primary` (warm amber) in `templates/base.html`.

## Mapping to All 10 Nielsen Heuristics
1. **Visibility of System Status:** Live KPI bar, active role highlight, 4s auto-polling, and 12-min `LATE` badge.
2. **Match Between System and Real World:** Authentic hospitality terms (`Bump Ticket`, `86'd`, `Best-Fit`, `Table Turns`, `Stars/Plowhorses/Puzzles/Dogs`).
3. **User Control and Freedom:** Draft items can be removed before bumping; 1-click Role Switcher.
4. **Consistency and Standards:** Uniform dark-slate cards, status pills, and button hierarchy across all 7 routes.
5. **Error Prevention:** DB-level `OneToOneField` + `select_for_update()` prevents double-billing; bumped items cannot be deleted.
6. **Recognition Rather Than Recall:** Prices shown inline in order dropdowns; table cards show guest count, subtotal, and elapsed minutes.
7. **Flexibility and Efficiency of Use:** 1-click `Auto-Seat Best-Fit` and 1-click `Bump Ticket`.
8. **Aesthetic and Minimalist Design:** Focused split-pane layouts and `@media print` receipt view.
9. **Help Users Recognize, Diagnose, and Recover from Errors:** Clear flash messages (`success`, `warning`, `error`) at the top of every view.
10. **Help and Documentation:** `README.md` runbook, Sphinx API docs, and 12-page GitHub Wiki.
