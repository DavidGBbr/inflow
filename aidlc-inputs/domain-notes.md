# Domain Notes

## Category

Represents a user-defined classification used by financial records.

Initial attributes:

- `id`
- `name`
- `description`
- `created_at`
- `updated_at`

Deletion behavior must be decided during Inception.

## Financial Record

Represents a manual financial entry.

Initial attributes:

- `id`
- `type`
- `amount`
- `transaction_date`
- `description`
- `category_id`
- `created_at`
- `updated_at`

Supported initial types:

- `income`
- `expense`

Examples of income records:

- Salary.
- Freelance work.
- Sales.
- Other income sources.

Examples of expense records:

- Rent.
- Groceries.
- Transportation.
- Utilities.
- Leisure.

## Initial calculation rules

For a selected month:

- Total income is the sum of income records.
- Total expenses is the sum of expense records.
- Monthly balance is total income minus total expenses.
- Spending by category uses expense records grouped by category.

## Initial validation direction

These are proposals, not final decisions:

- Monetary values should use decimal-safe types.
- The record type determines whether the amount is income or expense.
- Amounts should probably be stored as positive values.
- Zero-value records should probably be rejected.
- Monthly grouping should probably use `transaction_date`.

The AI-DLC Inception Phase must convert unresolved proposals into requirement verification questions instead of silently deciding them.

## Category Spending Limit

An expense category may have an optional maximum spending percentage.

Initial example:

- Housing: maximum 30%.
- Groceries: maximum 15%.
- Transportation: maximum 10%.

The percentage is intended to represent the maximum portion of the user's monthly income that should be spent in that category.

Example:

- Monthly income: R$ 5,000.
- Groceries limit: 15%.
- Maximum recommended spending: R$ 750.

The system should calculate:

`category spending limit = total monthly income × category percentage`

The system should compare the calculated limit with the total expenses registered for that category in the selected month.

## Suggested initial Units

The AI may refine these during Inception:

1. Category Management.
2. Financial Record Management.
3. Monthly Financial Overview.
4. Application Delivery and Basic Access.

Keep the final number of Units small and based on cohesive business capabilities.
