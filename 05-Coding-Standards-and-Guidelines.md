# 5. Coding Standards and Guidelines

DineFlow enforces **PEP 8** using `flake8` (max line length `100`, configured in `.flake8`) and **Google-style docstrings** for Sphinx.

## 5.1 Naming Conventions
- **Classes:** `PascalCase` (e.g., `TableSession`, `KitchenTicket`, `WaitlistEntry`).
- **Functions & Variables:** `snake_case` with action verbs (e.g., `find_best_fit_table`, `record_bill_payment`).
- **Constants:** `UPPER_SNAKE_CASE` (e.g., `LATE_THRESHOLD_MINUTES = 12`, `DEFAULT_VAT_RATE = Decimal('0.05')`).

```python
# Good Practice
LATE_THRESHOLD_MINUTES = 12

def find_best_fit_table(party_size):
    """Find the smallest empty DiningTable that fits party_size."""
    if party_size <= 0:
        return None
    ...

# Bad Practice
lateLimit = 12  # Not UPPER_SNAKE_CASE
def TableFinder(n):  # Not snake_case, non-descriptive parameter
    ...
```

## 5.2 Atomic Transactions & Idempotency
State transitions affecting multiple models (`seat_reservation`, `bump_ticket`, `record_bill_payment`) must be wrapped in `with transaction.atomic():`.
