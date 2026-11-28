# 10. Evidence of Usage of Git

**Repository:** https://github.com/SalmanBhuiyan65/DineFlow-Restaurant-Management-System

## Branching Strategy (Modeled on `academia-task-management` & `Dhar-Hobe`)
- **`main`:** Stable release branch.
- **`development`:** Active integration branch.
- **Feature Branches:**
  - Salman: `salman-floor-table-sessions`, `salman-order-entry`, `salman-kitchen-display`
  - Orin: `orin-reservations-timeline`, `orin-waitlist-best-fit`, `orin-menu-catalog`
  - Hasibul: `hasibul-billing-idempotent`, `hasibul-menu-analytics`, `hasibul-takings-report`

## Merged Pull Requests (`development`)
- **PR #1:** `feat(bookings_menu): DF-04 reservations timeline and customer history` (`orin-reservations-timeline` by `NatashaMN26`)
- **PR #2:** `feat(bookings_menu): DF-05 walk-in waitlist and best-fit seating` (`orin-waitlist-best-fit` by `NatashaMN26`)
- **PR #3:** `feat(bookings_menu): DF-06 menu catalog and unit tests` (`orin-menu-catalog` by `NatashaMN26`)
- **PR #4:** `feat(billing_analytics): DF-07 itemized billing, partial/due payments` (`hasibul-billing-idempotent` by `HasibulHasan-CyberDev`)
- **PR #5:** `feat(billing_analytics): DF-08 menu engineering matrix and yearly P&L` (`hasibul-menu-analytics` by `HasibulHasan-CyberDev`)
- **PR #6:** `feat(billing_analytics): DF-09 daily takings report and unit tests` (`hasibul-takings-report` by `HasibulHasan-CyberDev`)

## Standard Workflow
```bash
git checkout -b salman-floor-table-sessions
git add floor_kitchen/
git commit -m "feat(floor_kitchen): add floor map and table session lifecycle"
git push origin salman-floor-table-sessions
# Open Pull Request -> Code Review -> CI Green -> Merge
```

## GitHub Evidence Screenshots
![GitHub Branches](assets/git/git_branches.png)
![Merged Pull Requests](assets/git/git_prs.png)
![Commit History](assets/git/git_commits.png)
