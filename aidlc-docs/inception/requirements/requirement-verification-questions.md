# Requirement Verification Questions

## Context

These questions are part of the AI-DLC Inception Phase for the household budget management application.

Source documents:

- `aidlc-inputs/vision-document.md`
- `aidlc-inputs/technical-environment.md`
- `aidlc-inputs/domain-notes.md`

Please answer each question by filling the `[Answer]:` line. Use the letter choice when one fits. If none fit, choose `X` and describe the desired rule.

## Product Boundary

### Question 1: First-Version Authentication

Should authentication be required for the first deployed version?

A) Yes, require login before using the application, even though it is single-user.

B) No, the first deployed version may be accessible without login because access will be controlled by private hosting/network controls.

C) Start without authentication for local development, but require authentication before VPS deployment.

X) Other.

[Answer]: C

### Question 2: Single-User Ownership Model

How should the application represent the fact that it is initially single-user?

A) Do not model users at all in the MVP data model.

B) Include a simple owner/user model now, but do not expose multi-user features.

C) Include authentication identity only, but do not associate every record with a user yet.

X) Other.

[Answer]: A

## Category Rules

### Question 3: Category Name Uniqueness

Must category names be unique?

A) Yes, category names must be unique case-insensitively after trimming whitespace.

B) Yes, category names must be unique exactly as typed.

C) No, duplicate category names are allowed.

X) Other.

[Answer]: A

### Question 4: Empty Category Description

Can a category description be empty?

A) Yes, description is optional.

B) No, every category must have a non-empty description.

X) Other.

[Answer]: A

### Question 5: Category Use By Record Type

When is a category required on financial records?

A) Required for expenses, optional for income.

B) Required for both expenses and income.

C) Optional for both expenses and income.

D) Required for expenses, forbidden for income.

X) Other.

[Answer]: D

### Question 6: Deleting Categories Linked To Records

What should happen when deleting a category that is linked to existing financial records?

A) Block deletion and show a validation error until linked records are moved or deleted.

B) Allow deletion and set existing records' `category_id` to empty/null.

C) Soft-delete the category so historical records keep their category reference, but the category no longer appears as active.

D) Allow deletion only if the user confirms that linked records will also be deleted.

X) Other.

[Answer]: A

### Question 7: Category Spending Limit Scope

Can income categories have spending limits?

A) No, spending limits apply only to expense categories.

B) Yes, any category may have a spending limit, but only expenses are compared against it.

C) The system should not distinguish income vs expense categories; limits are simply optional on categories.

X) Other.

[Answer]: X — Income records do not use categories in the MVP. Percentage targets apply only to expense categories and may represent either a maximum spending target or a minimum allocation target. The Investments category may use a minimum allocation target.

### Question 8: Spending Limit Percentage Validation

What values are allowed for a category's maximum monthly spending percentage?

A) Optional value greater than `0` and less than or equal to `100`.

B) Optional value greater than or equal to `0` and less than or equal to `100`.

C) Optional value greater than `0`, with values above `100` allowed.

D) No percentage validation beyond requiring a valid decimal number.

X) Other.

[Answer]: A

### Question 9: Spending Limit Basis

The domain notes propose `category spending limit = total monthly income x category percentage`. Should the monthly income basis include all income records for the selected month?

A) Yes, use total income recorded in the selected month.

B) No, use a manually configured expected monthly income value instead.

C) Support both: default to actual monthly income, optionally allow a configured expected income value later.

X) Other.

[Answer]: A

### Question 10: Spending Limit Status When Monthly Income Is Zero

How should category spending limits behave when selected-month income is zero?

A) Treat the calculated limit as zero, so any expense in a limited category is above the limit.

B) Show the limit status as unavailable because no income exists for the month.

C) Use the previous month with income as the basis.

X) Other.

[Answer]: B

## Financial Record Rules

### Question 11: Amount Sign

How should record amounts be stored and entered?

A) Amounts must always be positive; `type` determines whether the record is income or expense.

B) Income amounts must be positive and expense amounts must be negative.

C) Allow positive or negative values and infer behavior from the amount sign.

X) Other.

[Answer]: A

### Question 12: Zero Amounts

Are zero-value financial records allowed?

A) No, zero-value records must be rejected.

B) Yes, zero-value records are allowed.

C) Allow zero only for income records.

D) Allow zero only for expense records.

X) Other.

[Answer]: A

### Question 13: Decimal Precision For Money

What monetary precision should the MVP support?

A) Two decimal places, suitable for Brazilian Real values like `R$ 123,45`.

B) Up to four decimal places.

C) Store integer cents only and show two decimal places in the UI.

X) Other.

[Answer]: A

### Question 14: Future-Dated Records

Are future-dated financial records allowed?

A) Yes, future-dated records are allowed.

B) No, transaction date cannot be later than today.

C) Allow future-dated income but not future-dated expenses.

D) Allow future-dated expenses but not future-dated income.

X) Other.

[Answer]: B

### Question 15: Editing Previous-Month Records

Can records from previous months be edited freely?

A) Yes, all historical records can be edited or deleted freely.

B) No, previous-month records are locked after the month ends.

C) Allow editing previous-month records but show a warning before saving.

D) Allow only description/category changes for previous-month records; amount/date/type are locked.

