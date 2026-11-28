# 9. Code Review Tools and Findings

## Tools Used
- **Flake8 (`flake8 .`):** Enforces PEP 8 formatting, unused imports (`F401`), and max line length (`100`, configured in `.flake8`).
- **Pylint (`pylint`):** Performs deep static analysis for naming conventions, missing docstrings (`C0115`), variable counts (`R0914`), and potential bugs (`E0307`).
- **GitHub Actions CI (`.github/workflows/django_ci.yml`):** Runs `flake8 .` and `python manage.py test` automatically on every push and pull request.

## Real Findings Detected & Corrective Actions Taken

1. **Unused Import (`F401`) in `billing_analytics/services.py` (Flake8):**
   - *Finding:* `TableSession` was imported from `floor_kitchen.models` but unused after refactoring `get_or_create_bill`.
   - *Fix:* Removed the unused `TableSession` import.
2. **Unused Import (`F401`) in `billing_analytics/tests.py` (Flake8):**
   - *Finding:* `Bill` was imported in `tests.py` without direct reference.
   - *Fix:* Removed `Bill` from the import list.
3. **Empty Admin Modules (`F401`) across all 4 Django apps (Flake8):**
   - *Finding:* `django.contrib.admin` was imported in `accounts/admin.py`, `bookings_menu/admin.py`, `floor_kitchen/admin.py`, and `billing_analytics/admin.py` without registering models.
   - *Fix:* Registered all 14 domain models in Django Admin (`StaffProfile`, `Customer`, `MenuCategory`, `MenuItem`, `DiningTable`, `Reservation`, `WaitlistEntry`, `TableSession`, `OrderItem`, `KitchenTicket`, `Bill`, `Payment`, `HistoricalDailySummary`, `MonthlyFinancialSummary`).
4. **Line Length Violations (`E501`) in `billing_analytics/views.py` (105 chars), `bookings_menu/views.py` (101 chars), and `seed_dineflow.py` (102 chars) (Flake8):**
   - *Finding:* Flash message f-string, module docstring, and seed tuple exceeded the 100-character limit.
   - *Fix:* Wrapped/shortened all 3 lines; re-ran `flake8 .` with **0 errors/warnings**.
5. **Missing Meta Class Docstrings (`C0115`) & High Local Variable Count (`R0914`) (Pylint):**
   - *Finding:* `pylint` flagged `C0115: Missing class docstring` on inner `Meta` classes in `models.py` and `R0914: Too many local variables (39/15)` in `seed_dineflow.py:handle()`.
   - *Documented Action:* Inner Django `Meta` classes follow Django convention (no docstring needed); `seed_dineflow.py` is a one-off CLI seeder where flat sequential setup improves readability over splitting into micro-helpers.

## Automated CI Verification
![GitHub Actions CI](assets/git/ci_actions_green.png)
