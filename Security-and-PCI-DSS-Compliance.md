
# Security and PCI DSS Compliance

## Introduction

All-in-One demonstrates security principles relevant to restaurant point-of-sale systems.

The project uses simulated payments and does not collect real payment card data.

The compliance functionality is inspired by PCI DSS v4.0.1.

## Security Objectives

- Authenticate employees.
- Restrict unauthorized access.
- Protect sensitive configuration.
- Validate operational data.
- Preserve transaction integrity.
- Prevent duplicate simulated payments.
- Record employee and system activity.
- Monitor outstanding customer orders.

## Employee Authentication

The backend uses bcryptjs to hash employee passwords.

JSON Web Tokens identify authenticated employees.

The current backend uses an eight-hour JWT expiration period.

The mobile application maintains the employee session in memory.

## Role-Based Access Control

Role-based access control restricts employees to appropriate application functionality.

Management endpoints are independently protected by backend authorization checks.

Sensitive management operations include:

- Inventory adjustments
- Sales reporting
- Inventory forecasting
- Compliance monitoring
- Alert acknowledgment

## Payment Security

All transactions are simulated using MOCK_ONLY mode.

The application does not collect actual primary account numbers, card verification codes, PINs or magnetic stripe data.

Real payment processing is outside the current project scope.

## Transaction Integrity

Checkout is implemented using database transactions.

The system verifies order status and inventory availability before completing a simulated payment.

Unique database constraints help prevent duplicate payment records and duplicate inventory deductions.

## Compliance Monitoring

### Purpose

The manager compliance dashboard identifies outstanding orders that remain unpaid for an extended period.

An open tab is represented by an unpaid order, not a card authorization.

### Operational Policy

| Age | Status | Action |
|---|---|---|
| Under 60 minutes | Normal | Continue monitoring |
| 60–119 minutes | Warning | Generate manager review alert |
| 120 minutes or more | Critical | Generate escalation alert |

The thresholds are configurable business policies.

### Monitoring Schedule

The backend scans outstanding orders every 30 seconds while running.

A scan also occurs when the manager retrieves the compliance dashboard.

### Alert Deduplication

The database permits only one warning and one critical alert per order.

Repeated scans therefore do not create duplicate alerts of the same severity.

### Manager Acknowledgment

Acknowledgment records the manager's employee identification and timestamp.

Repeated acknowledgment does not create another acknowledgment audit record.

### Alert Resolution

Payment or authorized cancellation resolves the outstanding order through the existing operational workflow.

Historical alert records remain available.

The compliance system does not automatically process payments, cancel orders or deduct stock.

## PCI DSS v4.0.1 Design Mapping

| Requirement | Relevant Principle | Prototype Demonstration |
|---|---|---|
| 1 | Network security controls | Local network restrictions documented |
| 2 | Secure configurations | Private environment configuration |
| 3 | Protect stored account data | No real card data collected |
| 4 | Protect transmitted account data | Encrypted production transport identified as required |
| 5 | Protection from malicious software | Future production endpoint protection |
| 6 | Secure development | Input validation, testing and debugging |
| 7 | Restrict access | Role-based authorization |
| 8 | Identify and authenticate users | Employee login and password hashing |
| 9 | Restrict physical access | Future operational security policies |
| 10 | Log and monitor activity | Audit records and overdue-order monitoring |
| 11 | Security testing | Educational functional tests; formal security testing deferred |
| 12 | Security policies | Documented monitoring and escalation procedures |

This mapping identifies relevant design principles. It is not a PCI DSS assessment or evidence that every requirement has been satisfied.

## Session Inactivity Versus Customer Tab Duration

PCI DSS Requirement 8.2.8 addresses applicable user-session inactivity and reauthentication following more than 15 minutes of inactivity, subject to applicability notes.

It does not establish a mandatory maximum duration for customer restaurant tabs.

The prototype's 60-minute warning and 120-minute critical alert are internal restaurant policies.

The current application does not implement a verified employee inactivity reauthentication control.

## Theoretical Incident Response

When an overdue-order alert appears, a manager should:

1. Review the associated order.
2. Determine why the order remains unpaid.
3. Verify preparation and customer service status.
4. Acknowledge the alert.
5. Resolve the order through an authorized workflow.
6. Review relevant audit records.
7. Escalate unresolved issues according to business policy.

An overdue customer order is an operational exception, not automatically a payment security incident.

## Audit Logging

Audit records support accountability by recording selected employee and system actions.

Current audit activity includes:

- Order creation
- Relevant status changes
- Completed simulated sales
- Inventory adjustments
- Warning alerts
- Critical alerts
- Manager alert acknowledgments

Production logging would require stronger protection, monitoring, access controls, retention and review procedures.

## Security Testing

The compliance automated test verifies alert deduplication, escalation, acknowledgment and preservation of unpaid order status.

Additional live authorization and security testing must be recorded separately.

## Current Security Limitations

- Local HTTP rather than production HTTPS
- Development-oriented CORS configuration
- No verified multifactor authentication
- No verified employee inactivity locking
- Broad authenticated order visibility
- No real payment-provider integration
- No formal PCI DSS assessment
- No continuous monitoring when the backend stops
- No external notification service

## Production Payment Considerations

Before real payment processing is introduced, the system would require:

- Defined PCI DSS scope
- Appropriate payment-provider architecture
- Secure account data handling
- Encrypted communications
- Applicable authentication controls
- Secure session management
- Vulnerability management
- Protected audit logging
- Formal security and compliance validation

## Official Reference

[PCI Security Standards Council Document Library](https://www.pcisecuritystandards.org/document_library/)

## Project Resources

- [Security Documentation](https://github.com/marilturner/All-in-One/blob/main/docs/SECURITY.md)
- [Compliance Backend](https://github.com/marilturner/All-in-One/blob/main/backend/src/management.js)
- [Compliance Dashboard](https://github.com/marilturner/All-in-One/blob/main/mobile/src/app/compliance.tsx)
- [Security Milestone](https://github.com/marilturner/All-in-One/issues/8)

[[Home]]
