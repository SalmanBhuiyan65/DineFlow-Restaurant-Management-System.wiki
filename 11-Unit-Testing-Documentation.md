# 11. Unit Testing Documentation

DineFlow uses Django's built-in `unittest` runner (`python manage.py test`). All **16 tests** pass in `6.815s`.

## Test Coverage Summary (Normal, Boundary, Invalid, Exceptional)

### Member 1 — `floor_kitchen/tests.py` (5 tests)
1. `test_seat_table_creates_active_session` *(Normal)*: Verifies seating an empty table creates an active `TableSession` and sets status to `ordering`.
2. `test_duplicate_seat_table_rejected` *(Invalid)*: Verifies seating an already-active table does not create a second session.
3. `test_send_order_to_kitchen_and_bump` *(Normal)*: Verifies adding items, firing to KDS (`cooking`), and bumping updates Floor to `eating`.
4. `test_kitchen_ticket_late_boundary_12_minutes` *(Boundary)*: Verifies 11-min ticket is not late while 12-min ticket is flagged `is_late=True`.
5. `test_cannot_remove_bumped_order_item` *(Exceptional)*: Verifies already-bumped items cannot be deleted.

### Member 2 — `bookings_menu/tests.py` (5 tests)
6. `test_best_fit_picks_smallest_suitable_table` *(Normal/Boundary)*: Party of 3 selects 4-seat table over 6-seat table.
7. `test_best_fit_returns_none_when_party_too_large` *(Boundary)*: Party of 10 remains `waiting` when max table is 6 seats.
8. `test_best_fit_invalid_zero_party_size` *(Invalid)*: `party_size <= 0` returns `None`.
9. `test_create_and_seat_reservation` *(Normal)*: Seating reservation transitions status to `seated` and table to `ordering`.
10. `test_menu_item_margin_and_toggle` *(Normal)*: Verifies `selling_price - prep_cost` margin and availability toggle.

### Member 3 — `billing_analytics/tests.py` (5 tests)
11. `test_idempotent_payment_does_not_double_count_takings` *(Exceptional/SRS)*: Paying the same bill twice creates only 1 `Payment`, keeps Takings accurate, and vacates table to `empty`.
12. `test_partial_and_due_settlement_updates_customer_balance` *(Normal)*: Partial payment stores remaining unpaid balance on `Customer` and settles cleanly later.
13. `test_overpayment_raises_value_error` *(Invalid)*: Paying more than `due_amount` raises `ValueError`.
14. `test_invalid_payment_method_raises_value_error` *(Invalid)*: Unsupported payment method raises `ValueError`.
15. `test_menu_engineering_and_yearly_pnl` *(Normal)*: Classifies dishes into Menu Engineering quadrants and computes Yearly P&L net profit.

### Shared — `accounts/tests.py` (1 test)
16. `test_switch_role_logs_in_demo_user` *(Normal)*: Demo role switcher authenticates the matching `StaffProfile` user.
