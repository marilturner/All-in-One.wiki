
# Development History

## Retrospective Documentation Statement

During the development of All-in-One, the primary focus was implementing and troubleshooting the application.

Some development activities were not documented when they originally occurred.

This development history was reconstructed using the project proposal, development walkthrough, existing source code, available GitHub history and observed application testing.

Original implementation dates are not claimed where supporting evidence is unavailable.

## Phase A — Development Environment

| Step | Development Activity |
|---|---|
| 1 | Install Node.js, npm, Git and Visual Studio Code |
| 2 | Configure the existing GitHub repository |
| 3 | Establish project tasks and milestones |
| 4 | Organize backend and mobile project files |

### Outcome

Established the development environment, project structure and version-control process.

## Phase B — Backend Development

| Step | Development Activity |
|---|---|
| 5 | Install backend dependencies |
| 6 | Configure environment variables |
| 7 | Create SQLite database and demo accounts |
| 8 | Implement and start the Express backend |
| 9 | Implement employee authentication |
| 10 | Implement products and customer orders |
| 11 | Implement order preparation status updates |
| 12 | Implement simulated checkout and receipts |
| 13 | Implement inventory, reporting and forecasting |
| 14 | Implement inventory receiving, waste and adjustments |

### Outcome

Established centralized backend business logic and persistent database storage.

## Phase C — Mobile Application Development

| Step | Development Activity |
|---|---|
| 15 | Create Expo mobile application |
| 16 | Connect mobile application to backend |
| 17 | Implement employee login |
| 18 | Implement role-based dashboards |
| 19 | Implement menu and shopping cart |
| 20 | Implement customer order submission |
| 21 | Implement kitchen and bartender queues |
| 22 | Implement checkout and customer receipts |
| 23 | Implement manager inventory management |
| 24 | Implement sales reporting and basic forecasting |

### Outcome

Developed the mobile interfaces supporting employee and manager operations.

## Phase D — Testing and Demonstration

| Step | Development Activity |
|---|---|
| 25 | Run automated forecasting tests |
| 26 | Conduct complete system testing |
| 27 | Review application security |
| 28 | Prepare and rehearse the demonstration |

### Outcome

Established testing procedures and automated checks. Final manual verification is documented separately.

## Phase E — GitHub Documentation

| Step | Development Activity |
|---|---|
| 29 | Commit and upload project files |
| 30 | Complete the repository README |
| 31 | Complete project documentation and milestone records |

### Outcome

Uploaded application source code and comprehensive retrospective documentation.

## Phase F — Advanced Features and Compliance

| Step | Development Activity |
|---|---|
| 32 | Implement advanced inventory forecasting |
| 33 | Implement manager compliance monitoring |
| 34 | Test, document and publish advanced features |

### Outcome

Extended the original application with weekday forecasting, historical trends, event adjustments, delivery lead times, waste allowances, outstanding inventory commitments and automated overdue-order monitoring.

## Development Challenges

### Expo Project Directory Error

Problem: Expo could not locate package.json.

Resolution: Run Expo from inside the mobile folder.

### Order Navigation Error

Problem: Mobile navigation and backend API paths were confused.

Resolution: Use /order for the mobile screen and /orders for backend requests.

### Checkout TypeScript Error

Problem: ScrollView references caused TS2339 involving scrollTo.

Resolution: Remove automatic scrolling references while retaining manual scrolling.

### Advanced Forecasting Navigation Error

Problem: Expo Router rejected new route strings.

Resolution: Verify the screen files and apply targeted Href type assertions.

### npm Environment Error

Problem: The automatic publisher could not locate npm.cmd.

Resolution: Run the publisher from a VS Code terminal with Node.js available.

### Compliance Test Failure

Problem: The test assumed a fixed SQLite alert ID and returned HTTP 404 instead of the expected 409.

Resolution: Retrieve the actual database-generated alert ID.

Result: Corrected backend suite passed all seven tests.

### Expo Web Navigation Error

Problem: The Pressable reference type was incompatible with the starter's tab properties.

Resolution: Correct the local component reference type.

Result: Local TypeScript validation passed.

Repository follow-up: Confirm that the corrected component is committed.

### GitHub Synchronization

Problem: The local main branch was one commit behind the remote repository.

Temporary stashing removed uncommitted files from the working tree.

Resolution: Restore the saved changes, verify source files, perform a fast-forward synchronization and rerun tests.

### Phase F Publishing

The Phase F source code and documentation were successfully published on December 3, 2026.

Commit: d2b5a53

Commit message:

    feat: publish Phase F advanced forecasting and compliance documentation

[View Published Commit](https://github.com/marilturner/All-in-One/commit/d2b5a533ed3a8638d3e7f130b88f5cfc5f069181)

## Project Milestones

| Milestone | GitHub Issue |
|---|---|
| M1 — Planning and requirements | [Issue #1](https://github.com/marilturner/All-in-One/issues/1) |
| M2 — Mobile application | [Issue #2](https://github.com/marilturner/All-in-One/issues/2) |
| M3 — Backend and database | [Issue #3](https://github.com/marilturner/All-in-One/issues/3) |
| M4 — POS and orders | [Issue #4](https://github.com/marilturner/All-in-One/issues/4) |
| M5 — Inventory automation | [Issue #5](https://github.com/marilturner/All-in-One/issues/5) |
| M6 — Reports and forecasting | [Issue #6](https://github.com/marilturner/All-in-One/issues/6) |
| M7 — Kitchen and bar communication | [Issue #7](https://github.com/marilturner/All-in-One/issues/7) |
| M8 — Payments and security | [Issue #8](https://github.com/marilturner/All-in-One/issues/8) |
| M9 — Testing and demonstration | [Issue #9](https://github.com/marilturner/All-in-One/issues/9) |
| M10 — Future endeavors | [Issue #10](https://github.com/marilturner/All-in-One/issues/10) |

## Lessons Learned

The project provided practical experience in:

- Mobile application development
- TypeScript and JavaScript
- REST API development
- Relational database design
- Authentication and authorization
- Transactional inventory management
- Statistical forecasting
- Theoretical payment security
- Automated software testing
- Debugging
- Version control
- Technical documentation

## Additional Resources

- [Development Log](https://github.com/marilturner/All-in-One/blob/main/docs/DEVELOPMENT_LOG.md)
- [Complete Development Record](https://github.com/marilturner/All-in-One/blob/main/docs/STEP_BY_STEP_PROJECT_RECORD.md)
- [Phase F Documentation](https://github.com/marilturner/All-in-One/blob/main/docs/PHASE_F_ADVANCED_FEATURES.md)
- [Commit History](https://github.com/marilturner/All-in-One/commits/main/)
- [Final Project Report](https://github.com/marilturner/All-in-One/blob/main/docs/FINAL_REPORT.md)

[[Home]]
