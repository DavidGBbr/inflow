# Technical Environment Document

## Repository

Use a single repository containing:

- Frontend.
- Backend.
- Infrastructure files.
- AI-DLC documentation.

## Frontend

- Next.js.
- TypeScript.
- App Router.
- Portuguese user-facing text.
- English code identifiers.
- Simple feature-oriented organization.
- Reusable components only when duplication justifies them.

Avoid unnecessary state management, generic component systems, or premature abstractions.

## Backend

- Python.
- FastAPI.
- REST API.
- Simple layered structure:
  - Routes or controllers.
  - Services.
  - Repositories.
  - Schemas.
  - Database models.

Business logic should not live in route handlers.

Avoid:

- Clean Architecture for the MVP.
- Hexagonal Architecture.
- CQRS.
- Event sourcing.
- Message brokers.
- Microservices.
- Generic repositories.
- Base services with only one implementation.
- Factories or interfaces without a concrete need.

## Database

Use a relational database.

PostgreSQL is the preferred default because the application will be deployed to a VPS, but the final choice must be justified during Construction planning.

Requirements:

- Database migrations.
- Decimal-safe monetary storage.
- No floating-point values for money.
- Referential integrity.
- Straightforward local and production setup.

## Deployment

- Docker for frontend and backend.
- Docker Compose for local development and VPS deployment.
- GitHub Actions for future CI/CD.
- VPS as the initial hosting environment.

Do not introduce:

- Kubernetes.
- Terraform.
- Serverless architecture.
- Cloud-managed distributed infrastructure.

## Testing

Prioritize automated tests for:

- Monthly balance calculation.
- Income and expense validation.
- Category relationship rules.
- Financial record creation and editing.
- Main API use cases.

Do not optimize for an arbitrary coverage percentage.

## Non-functional priorities

- Simplicity.
- Maintainability.
- Correct monetary calculations.
- Clear validation errors.
- Responsive interface.
- Easy local setup.
- Easy VPS deployment.
- Basic security appropriate for a personal application.

## Development constraints

- Do not optimize for hypothetical future scale.
- Do not create abstractions before they are needed.
- Prefer explicit code over framework-heavy patterns.
- Keep Units and Bolts small.
- Do not separate Units merely by frontend, backend, or database technology.
