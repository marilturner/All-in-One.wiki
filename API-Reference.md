
# API Reference

## Overview

The All-in-One mobile application communicates with the backend using a REST API.

Local backend address:

    http://localhost:4000

Physical mobile devices use the backend computer's local network address.

## Authentication

Protected requests require a valid JSON Web Token.

    Authorization: Bearer <TOKEN>

Authentication tokens must remain private.

## Authentication Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Verify backend connectivity |
| POST | /auth/login | Authenticate employee |

### Login Request Example

    {
      "email": "server@demo.local",
      "password": "<LOCAL_DEMO_PASSWORD>"
    }

A successful login returns an authentication token and employee information.

## Product and Order Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /products | Retrieve available products |
| POST | /orders | Create customer order |
| GET | /orders | Retrieve saved orders |
| GET | /orders/:id | Retrieve order details |
| PATCH | /orders/:id/status | Update order status |

### Create Order Example

    {
      "items": [
        {
          "productId": 1,
          "qty": 2
        }
      ]
    }

The product ID is illustrative. Actual product identifiers should be retrieved from the database.

The backend determines the authoritative product price.

### Order Status Example

    {
      "status": "preparing"
    }

Valid preparation transitions include submitted to preparing and preparing to ready.

## Checkout Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /orders/:id/complete | Complete simulated checkout |
| GET | /orders/:id/receipt | Retrieve simulated receipt |

Checkout requires a ready order and sufficient inventory.

Repeated completion of an already-paid order is rejected.

## Inventory Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /inventory | Retrieve inventory |
| POST | /inventory/adjustments | Change inventory |

### Receive Stock Example

    {
      "stockItemId": 3,
      "delta": 5,
      "reason": "received"
    }

### Record Waste Example

    {
      "stockItemId": 3,
      "delta": -2,
      "reason": "waste"
    }

Adjustment values must be nonzero integers.

The backend prevents negative stock.

## Reporting and Forecasting Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /reports/sales | Retrieve completed sales |
| GET | /forecasts/inventory?coverDays=3 | Basic forecasting |
| GET | /forecasts/advanced | Advanced forecasting |

### Advanced Forecast Example

    /forecasts/advanced?coverDays=7&leadDays=2&eventPercent=20

| Parameter | Range | Description |
|---|---|---|
| coverDays | 1–30 | Desired inventory coverage |
| leadDays | 0–7 | Supplier delivery time |
| eventPercent | -50 to 100 | Expected demand adjustment |

All three parameters must be integers.

## Compliance Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /compliance/tabs | Retrieve open orders and alerts |
| POST | /compliance/alerts/:id/acknowledge | Acknowledge alert |

Compliance responses include open orders, active alerts, historical alerts and configured thresholds.

## Authorization

| Operation | Authorized Roles |
|---|---|
| View menu and retrieve orders | Authenticated employees |
| Create order | Server, bartender, manager, admin |
| Preparation status changes | Kitchen, bartender, manager, admin |
| Order cancellation where permitted | Manager, admin |
| Complete checkout | Server, manager, admin |
| Inventory management | Manager, admin |
| Sales reporting | Manager, admin |
| Forecasting | Manager, admin |
| Compliance monitoring | Manager, admin |

Mobile interfaces may expose fewer actions than the backend permits.

## HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Record created |
| 400 | Invalid request or input |
| 401 | Authentication required or invalid |
| 403 | Insufficient permissions |
| 404 | Record not found |
| 409 | Invalid state or conflicting operation |
| 500 | Unexpected server error |

## API Design Considerations

- Authentication and authorization
- Input validation
- Parameterized database queries
- Transactional checkout
- Consistent error handling
- Manager-only sensitive operations

Production API development should strengthen order ownership, station authorization, pagination, rate limiting and idempotency.

## Additional Resources

- [Complete API Reference](https://github.com/marilturner/All-in-One/blob/main/docs/API_REFERENCE.md)
- [Express Server](https://github.com/marilturner/All-in-One/blob/main/backend/src/server.js)
- [Management Backend](https://github.com/marilturner/All-in-One/blob/main/backend/src/management.js)

[[Home]]
