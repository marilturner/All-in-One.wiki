
# Inventory Management

## Overview

Inventory management is integrated directly with customer ordering and simulated checkout.

The system tracks individual inventory items rather than simply counting completed menu products.

## Inventory Management Objectives

- Improve inventory visibility.
- Reduce manual stock tracking.
- Maintain accurate ingredient quantities.
- Identify low-stock conditions.
- Record receiving and waste.
- Support purchasing decisions.
- Preserve accountability through inventory movement records.

## Automatic Inventory Deduction

When checkout completes successfully, the backend calculates required ingredients using the recipes table.

Required Ingredient Quantity =
Product Quantity × Recipe Ingredient Quantity

### Example

A customer orders three burgers.

Each burger requires one bun and one patty.

| Inventory Item | Quantity Deducted |
|---|---:|
| Buns | 3 |
| Patties | 3 |

Inventory is deducted only when the simulated checkout transaction succeeds.

## Inventory Transaction Protection

Before checkout, the backend verifies sufficient ingredient availability.

Payment recording, stock deduction, inventory movements and order completion are handled within a database transaction.

The transaction prevents partial updates from being committed if an operation fails.

## Stock Receiving

Receiving stock increases inventory quantities.

Example:

Current Inventory = 20

Received Quantity = 10

New Inventory = 30

## Waste Recording

Waste decreases inventory quantities.

Example:

Current Inventory = 30

Wasted Quantity = 3

New Inventory = 27

Waste movements can contribute to advanced forecasting.

## Manual Adjustment

Managers may correct quantities following physical inventory counts.

Positive adjustments increase inventory.

Negative adjustments decrease inventory.

The backend rejects adjustments resulting in negative stock.

## Low-Stock Monitoring

An inventory item is classified as low stock when its current quantity is less than or equal to its reorder level.

Example:

Current Inventory = 5

Reorder Level = 6

Result: Low Stock

## Inventory Movement History

Each recorded inventory movement explains why stock changed.

Movement reasons:

- Sale
- Received
- Waste
- Adjustment

Employee identity and timestamps support operational accountability.

## Forecasting Integration

Inventory management provides the following inputs to advanced forecasting:

- Current inventory
- Historical sales consumption
- Historical waste
- Reorder levels
- Outstanding ingredient commitments

Receiving stock reduces the recommended purchase quantity when other forecast inputs remain unchanged.

## Current Limitations

- No barcode scanning
- No automatic supplier purchases
- No expiration-date tracking
- No dedicated mobile stock-movement history screen
- No server-side adjustment idempotency keys

## Additional Resources

- [Inventory Screen](https://github.com/marilturner/All-in-One/blob/main/mobile/src/app/inventory.tsx)
- [Inventory Milestone](https://github.com/marilturner/All-in-One/issues/5)
- [Database Documentation](https://github.com/marilturner/All-in-One/blob/main/docs/DATABASE.md)

[[Home]]
