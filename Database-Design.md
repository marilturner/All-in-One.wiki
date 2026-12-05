
# Database Design

## Database Overview

All-in-One uses SQLite as its relational database management system.

SQLite provides persistent local storage without requiring a separate database server.

The database is accessed using better-sqlite3.

## Database Tables

| Table | Description |
|---|---|
| users | Employee identities, roles and password hashes |
| products | Menu products, prices and stations |
| stock_items | Inventory items, quantities and reorder levels |
| recipes | Product-to-ingredient relationships |
| orders | Customer order records |
| order_items | Products associated with orders |
| payments | Simulated payment transactions |
| stock_movements | Inventory movement history |
| audit_logs | Employee and system actions |
| tab_alerts | Overdue-order warnings and acknowledgments |

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ORDERS : creates
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : ordered
    PRODUCTS ||--o{ RECIPES : requires
    STOCK_ITEMS ||--o{ RECIPES : ingredient
    ORDERS ||--o| PAYMENTS : receives
    STOCK_ITEMS ||--o{ STOCK_MOVEMENTS : records
    ORDERS o|--o{ STOCK_MOVEMENTS : generates
    USERS o|--o{ STOCK_MOVEMENTS : performs
    USERS o|--o{ AUDIT_LOGS : associated_with
    ORDERS ||--o{ TAB_ALERTS : triggers
    USERS o|--o{ TAB_ALERTS : acknowledges
```

## Employee Records

The users table stores employee email addresses, hashed passwords, roles and account creation timestamps.

Demo roles include server, kitchen, bartender and manager.

The backend also recognizes an administrative role.

## Product and Recipe Relationships

Each product has a price and preparation station.

The recipes table identifies the quantity of each inventory item required to fulfill a product.

Example:

- Burger requires one bun and one patty.
- Beer requires one beer bottle.
- Soda requires one soda can.

## Customer Order Records

Orders store:

- Order identification number
- Employee identification
- Order status
- Subtotal
- Total
- Creation timestamp
- Payment timestamp

Order items preserve the product, quantity and unit price used during the transaction.

Historical sales therefore retain the recorded transaction prices.

## Payment Records

The payments table stores simulated payment records.

A unique order constraint prevents multiple payment records for the same order.

Money is represented in integer cents to reduce floating-point currency calculation errors.

No real payment card information is stored.

## Inventory Movement Records

Inventory movements store:

- Inventory item identifier
- Associated order identifier when applicable
- Employee identifier
- Signed quantity change
- Movement reason
- Timestamp

Supported reasons include sale, received, waste and adjustment.

## Compliance Alert Records

The tab_alerts table was introduced during Phase F.

| Field | Description |
|---|---|
| id | Alert identifier |
| order_id | Associated customer order |
| severity | Warning or critical |
| threshold_minutes | Threshold that triggered the alert |
| created_at | Alert creation timestamp |
| acknowledged_by | Employee who acknowledged the alert |
| acknowledged_at | Acknowledgment timestamp |

The unique combination of order_id and severity prevents duplicate alerts of the same severity.

## Database Integrity

Integrity controls include:

- Primary keys
- Foreign keys
- Unique constraints
- Nonnegative stock constraints
- Parameterized queries
- Transactional checkout
- Unique payment records
- Unique sale inventory movements
- Unique overdue-order alerts

## Database Verification

Read current inventory using a PowerShell terminal inside backend:

    node -e "const db = require('./src/db'); console.table(db.prepare('SELECT name, qty, unit FROM stock_items ORDER BY name').all());"

Read completed sales totals:

    node -e "const db = require('./src/db'); console.table(db.prepare('SELECT COUNT(*) AS orders, COALESCE(SUM(total_cents),0) AS sales_cents FROM orders WHERE status = ?').all('paid'));"

These queries do not modify the database.

## Data Protection

The local database must not be uploaded to GitHub.

The database schema and demonstration seed script provide the information necessary to recreate a fresh educational database.

## Additional Resources

- [Database Schema](https://github.com/marilturner/All-in-One/blob/main/backend/src/schema.sql)
- [Database Initialization](https://github.com/marilturner/All-in-One/blob/main/backend/src/db.js)
- [Seed Script](https://github.com/marilturner/All-in-One/blob/main/backend/src/seed.js)
- [Management Schema Extension](https://github.com/marilturner/All-in-One/blob/main/backend/src/management.js)
- [Database Documentation](https://github.com/marilturner/All-in-One/blob/main/docs/DATABASE.md)

[[Home]]
