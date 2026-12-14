# Cairo Bistro - Restaurant ERP, POS & AI Inventory

[![Live Demo](https://img.shields.io/badge/Live_Demo-Coming_Soon-B4532A?style=for-the-badge)](https://example.com/live-demo)

A single operations system for cafés and restaurants: touch POS, kitchen display, FEFO inventory, double-entry accounting, and four guided AI workflows. It closes the gaps where stock quietly disappears, costs drift away from recipes, and staff re-key the same order twice.

- **Eliminate inventory leakage.** Every gram that leaves stock is tied to a confirmed order and written to an immutable ledger.
- **Deterministic BOM/COGS tracking.** Recipes price each plate from the same batch data the kitchen actually consumes, so food cost is traceable to a batch and a shift.
- **Commission-free QR ordering.** Guests order and pay from their own phone. No marketplace fee, no shared counter tablet.
- **Offline-first resilience.** The whole stack runs in Docker Compose on your own hardware, so service continues when the public internet does not.

## Interactive demo walkthrough

Use the **Role Switcher** in the top bar to move through the same order as four different people. Each role sees only its own workspace.

| Role | What you can do | Where to start |
| --- | --- | --- |
| **Guest** | Scan the table QR, build a cart, place the order, then settle it with the demo payment button | Role Switcher -> QR Guest |
| **Kitchen** | Work the station queue, move a ticket from Preparing to Ready, watch elapsed timers | Role Switcher -> Kitchen |
| **Cashier** | See open QR orders, collect Cash or Card, and close the bill | Role Switcher -> Cashier |
| **Admin** | Inventory and BOM, COGS and analytics, invoice OCR and demo actions | Role Switcher -> Manager |

The Guest order is confirmed once. BOM deduction, kitchen tickets and the COGS posting happen at that boundary; the payment only posts Cash/Card against Revenue. Split bills never touch stock.

## Visual showcase

![Four-role demo flow through the role switcher](./assets/demo-flow.gif)

![Guest QR menu on a phone](./assets/guest-qr-menu.png)

![Admin analytics and AI center](./assets/admin-dashboard.png)

## Key features and system architecture

- **Deterministic BOM/COGS.** FEFO deduction takes row-level locks on inventory batches in a fixed order, so concurrent orders cannot oversell. One COGS posting per confirmed item; an immutable stock ledger explains every balance.
- **Role-Based Access Control (RBAC).** Four scoped workspaces (Guest, Kitchen, Cashier, Admin) plus a live split view for demos. Demo actions such as rush simulation and reset stay with Admin.
- **Bilingual EN/AR.** English is the default; Arabic runs full RTL through Mantine's DirectionProvider and next-intl. Prices and ledger figures use tabular numerals in both.
- **Inventory and purchasing.** Batch expiry, waste, physical counts, auto-86 and idempotent auto-PO with a Redis lock.
- **AI workflows, within guardrails.** Invoice OCR with price-creep checks, variance root-cause cards, expiry-rescue promotions and a read-only operations copilot that calls whitelisted analytics functions only.
- **Tech stack.** Next.js 15 (React 19, Mantine 7, TanStack Query), FastAPI (Python 3.12, SQLAlchemy 2.0), PostgreSQL 16 and Redis 7, delivered with Docker Compose. The SQLAlchemy ORM layer is SQLite-compatible for lightweight local experiments.

## Book a walkthrough

Bring your own menu and table layout. In 20 minutes we will run one order from QR scan to payment, open the stock ledger behind it, and show the admin reports. No slides.

- [Message on WhatsApp](https://wa.me/000000000000)
- [Connect on LinkedIn](https://www.linkedin.com/in/example)
- [Pick a time on Cal.com](https://cal.com/example)
