# Backend Architecture

The Autospace API is a robust, modular service built with **NestJS** and **Prisma**. It serves as the central hub for the entire platform, providing data and logic to various frontend applications.

## 🏗 Architectural Layers

The backend is organized into clear layers to ensure separation of concerns:

1.  **Transport Layer**: Handles incoming requests via **GraphQL (Resolvers)** and **REST (Controllers)**.
2.  **Logic Layer**: Contained within **Services**, where the core business rules reside.
3.  **Persistence Layer**: Managed by **Prisma ORM**, providing a type-safe interface to the PostgreSQL database.

## 📂 Project Organization

The source code in `apps/api/src` is structured by domain models:
- `models/`: Each directory (e.g., `users`, `garages`, `bookings`) contains its own Module, Service, Resolvers, and Controllers.
- `common/`: Shared utilities, filters, guards, and decorators.

## 💡 Architectural Rationale

### Why GraphQL *and* REST?
The project employs a hybrid approach:
- **GraphQL**: Used for the majority of UI-driven data fetching. Its flexibility allows the frontend to request exactly what it needs (e.g., fetching a garage along with its reviews and slots in one go), reducing over-fetching and the number of network requests.
- **REST**: Provided via Swagger documentation. This is often preferred for standard CRUD operations, integration with external tools, or when simple, predictable endpoints are needed for codegen in other parts of the monorepo.

### Why Prisma?
Prisma was chosen as the ORM for several reasons:
- **Type Safety**: Automatically generated TypeScript client ensures that database queries are type-safe.
- **Developer Productivity**: The schema-first approach makes database modeling intuitive and reduces boilerplate code for migrations.
- **Performance**: Efficient query execution and a clean API for handling complex relations.

### Modular Design
By organizing the backend into distinct modules (`UsersModule`, `GaragesModule`, etc.), the codebase remains maintainable as it grows. Each module is self-contained, making it easier to test and reason about.

### Monorepo (Nx)
Using Nx allows the backend to easily share logic (e.g., types, validation schemas) with the frontend applications through shared libraries in the `libs/` directory.