X) Other.

[Answer]: A

### Question 16: Required Record Description

Is `description` required for financial records?

A) Yes, every financial record must have a non-empty description.

B) No, description is optional.

C) Required for expenses, optional for income.

X) Other.

[Answer]: A

### Question 17: Record Type Changes

Can an existing financial record's type be changed from income to expense or expense to income?

A) Yes, type can be changed during edit if the edited record remains valid.

B) No, type cannot be changed after creation; create a new record instead.

C) Type can be changed only while the record is in the current month.

X) Other.

[Answer]: A

## Monthly Summary And Filtering

### Question 18: Monthly Accounting Reference Date

Should monthly summaries and filters use `transaction_date` as the accounting reference?

A) Yes, use `transaction_date` for all monthly grouping and summaries.

B) No, use record creation date.

C) Support both transaction month and creation month filters.

X) Other.

[Answer]: A

### Question 19: Month Boundary And Time Zone

Which time zone should define the selected month boundaries?

A) Use the VPS/server configured time zone.

B) Use Brazil/Sao Paulo time.

C) Store dates without time-of-day and avoid time-zone conversion for transaction dates.

D) Use UTC month boundaries.

X) Other.

[Answer]: C

### Question 20: Uncategorized Expenses In Category Spending Summary

If expense categories are optional or a category gets removed, how should uncategorized expenses appear in monthly grouped spending?

A) Show them under an `Uncategorized` group.

B) Exclude them from spending-by-category but include them in total expenses.

C) Do not allow uncategorized expenses.

X) Other.

[Answer]: C

### Question 21: Category Limit Comparison Output

What should the monthly overview show for each expense category with a limit?

A) Current spending, calculated limit amount, remaining/over amount, and status.

B) Only within-limit vs above-limit status.

C) Current spending and percentage of monthly income, without remaining/over amount.

X) Other.

[Answer]: X — For each category with a percentage target, show the current monthly amount, target type, configured percentage, calculated target amount, remaining or missing amount, and current status.

## User Experience Scope

### Question 22: Primary MVP Navigation

What is the preferred first-version UI structure?

A) One main monthly dashboard with inline sections for summary, categories, and records.

B) Separate pages for dashboard, categories, and records.

C) Separate pages for categories and records, with a compact summary shown on the records page.

X) Other.

[Answer]: B

### Question 23: Language And Locale

The technical environment requires Portuguese user-facing text. Should the MVP assume Brazilian Portuguese formatting?

A) Yes, use Brazilian Portuguese text, `R$`, comma decimals, and `DD/MM/YYYY` dates.

B) Use Portuguese text but neutral numeric/date formatting.

C) Make locale configurable in the MVP.

X) Other.

[Answer]: A

### Question 24: Category Limit Warnings

How should the application communicate that a category exceeded its limit?

A) Visual status only in the monthly overview.

B) Visual status in the monthly overview and warning on record creation/edit when it causes an over-limit state.

C) Block expense creation/edit when it would exceed the category limit.

X) Other.

[Answer]: X — Show category target status in the monthly overview. When creating or editing an expense that exceeds a maximum target, show a warning but do not block the operation. Minimum targets should appear as progress information and should not block operations.

## Technical And Delivery Requirements

### Question 25: Database Choice For MVP Planning

The technical environment prefers PostgreSQL. Should Inception treat PostgreSQL as the required MVP database unless Construction finds a blocker?

A) Yes, PostgreSQL is required for MVP planning.

B) PostgreSQL is preferred, but SQLite may be used for local development.

C) Defer final database choice to Construction planning.

X) Other.

[Answer]: A

### Question 26: API And Frontend Deployment Shape

What deployment shape should the plan assume for the MVP?

A) Separate Docker containers for Next.js frontend, FastAPI backend, and PostgreSQL database.

B) Single combined application container plus PostgreSQL.

C) Local-only first; defer Docker/VPS deployment planning.

X) Other.

[Answer]: A

### Question 27: Main Test Focus

Which test scope should be mandatory before considering the MVP complete?

A) Backend unit tests for calculations/validation plus API tests for main use cases.

B) Backend tests plus frontend component/page tests for key workflows.

C) Backend tests, frontend tests, and end-to-end browser tests for category/record/monthly summary flows.

X) Other.

[Answer]: A

### Question 28: Seed Data For Development

Should the MVP include development seed data?

A) Yes, include sample categories and records for local development only.

B) Yes, include sample categories only.

C) No, start with an empty database.

X) Other.

[Answer]: A

## AI-DLC Extension Opt-Ins

### Question 29: Security Extension

Should security extension rules be enforced for this project?

A) Yes, enforce all security rules as blocking constraints.

B) No, skip all security rules.

X) Other.

[Answer]: A

### Question 30: Resiliency Extension

Should the resiliency baseline be applied to this project?

A) Yes, apply the resiliency baseline as directional design-time guidance.

B) No, skip the resiliency baseline.

X) Other.

[Answer]: B

### Question 31: Property-Based Testing Extension

Should property-based testing rules be enforced for this project?

A) Yes, enforce all PBT rules as blocking constraints.

B) Partial, enforce PBT rules only for pure functions and serialization round-trips.

C) No, skip all PBT rules.

X) Other.

[Answer]: B
