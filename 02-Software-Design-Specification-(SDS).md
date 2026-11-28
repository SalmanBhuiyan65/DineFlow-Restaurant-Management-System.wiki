# 2. Software Design Specification (SDS)

## 2.1 UML Use Case Diagram

![UML Use Case Diagram](assets/01_uml_use_case_diagram.png)

```mermaid
flowchart LR
  Waiter((Waitstaff))
  Chef((Kitchen Chef))
  Host((Host))
  Manager((Manager / Cashier))

  subgraph DineFlow System
    UC1([DF-01 Manage Floor & Table Sessions])
    UC2([DF-02 Enter & Modify Orders])
    UC3([DF-03 View KDS & Bump Tickets])
    UC4([DF-04 Manage Reservations])
    UC5([DF-05 Manage Waitlist & Best-Fit Seating])
    UC6([DF-06 Manage Menu Catalog])
    UC7([DF-07 Generate Bill & Record Payment])
    UC8([DF-08 View Menu Engineering Analytics])
    UC9([DF-09 View Daily Takings Report])
  end

  Waiter --- UC1
  Waiter --- UC2
  Chef --- UC3
  Host --- UC4
  Host --- UC5
  Host --- UC6
  Manager --- UC7
  Manager --- UC8
  Manager --- UC9
```

---

## 2.2 Use Case Narratives (All 9 Use Cases)

1. **UC-01: Manage Floor & Table Sessions** — *Actor:* Waitstaff. *Precondition:* Staff logged in; table is `empty` or `reserved`. *Main Flow:* Select table, enter guest name & count, submit `seat_table`. *Postcondition:* `TableSession` created, table status becomes `ordering`. *Alt Flow:* Already active table shows warning.
2. **UC-02: Enter & Modify Orders** — *Actor:* Waitstaff. *Precondition:* Active `TableSession`. *Main Flow:* Select dish, quantity, special note; add draft; click `Send Drafts to Kitchen`. *Postcondition:* `KitchenTicket` created, table status becomes `cooking`. *Alt Flow:* Cannot delete `bumped` items.
3. **UC-03: View KDS & Bump Tickets** — *Actor:* Kitchen Chef. *Precondition:* Queued `KitchenTicket`. *Main Flow:* Chef prepares oldest-first ticket (flagged `LATE` at 12+ min) and clicks `Bump Ticket`. *Postcondition:* Ticket marked `bumped`, table status becomes `eating`.
4. **UC-04: Manage Reservations** — *Actor:* Host. *Main Flow:* Create reservation with time/party size; mark `late` or `seat` on arrival. *Postcondition:* Seated reservation creates `TableSession`.
5. **UC-05: Walk-in Waitlist & Best-Fit Seating** — *Actor:* Host. *Main Flow:* Add walk-in; system runs `find_best_fit_table(party_size)` choosing smallest empty table `>= party_size`. *Alt Flow:* If none fits, party stays `waiting`.
6. **UC-06: Manage Menu Catalog** — *Actor:* Host/Manager. *Main Flow:* Add dish with `prep_cost` & `selling_price` or toggle `is_available`.
7. **UC-07: Generate Bill & Record Payment** — *Actor:* Cashier/Manager. *Main Flow:* Request bill (5% VAT), print receipt, record `Cash`/`Card`/`bKash`. *Alt Flow:* Duplicate payment is idempotently ignored. *Postcondition:* Table resets to `empty`.
8. **UC-08: View Menu Engineering Analytics** — *Actor:* Manager. *Main Flow:* Filter by days/category; view scatter plot classifying dishes into Stars, Plowhorses, Puzzles, Dogs.
9. **UC-09: View Daily Takings Report** — *Actor:* Manager. *Main Flow:* View hourly sales, payment breakdown, guests served, spend/guest, and previous-day comparison.

---

## 2.3 UML State Diagrams (4 Core Objects)

![UML State Diagrams (4 Core Objects)](assets/02_uml_state_diagrams.png)

### Object 1: `TableSession` / `DiningTable`
```mermaid
stateDiagram-v2
  [*] --> empty
  empty --> reserved : Reservation assigned
  empty --> ordering : Seat party
  reserved --> ordering : Seat reservation
  ordering --> cooking : Send to kitchen
  cooking --> eating : Bump kitchen ticket
  eating --> bill_requested : Request bill
  bill_requested --> empty : Payment recorded
```

### Object 2: `KitchenTicket`
```mermaid
stateDiagram-v2
  [*] --> queued : Fire draft items
  queued --> late_flagged : Elapsed >= 12 min
  queued --> bumped : Chef clicks Bump
  late_flagged --> bumped : Chef clicks Bump
  bumped --> [*]
```

### Object 3: `Reservation`
```mermaid
stateDiagram-v2
  [*] --> booked : Create reservation
  booked --> late : Past reservation time
  booked --> seated : Host seats party
  late --> seated : Host seats late party
  booked --> cancelled : Cancel booking
  seated --> done : Session completed
```

### Object 4: `Bill`
```mermaid
stateDiagram-v2
  [*] --> open : Request bill
  open --> open : Recalculate items + 5% VAT
  open --> paid : Record Cash/Card/bKash
  paid --> paid : Duplicate payment ignored (idempotent)
```

---

## 2.4 Data Flow Diagram (DFD Level 0) & Class Diagram

![DFD Level 0](assets/06_dfd_level_0.png)

```mermaid
flowchart LR
  Staff[Restaurant Staff] -->|Seating, Orders, Bookings, Payments| DF((0. DineFlow System))
  DF -->|Live Floor, KDS Queue, Receipts, Analytics| Staff
  DF <-->|Read/Write Service State| DB[(DineFlow SQLite/DB)]
```

### UML Class Diagram (Core Domain Models)
![UML Class Diagram of Core Domain Models](assets/07_uml_class_diagram.png)
