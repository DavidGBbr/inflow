# Vision Document

## Product

A personal household budget management web application.

## Purpose

The application should help a single user manually record income and expenses, organize expenses by custom categories, and understand the financial result of each month.

## Target user

The application will initially be used only by its owner.

It is not initially intended to be a multi-user SaaS, accounting platform, or bank-integrated financial system.

## Main goals

The user should be able to:

- Create and manage custom categories.
- Record income entries such as salary, freelance work, and sales.
- Record expense entries.
- Associate financial records with categories when applicable.
- View monthly income, expenses, balance, and spending by category.
- Edit and remove previously created records.

## MVP scope

### Categories

A category contains:

- Name.
- Description.

The user can create, list, update, and delete categories, subject to rules defined during Inception.

### Category spending limits

The user can optionally define a maximum monthly spending percentage for each expense category.

The application should compare the category's monthly expenses against its configured limit and show whether the spending is within or above the limit.

### Financial records

A financial record contains, at minimum:

- Type: `income` or `expense`.
- Amount.
- Transaction date.
- Description.
- Category reference when applicable.

The user can create, list, update, and delete records.

The user should be able to filter records by:

- Month.
- Type.
- Category.

### Monthly summary

For a selected month, the application should display:

- Total income.
- Total expenses.
- Monthly balance.
- Expenses grouped by category.
- Financial records for the month.

Monthly balance:

`total income - total expenses`

## Product principles

- Focus on a usable MVP.
- Prefer manual entry over automation.
- Keep workflows simple.
- Avoid speculative features.
- Prioritize understandable rules and maintainable code.

## Out of scope

The initial MVP does not include:

- Multiple users.
- Shared household accounts.
- Roles and permissions.
- Bank integrations.
- Automatic transaction synchronization.
- Credit card invoice management.
- Installments.
- Recurring transaction automation.
- Financial goals.
- Investment management.
- Receipt scanning.
- Spreadsheet or bank statement import.
- Export features.
- Notifications.
- Artificial intelligence features.
- Native mobile applications.
- Multiple currencies.
- Complex accounting rules.

## Open questions

The Inception Phase must clarify:

- Whether authentication is required for the first deployed version.
- Whether categories are mandatory only for expenses or also for income.
- Whether category names must be unique.
- What should happen when deleting a category linked to records.
- Whether future-dated records are allowed.
- Whether zero or negative amounts are allowed.
- Whether previous-month records can be edited freely.
- Whether transaction date is the accounting reference for monthly summaries.
