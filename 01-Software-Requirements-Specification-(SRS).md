# 1. Software Requirements Specification (SRS)

## 1. Introduction
### 1.1 Purpose
This SRS defines the functional and non-functional requirements for **DineFlow | Restaurant Management System**, a unified live dinner-service web application built with Python and Django.

### 1.2 Intended Audience
- Restaurant Staff (Hosts, Waitstaff, Kitchen Chefs, Cashiers/Managers)
- CSE 451 Course Instructor & Evaluators
- Development Team (Salman, Orin, Hasibul)

### 1.3 Intended Use
Coordinate front-of-house seating, table ordering, kitchen preparation, billing, and end-of-shift analytics on shared live dinner-service data.

### 1.4 Product Scope
DineFlow synchronizes 5 core operational views—**Floor**, **Kitchen (KDS)**, **Bookings & Waitlist**, **Menu & Analytics**, and **Billing & Takings**—across 9 features owned equally by 3 team members.

### 1.5 Risk Definitions
- **R1 (Double Billing):** Concurrent or repeated payment clicks could double-count daily takings. *Mitigation:* Database-level `OneToOneField` + `select_for_update()` idempotency.
- **R2 (Kitchen Bottleneck):** Delayed tickets can degrade guest experience. *Mitigation:* Oldest-first queue with a 12-minute late SLA alert.
- **R3 (Suboptimal Table Allocation):** Large tables wasted on small parties. *Mitigation:* Best-fit smallest-suitable-table algorithm.

---

## 2. Overall Description
### 2.1 User Classes and Characteristics
- **Waitstaff (Member 1 Focus):** Seats walk-ins, enters/modifies table orders, fires kitchen tickets, requests bills.
- **Kitchen Chef (Member 1 Focus):** Monitors oldest-first KDS queue, bumps completed tickets.
- **Host / Reception (Member 2 Focus):** Manages reservations, walk-in waitlist, and best-fit seating.
- **Manager / Cashier (Member 3 Focus):** Records payments, prints receipts, reviews Menu Engineering & Daily Takings.

### 2.2 User Needs
Real-time visibility of table statuses, zero-friction order-to-kitchen handoff, accurate VAT billing, and actionable dish profitability insights.

### 2.3 Operating Environment
Python 3.11+, Django 6.x, SQLite/PostgreSQL, modern desktop/tablet browsers (Chrome, Firefox, Edge).

### 2.4 Constraints
- Payment methods (Cash, Card, bKash) are recorded internally without live external payment gateway APIs.
- Built following Django MVT architecture and PEP 8 (`flake8`) standards.

### 2.5 Assumptions
Restaurant staff operate on a local or hosted network with pre-configured dining tables and menu items.

---

## 3. Requirements
### 3.1 Functional Requirements (User Story + Confirmation Format)

#### Member 1 — Salman (`floor_kitchen`)
- **DF-01: Floor Map & Table Session Lifecycle**
  - *User Story:* As a waiter, I want to view a live color-coded floor map of all tables and start/track dining sessions so I know which tables are empty, ordering, cooking, eating, late, or requesting a bill.
  - *Confirmation:*
    - Seating an empty table creates one active `TableSession` and changes `DiningTable.status` to `ordering`.
    - Attempting to seat an already-active table is rejected without creating a duplicate session.
- **DF-02: Order Entry & Modification**
  - *User Story:* As a waiter, I want to add dishes with quantities and special kitchen notes to a table's order and send drafts to the kitchen so chefs receive accurate preparation instructions.
  - *Confirmation:*
    - Draft items can be added or removed before being bumped; firing drafts creates a `KitchenTicket` and sets table status to `cooking`.
    - Bumped items cannot be deleted from the session.
- **DF-03: Kitchen Display System (KDS) & Ticket Bump**
  - *User Story:* As a kitchen chef, I want to see queued tickets oldest-first with a 12-minute late alert and bump completed tickets so Floor status updates automatically to `eating`.
  - *Confirmation:*
    - Tickets queued for `< 12` minutes show normal status; tickets queued for `>= 12` minutes are flagged `LATE`.
    - Bumping a ticket marks it `bumped`, updates remaining portions, and transitions the table to `eating`.

#### Member 2 — Orin (`bookings_menu`)
- **DF-04: Reservations & Booking Timeline**
  - *User Story:* As a host, I want to create, view, mark late, and seat table reservations so booked guests are seated smoothly on arrival.
  - *Confirmation:*
    - Creating a reservation stores guest name, party size, time, and optional table; seating it creates an active `TableSession`.
- **DF-05: Walk-in Waitlist & Best-Fit Seating**
  - *User Story:* As a host, I want walk-in parties to be automatically matched to the smallest empty table that fits their party size (or placed on the waitlist if none fits) so table capacity is maximized.
  - *Confirmation:*
    - Given empty tables of capacity 2, 4, and 6, a party of 3 is assigned to the 4-seat table.
    - If no empty table has `capacity >= party_size` (or party size `<= 0`), no table is assigned and the party stays `waiting`.
- **DF-06: Menu Catalog & Category Management**
  - *User Story:* As a manager/host, I want to manage menu items with prep cost, selling price, and availability so waitstaff only order available dishes and analytics has accurate margins.
  - *Confirmation:*
    - `MenuItem.margin` equals `selling_price - prep_cost`.
    - Toggling availability hides/restores the dish from order entry.

#### Member 3 — Hasibul (`billing_analytics`)
- **DF-07: Itemized Billing & Idempotent Payment Recording**
  - *User Story:* As a cashier, I want to generate itemized bills with 5% VAT, print receipts, and record Cash/Card/bKash payments idempotently so tables vacate cleanly and takings are never double-counted.
  - *Confirmation:*
    - Bill calculates `subtotal`, `5% VAT`, and `total`.
    - Submitting payment twice on the same bill records only 1 `Payment`, keeps Takings accurate, and resets the table to `empty`.
- **DF-08: Menu Engineering Analytics**
  - *User Story:* As a manager, I want a scatter plot classifying dishes into Stars, Plowhorses, Puzzles, and Dogs by sales volume and margin so I can optimize the menu.
  - *Confirmation:*
    - Items are classified against average volume and average margin thresholds and filterable by date range and category.
- **DF-09: Daily Takings & Shift Summary Reports**
  - *User Story:* As a manager, I want to view today's total sales, hourly breakdown, guests served, spend per guest, table turns, payment breakdown, and comparison with the previous day so I can evaluate shift performance.
  - *Confirmation:*
    - Paid bills aggregate accurately into `total_sales`, `guests_served`, `spend_per_guest`, and `cash/card/bkash` totals.

### 3.2 Non-Functional Requirements
- **Performance:** Dashboard partial polling completes within `< 200ms` locally.
- **Security:** Staff routes protected by `@login_required`; CSRF tokens enforced on all POST forms.
- **Reliability:** Atomic transactions (`transaction.atomic()`) protect seating, ticket firing, and payment recording.
- **Maintainability:** 100% `flake8` compliance and Sphinx autodoc coverage.
