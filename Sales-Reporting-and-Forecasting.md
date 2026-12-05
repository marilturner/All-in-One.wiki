
# Sales Reporting and Forecasting

## Introduction

The management reporting and forecasting components help restaurant managers evaluate completed sales and estimate future inventory requirements.

The forecasting system combines historical demand with operational planning factors.

## Sales Reporting

Sales reports retrieve completed orders from SQLite.

Unpaid and cancelled orders are excluded.

### Reporting Metrics

| Metric | Calculation |
|---|---|
| Total Revenue | Sum of completed order totals |
| Completed Orders | Count of paid orders |
| Products Sold | Sum of completed order item quantities |
| Average Order Value | Total revenue divided by completed orders |
| Product Revenue | Quantity sold multiplied by recorded unit price |
| Daily Sales | Completed sales grouped by recorded UTC dates |

### Illustrative Sales Example

| Product | Quantity Sold | Unit Price | Revenue |
|---|---:|---:|---:|
| Burger | 5 | $12.99 | $64.95 |
| Beer | 3 | $6.00 | $18.00 |
| Soda | 4 | $3.00 | $12.00 |
| Total | 12 | | $94.95 |

These values are illustrative, not actual recorded project sales.

## Original Forecasting Model

The original model uses a seven-day historical average.

### Average Daily Usage

$$
A=\frac{U}{7}
$$

Where:

- A = Average daily usage
- U = Inventory units consumed during the observation period

### Target Inventory

$$
T=\lceil A \times C+S\rceil
$$

Where:

- T = Target inventory
- C = Desired coverage days
- S = Safety stock or reorder level

### Recommended Purchase

$$
P=\max(0,T-Q)
$$

Where:

- P = Recommended purchase
- Q = Current inventory quantity

## Advanced Forecasting Model

Phase F extends the original model with multiple demand and inventory factors.

### 1. Historical Observation Window

The advanced model uses up to 56 completed UTC calendar days.

The observation period does not begin before the first recorded order.

The current incomplete day is excluded from the historical average.

### 2. Weekday Demand Patterns

Restaurant demand may differ depending on the day of the week.

The model calculates average historical demand for each weekday.

Illustrative data:

| Day | Average Beer Demand |
|---|---:|
| Monday | 8 |
| Tuesday | 10 |
| Wednesday | 12 |
| Thursday | 18 |
| Friday | 35 |
| Saturday | 42 |
| Sunday | 15 |

These values demonstrate possible restaurant demand patterns and are not fabricated database records.

### 3. Weekday Smoothing

The weekday demand estimate is smoothed toward the overall historical average.

$$
W_d=\frac{S_d+3A}{N_d+3}
$$

Where:

- W_d = Smoothed demand for weekday d
- S_d = Historical sales usage for that weekday
- N_d = Number of observations for that weekday
- A = Overall average daily sales usage

The three overall-average observations reduce sensitivity to sparse weekday data.

### 4. Recent Demand Trends

The model compares the recent seven-day average with the earlier historical average when sufficient data exists.

$$
R=\min(1.25,\max(0.75,A_r/A_p))
$$

Where:

- R = Recent trend multiplier
- A_r = Recent seven-day average
- A_p = Earlier average

The calculation is used when at least 14 historical days exist and the earlier average is positive.

Otherwise, the multiplier is 1.

### 5. Special Event Adjustment

Managers can manually adjust expected demand for known upcoming events.

$$
E=1+\frac{e}{100}
$$

Where e is the manager-entered adjustment percentage.

Examples:

| Event Adjustment | Demand Multiplier |
|---|---:|
| -20% | 0.80 |
| 0% | 1.00 |
| +20% | 1.20 |
| +50% | 1.50 |
| +100% | 2.00 |

The supported adjustment range is -50% to +100%.

### 6. Supplier Lead Time

Supplier lead time represents the number of days required for inventory delivery.

$$
H=C+L
$$

Where:

- H = Planning horizon
- C = Desired inventory coverage
- L = Supplier delivery lead time

### 7. Expected Demand

Expected demand is calculated individually for each calendar day in the planning horizon.

$$
D=\sum_{i=1}^{H}W_i \times R \times E
$$

This allows the model to account for differences between weekdays and weekends.

### 8. Historical Waste

Historical average daily waste is included as an inventory reserve.

$$
V=A_w \times H
$$

Where A_w is average daily waste.

### 9. Open-Order Reserve

The system calculates ingredients required by outstanding submitted, preparing and ready orders.

This reserve represents known commitments that have not yet been deducted through checkout.

### 10. Safety Stock

The inventory item's reorder level is included as a safety-stock reserve.

### Final Advanced Forecast Formula

$$
T=\lceil D+V+O+S\rceil
$$

$$
P=\max(0,T-Q)
$$

Where:

| Variable | Meaning |
|---|---|
| D | Expected future demand |
| V | Waste allowance |
| O | Open-order ingredient reserve |
| S | Safety stock |
| T | Target inventory |
| Q | Current stock |
| P | Recommended purchase quantity |

## Advanced Forecast Example

Assume a fictional restaurant forecast produces:

| Factor | Quantity |
|---|---:|
| Expected demand | 80 |
| Waste allowance | 8 |
| Open-order reserve | 4 |
| Safety stock | 6 |
| Target inventory | 98 |
| Current inventory | 35 |
| Recommended purchase | 63 |

Calculation:

    Target = 80 + 8 + 4 + 6
    Target = 98

    Recommended Purchase = max(0, 98 - 35)
    Recommended Purchase = 63

## Forecasting Advantages

- Considers weekday demand differences.
- Incorporates recent demand changes.
- Allows event planning.
- Accounts for supplier delivery delays.
- Includes inventory waste.
- Includes known outstanding orders.
- Preserves safety stock.
- Provides understandable purchasing recommendations.

## Forecast Reliability

The model reports historical data availability.

Limited historical observations reduce the reliability of demand estimates.

Days without recorded sales are treated as zero within the observation window. The current system cannot distinguish missing records from restaurant closures.

The model may overestimate demand when open-order commitments overlap with estimated future demand.

## Forecast Validation

The six forecasting unit tests passed locally on December 3, 2026.

These tests verify mathematical behavior, not real-world forecast accuracy.

Future validation should compare predictions with actual subsequent inventory consumption using metrics such as:

- Mean Absolute Error
- Root Mean Squared Error
- Weighted Absolute Percentage Error

The current application does not yet calculate these forecast accuracy metrics.

## Conclusion

The advanced model is an interpretable statistical demand-planning heuristic.

It is not a trained artificial intelligence model or a validated machine learning forecasting system.

Purchase recommendations do not automatically create supplier purchase orders.

## Additional Resources

- [Basic Forecast Algorithm](https://github.com/marilturner/All-in-One/blob/main/backend/src/forecast.js)
- [Advanced Forecast Algorithm](https://github.com/marilturner/All-in-One/blob/main/backend/src/advanced-forecast.js)
- [Advanced Feature Documentation](https://github.com/marilturner/All-in-One/blob/main/docs/PHASE_F_ADVANCED_FEATURES.md)
- [Forecasting Milestone](https://github.com/marilturner/All-in-One/issues/6)

[[Home]]
