# Technology Stack

The Autospace project leverages a modern, robust, and scalable technology stack. This document details the key technologies used across the monorepo.

## Languages & Core
- **TypeScript**: Used throughout the project for both backend and frontend, ensuring type safety and improved developer experience.
- **Node.js**: The underlying runtime for all applications.

## Backend (apps/api)
- **NestJS**: A progressive Node.js framework for building efficient, reliable, and scalable server-side applications.
- **Prisma**: Next-generation Node.js and TypeScript ORM for interacting with the database.
- **Apollo GraphQL**: Used for building a flexible and efficient API layer.
- **Swagger**: Integrated for REST API documentation.
- **PostgreSQL**: The relational database used for data storage.
- **Bcryptjs**: Used for secure password hashing.
- **JWT (JSON Web Token)**: For stateless authentication.

## Frontend (apps/web, apps/web-admin, etc.)
- **Next.js**: The React framework for production, used for all web applications.
- **React**: The core UI library.
- **Tailwind CSS**: A utility-first CSS framework for rapid UI development.
- **NextAuth.js**: Authentication for Next.js applications.
- **Tabler Icons**: A comprehensive set of open-source icons.

## Shared Libraries (libs/)
- **Atomic Design**: The UI library (`libs/ui`) follows Atomic Design principles (Atoms, Molecules, Organisms, Templates).
- **Zod / Class-Validator**: For schema validation and data integrity.

## Tooling & Infrastructure
- **Nx**: A smart, fast, and extensible build system with first-class monorepo support.
- **Docker**: Used for containerizing the database and other services via `docker-compose`.
- **Husky**: Git hooks for enforcing code quality (linting, formatting) before commits.
- **Prettier**: Code formatter for consistent code style.
- **ESLint**: Pluggable linting utility for TypeScript/JavaScript.
- **Yarn**: Package manager for the monorepo.
