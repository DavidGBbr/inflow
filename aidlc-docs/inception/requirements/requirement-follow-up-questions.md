# Requirement Follow-Up Questions

## Context

All original requirement verification questions were answered. The answers introduced two areas that need clarification before the Requirements Analysis gate can pass:

- Authentication is required before VPS deployment, but the MVP should not model users.
- Category percentage limits were expanded into category percentage targets, including possible minimum allocation targets.

Please answer each question by filling the `[Answer]:` line.

## Follow-Up 1: Authentication Without A User Domain Model

Question 1 selected authentication before VPS deployment. Question 2 selected no user model in the MVP data model. How should these fit together?

A) Use an external access gate for VPS deployment, such as reverse-proxy/basic authentication. The application itself does not model users or own login/session logic in the MVP.

B) Implement app-managed single-owner login credentials, but do not associate financial records/categories with users and do not expose multi-user features.

C) Keep local development unauthenticated and decide the VPS authentication mechanism during Construction planning.

X) Other.

[Answer]: 

## Follow-Up 2: Category Percentage Target Types

Your answer to Question 7 introduced maximum spending targets and minimum allocation targets. Which target model should the MVP support?

A) Support only maximum spending targets in the MVP; defer minimum allocation targets.

B) Support both target types for any expense category: `maximum_spending` and `minimum_allocation`.

C) Support maximum spending targets for expense categories generally, and support minimum allocation only for a special `Investments` category.

X) Other.

[Answer]: 

## Follow-Up 3: Minimum Allocation Calculation

If minimum allocation targets are in MVP scope, how should they be calculated?

A) `minimum target amount = total monthly income x category percentage`; status is met when monthly expenses in that category are greater than or equal to the target amount.

B) `minimum target amount = total monthly income x category percentage`; status is met only when the user manually marks the category target as satisfied.

C) Minimum allocation targets are not in MVP scope.

X) Other.

[Answer]: 
