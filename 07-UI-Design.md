# 7. UI Design

DineFlow uses a high-contrast **dark-slate & warm-amber hospitality POS** theme (`static/css/dineflow.css`) verified across all operational screens at `http://127.0.0.1:8000/`:

1. **Staff Login & 1-Click Role Switcher (`/accounts/login/`):**
   - Standard username/password form plus a 2×2 **1-Click Demo Role Switcher** (`Salman — Waitstaff`, `Orin — Host`, `Hasibul — Floor Manager / Cashier`, `Chef Tariq — Kitchen Chef`).
2. **Floor Map & Order Entry (`/`):**
   - Top live KPI strip (`Today's Sales`, `Seated Guests`, `Waiting Parties`, `Urgent Alerts`) + active role indicator.
   - Left panel: 8 table cards (`T1`–`T8`) with distinct color-coded status pills (`Empty`, `Reserved`, `Ordering`, `Cooking`, `Eating`, `Late`, `Bill Requested`) and 4-second live polling.
   - Right panel: Active table session details, itemized order list, dish/quantity/kitchen-note form, `Send Drafts to Kitchen`, and `Request Bill`.
3. **Kitchen Display System — KDS (`/kitchen/`):**
   - Oldest-first ticket queue with red `LATE` SLA highlight at `>= 12 minutes`, `Bump Ticket` button, and live `Remaining Portions to Cook` & `Recently Bumped` sidebars.
4. **Bookings & Waitlist (`/bookings/`):**
   - Left panel: `Table-Based Reservations Timeline` + `New Reservation` form.
   - Right panel: `Walk-in Waitlist & Best-Fit Seating` queue with 1-click `Seat Best-Fit` and `Auto-Seat Best-Fit` actions.
5. **Menu Catalog (`/menu/`) & Menu Analytics (`/analytics/`):**
   - Category-grouped menu items showing `prep_cost`, `selling_price`, computed `margin`, and `Available`/`Unavailable` toggle.
   - Interactive `<canvas>` **Yearly Profit & Loss Trend** line graph and **Menu Engineering** scatter plot classifying dishes into **Stars**, **Plowhorses**, **Puzzles**, and **Dogs** with date-range and category filters.
6. **Billing (`/billing/`), Printable Receipt (`/billing/<id>/print/`) & Daily Takings (`/takings/`):**
   - Itemized bills with 5% VAT, Full/Split/Partial payment controls, Customer Due tracking, Cash/Card/bKash payment buttons, `@media print` thermal receipt, hourly sales bar chart, payment breakdown, and previous-day comparison.

### Live UI Screenshots
- ![Floor Map](assets/ui/ui_01_floor.png)
- ![Orders](assets/ui/ui_02_orders.png)
- ![Kitchen Display System](assets/ui/ui_03_kitchen.png)
- ![Reservations](assets/ui/ui_04_bookings.png)
- ![Waitlist & Best-Fit](assets/ui/ui_05_waitlist.png)
- ![Menu Catalog](assets/ui/ui_06_menu.png)
- ![Billing](assets/ui/ui_07_billing.png)
- ![Yearly P&L Trend](assets/ui/ui_08_analytics.png)
- ![Menu Engineering Matrix](assets/ui/ui_08b_analytics_matrix.png)
- ![Daily Takings](assets/ui/ui_09_takings.png)
- ![Customers Database](assets/ui/ui_10_customers.png)
