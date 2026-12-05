
# System Architecture

## Architecture Overview

All-in-One uses a three-tier client-server architecture.

The application separates employee interaction, backend business logic and persistent database storage.

## Architectural Layers

### Presentation Layer

The presentation layer is developed using React Native, Expo and TypeScript.

Responsibilities include:

- Employee interfaces
- Navigation
- Order entry
- Shopping cart
- Preparation queues
- Checkout
- Management dashboards
- Reporting and forecasting
- Compliance alert review

### Application Layer

The application layer uses Node.js and Express.js.

Responsibilities include:

- Authentication
- Authorization
- API routing
- Input validation
- Order management
- Payment simulation
- Inventory transactions
- Forecast calculations
- Compliance monitoring
- Audit logging

### Data Layer

SQLite provides persistent relational database storage.

Responsibilities include:

- Employee records
- Product information
- Customer orders
- Simulated payments
- Inventory quantities
- Inventory movement history
- Compliance alert records

## System Architecture Diagram

```mermaid
flowchart TD
    S[Server]
    K[Kitchen Employee]
    B[Bartender]
    M[Manager]

    S --> APP[React Native and Expo]
    K --> APP
    B --> APP
    M --> APP

    APP -->|HTTP and JWT| API[Express REST API]

    API --> AUTH[Authentication and Authorization]
    API --> POS[Order and Checkout Services]
    API --> INV[Inventory Management]
    API --> FORECAST[Forecasting Engine]
    API --> MONITOR[Compliance Monitor]

    AUTH --> DB[(SQLite Database)]
    POS --> DB
    INV --> DB
    FORECAST --> DB
    MONITOR --> DB
```

## Order Processing Workflow

```mermaid
flowchart TD
    A[Employee Login] --> B[Select Products]
    B --> C[Shopping Cart]
    C --> D[Submit Order]
    D --> E[Save Order in SQLite]
    E --> F[Kitchen or Bar Preparation]
    F --> G[Ready Order]
    G --> H[Simulated Checkout]
    H --> I[Payment Record]
    H --> J[Inventory Deduction]
    H --> K[Customer Receipt]
    I --> L[Sales Reports]
    J --> M[Inventory Forecasting]
```

## Compliance Monitoring Workflow

```mermaid
flowchart TD
    A[Backend Monitoring Timer] --> B[Retrieve Unpaid Orders]
    B --> C{Order Age}
    C -->|Below warning threshold| D[Normal]
    C -->|Warning threshold reached| E[Warning Alert]
    C -->|Critical threshold reached| F[Critical Alert]
    E --> G[Persist Alert and Audit Record]
    F --> G
    G --> H[Manager Compliance Dashboard]
    H --> I[Manager Acknowledgment]
    I --> J[Preserve Acknowledgment Record]
    H --> K[Existing Checkout or Cancellation Workflow]
    K --> L[Remove Resolved Order from Active Monitoring]
```

The monitoring service never automatically charges or cancels an order.

## Project Structure

    All-in-One/
    ├── backend/
    │   ├── src/
    │   │   ├── server.js
    │   │   ├── db.js
    │   │   ├── schema.sql
    │   │   ├── seed.js
    │   │   ├── forecast.js
    │   │   ├── forecast.test.js
    │   │   ├── advanced-forecast.js
    │   │   ├── advanced-forecast.test.js
    │   │   ├── management.js
    │   │   └── management.test.js
    │   └── package.json
    ├── mobile/
    │   ├── src/
    │   │   ├── app/
    │   │   ├── components/
    │   │   ├── context/
    │   │   └── lib/
    │   └── package.json
    ├── docs/
    ├── .gitignore
    ├── LICENSE
    └── README.md

## Architectural Benefits

- Separation of responsibilities
- Centralized business logic
- Shared operational data
- Improved maintainability
- Reusable API endpoints
- Consistent database validation
- Extensible management functionality

## Architectural Limitations

The current architecture is intended for local educational development.

Production deployment would require secure hosting, encrypted communications, scalable database infrastructure, monitoring and backup systems.

## Additional Resources

- [Architecture Document](https://github.com/marilturner/All-in-One/blob/main/docs/ARCHITECTURE.md)
- [Backend Source](https://github.com/marilturner/All-in-One/tree/main/backend/src)
- [Mobile Source](https://github.com/marilturner/All-in-One/tree/main/mobile/src)

[[Home]]
