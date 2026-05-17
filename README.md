# Password Manager API - Backend Tech Stack

This document outlines the comprehensive technology stack used for the backend of the Zero-Knowledge Password Manager, including currently installed tools and those planned for future phases.

## Core Framework

- **[NestJS](https://nestjs.com/) (v11):** A progressive Node.js framework for building efficient, reliable, and scalable server-side applications. We use it for routing, dependency injection, and overall modular architecture.
- **[TypeScript](https://www.typescriptlang.org/):** Adds strict static typing to JavaScript, ensuring better developer experience, code quality, and fewer runtime errors.
- **Node.js:** The JavaScript runtime environment executing our backend code.

## Database & ORM

- **[PostgreSQL](https://www.postgresql.org/):** The primary relational database used for robust data storage. It's highly scalable and perfect for relational models (users, vaults, items, folders, etc.).
- **[Prisma](https://www.prisma.io/) (v7):** A Next-generation Node.js and TypeScript ORM. Used for type-safe database access, automated migrations, and declarative schema modeling.

## Security & Authentication _(To Be Added)_

- **[Better Auth](https://better-auth.com/):** A modern, comprehensive authentication library for TypeScript. We will use this to manage our sessions, users, and 2FA.
  - _Zero-Knowledge Adaptation:_ Better Auth normally expects a plaintext password. We will instead send our client-side generated "Authentication Hash" as the password payload. Better Auth will securely hash this _again_ before storing it, providing defense-in-depth without breaking our zero-knowledge architecture.
- **helmet:** To secure our HTTP endpoints by setting various HTTP headers (e.g., preventing XSS, Clickjacking).

## Validation & Serialization _(To Be Added)_

- **class-validator:** For declarative input validation using decorators on Data Transfer Objects (DTOs). Ensures all incoming API requests (e.g., registering, creating vaults) are strictly validated before hitting the controller logic.
- **class-transformer:** To transform incoming plain JSON objects into class instances and strip out unknown properties (whitelisting).

## File Uploads & Object Storage _(To Be Added)_

- **@aws-sdk/client-s3 (AWS SDK v3):** For interacting with S3-compatible object storage (like AWS S3, Cloudflare R2, or MinIO). This is necessary for storing user attachments.
- **Multer:** Middleware for handling `multipart/form-data` during file uploads before securely piping them to object storage.

## API Documentation _(To Be Added)_

- **@nestjs/swagger & swagger-ui-express:** For generating automated, interactive API documentation (OpenAPI spec). This will allow the frontend team to easily understand and test the API endpoints.

## Testing & Quality Assurance

- **[Jest](https://jestjs.io/):** A delightful JavaScript Testing Framework used for unit testing services, controllers, and utilities.
- **Supertest:** Used alongside Jest for robust End-to-End (E2E) testing of HTTP endpoints.
- **ESLint & Prettier:** For strict code linting and consistent formatting across the codebase.

## Infrastructure & DevOps

- **Docker & Docker Compose:** For containerizing the application and its dependencies (like PostgreSQL and Redis/MinIO if needed) to ensure identical environments across local development, staging, and production.
- **GitHub Actions (Planned):** For Continuous Integration (CI) to automatically run tests, linting, and Docker builds on pull requests.
# passify-be
