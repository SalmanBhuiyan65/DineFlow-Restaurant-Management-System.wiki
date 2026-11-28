# 6. Source Code Documentation Tool (Sphinx)

DineFlow uses **Sphinx (`sphinx-build` v9.2.0)** with `sphinx.ext.autodoc`, `sphinx.ext.napoleon`, and `sphinx_rtd_theme` to auto-generate HTML API documentation from Python Google-style docstrings.

## 6.1 Installation & Setup
```bash
pip install sphinx sphinx-rtd-theme
sphinx-build -b html docs docs/_build/html
```
Configuration files:
- `docs/conf.py` — Configures `DJANGO_SETTINGS_MODULE`, `autodoc`, `napoleon`, and `sphinx_rtd_theme`.
- `docs/index.rst` — Root documentation landing page.
- `docs/modules.rst` — Groups API docs by team member (`floor_kitchen`, `bookings_menu`, `billing_analytics`, `accounts`).

## 6.2 Documentation Format & Conventions
All models, domain services, and views use **Google-style docstrings** (`Args:`, `Returns:`, `Attributes:`) parsed by `sphinx.ext.napoleon`:
```python
def find_best_fit_table(party_size):
    """Find the smallest empty DiningTable that fits ``party_size``.

    Args:
        party_size: Positive integer number of guests.

    Returns:
        The best-fitting ``DiningTable`` instance, or ``None`` if no
        empty table has sufficient capacity.
    """
```

## 6.3 Generated Output
Running `sphinx-build -b html docs docs/_build/html` succeeded with `0` errors and generated:
- `docs/_build/html/index.html`
- `docs/_build/html/modules.html`
- `docs/_build/html/genindex.html` & `py-modindex.html`

![Sphinx Documentation Index](assets/sphinx/sphinx_01_index.png)
![Sphinx Autodoc Output](assets/sphinx/sphinx_02_autodoc.png)
