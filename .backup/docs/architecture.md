# Project Architecture

Autospace is built as a monorepo using **Nx**, which allows for efficient code sharing and management of multiple applications and libraries.

## Monorepo Structure

The project is divided into two main categories: `apps/` and `libs/`.

### Applications (`apps/`)
- **api**: The central backend service built with NestJS. It handles data persistence, authentication, and business logic, exposing both GraphQL and REST endpoints.
- **web**: The main customer-facing web application.
- **web-admin**: Admin dashboard for system-wide management.
- **web-manager**: Dashboard for space managers.
- **web-valet**: Application for valet service providers.

### Libraries (`libs/`)
- **ui**: A shared UI component library following Atomic Design principles.
- **forms**: Shared form validation logic and schemas.
- **network**: Shared API client and networking utilities.
- **util**: Generic utility functions and helpers.
- **3d**: Components and utilities for 3D visualizations (e.g., parking space layouts).

## Backend Architecture

The API application follows a modular architecture typical of NestJS:
- **Modules**: Group related functionality (e.g., UsersModule, AuthModule).
- **Controllers/Resolvers**: Handle incoming HTTP/GraphQL requests.
- **Services**: Contain the core business logic.
- **Prisma**: Acts as the data access layer, providing a type-safe interface to the PostgreSQL database.

## Frontend Architecture

Frontend applications are built with Next.js and follow a component-driven approach:
- **Atomic Design**: Components in `libs/ui` are organized into Atoms, Molecules, Organisms, and Templates.
- **State Management**: Uses React hooks and potentially external libraries for complex state.
- **Data Fetching**: Next.js data fetching methods (Server Components, etc.) and potentially React Query for client-side side-effects.

## Dependency Flow

```mermaid
graph TD
    subgraph Apps
        API[api]
        WEB[web]
        ADMIN[web-admin]
    end

    subgraph Libs
        UI[ui]
        FORMS[forms]
        NET[network]
        UTIL[util]
    end

    WEB --> UI
    WEB --> FORMS
    WEB --> NET
    ADMIN --> UI
    ADMIN --> NET
    API --> UTIL
    NET --> UTIL
    UI --> UTIL
```
