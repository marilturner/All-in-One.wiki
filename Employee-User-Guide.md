
# Employee User Guide

## Introduction

All-in-One provides different application features depending on the employee's assigned role.

## Employee Login

1. Open the application through Expo Go.
2. Enter the employee email address.
3. Enter the locally configured demo password.
4. Press Sign In.
5. The application opens the appropriate employee dashboard.

## Server Instructions

### Create Customer Order

1. Open Create Order.
2. Select products from the menu.
3. Increase or decrease quantities.
4. Review the shopping cart.
5. Confirm the order.
6. Submit the order.
7. Record the saved order identification number.

### View Saved Orders

1. Return to the Server Dashboard.
2. Open Current Orders.
3. Select the customer order.
4. Review its products, total and status.

### Complete Checkout

1. Open Checkout.
2. Select a ready order.
3. Review the order total.
4. Confirm Complete Demo Sale.
5. View the simulated customer receipt.

Checkout does not process real payments.

## Kitchen Instructions

1. Sign in using the kitchen account.
2. Open Incoming Food Orders.
3. Select a submitted food order.
4. Press Start Preparing.
5. Prepare the order.
6. Press Mark Ready.

## Bartender Instructions

1. Sign in using the bartender account.
2. Open Incoming Drink Orders.
3. Select a submitted beverage order.
4. Press Start Preparing.
5. Prepare the beverages.
6. Press Mark Ready.

Food and beverage preparation should be demonstrated using separate orders because the prototype does not support independent mixed-station completion.

## Manager Instructions

### Manage Inventory

1. Open Manage Inventory.
2. Review inventory quantities.
3. Select an inventory item.
4. Choose the appropriate adjustment operation.
5. Enter the amount.
6. Review and confirm the change.

### Receive Stock

Enter a positive whole number representing newly received inventory.

### Record Waste

Enter a positive whole number representing wasted inventory. The mobile application converts the amount into a negative adjustment.

### Manual Adjustment

Enter a positive or negative whole number to correct inventory.

### Sales Reports

1. Open Sales Reports.
2. Review total simulated revenue.
3. Review completed orders.
4. Review products sold.
5. Review average order value.
6. Review daily and product-level summaries.

### Basic Inventory Forecast

1. Open Inventory Forecast.
2. Select the desired forecast period.
3. Review current stock.
4. Review historical usage.
5. Review target inventory and purchase recommendations.

### Advanced Inventory Forecast

1. Open Advanced Inventory Forecast.
2. Select inventory coverage.
3. Set the supplier delivery lead time.
4. Set any expected event demand adjustment.
5. Review weekday demand.
6. Review historical trends.
7. Review waste and open-order reserves.
8. Review recommended purchases.

### Compliance and Open Tabs

1. Open Compliance & Open Tabs.
2. Review outstanding orders.
3. Identify warning or critical alerts.
4. Review the order age and status.
5. Acknowledge the relevant alert.
6. Investigate the outstanding order.
7. Use the existing order or checkout workflow to resolve it.
8. Review historical alert records.

Acknowledgment records that the manager reviewed an alert. It does not complete payment or resolve the customer order.

## Employee Sign-Out

Return to the employee dashboard and press Sign Out.

## Error Handling

If an order or inventory request is interrupted, verify the saved records before repeating the operation.

Do not assume that a network error means the backend did not receive the request.

## Additional Resources

- [Employee User Guide](https://github.com/marilturner/All-in-One/blob/main/docs/USER_GUIDE.md)
- [Mobile Application Source](https://github.com/marilturner/All-in-One/tree/main/mobile/src/app)

[[Home]]
