# 4. Architectural Pattern

## 4.1 Chosen Pattern: Django MVT (Model–View–Template) + Service Layer
DineFlow follows Django's **MVT (Model–View–Template)** architectural pattern (an adaptation of **MVC**), augmented with a clean **Service Layer** (`services.py`) for complex domain algorithms:
- **Models (`models.py`):** Encapsulate database schema, constraints (e.g., `OneToOneField` on `Payment.bill` for idempotency), and entity properties (`MenuItem.margin`, `KitchenTicket.is_late`).
- **Views (`views.py`):** Handle HTTP requests, `@login_required` authorization, form validation, and render HTML templates or HTMX/fetch partials.
- **Templates (`templates/`):** Present the 5 live-synced staff screens (`Floor`, `Kitchen`, `Bookings`, `Menu`, `Billing/Analytics/Takings`).
- **Services (`services.py`):** Isolate pure business logic (`find_best_fit_table`, `record_bill_payment`, `compute_menu_engineering`, `compute_takings_summary`) for unit testing and reuse.

## 4.2 Why This Pattern Fits DineFlow
1. Cleanly separates the 3 team members into 3 modular Django apps (`floor_kitchen`, `bookings_menu`, `billing_analytics`) sharing a unified database.
2. Enables fast unit testing of domain rules without coupling to HTTP views.
