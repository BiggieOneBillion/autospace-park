# Backend Data Flow

Understanding how data moves through the Autospace API is crucial for effective development and debugging.

## 🔄 The Request Lifecycle

Whether a request comes via GraphQL or REST, it follows a consistent path through the system.

### 1. Request Entry
- **REST**: Hits a **Controller**.
- **GraphQL**: Hits a **Resolver**.

### 2. Processing (Middlewares & Guards)
The request passes through several layers of processing:
- **Pipes**: Validate and transform incoming data (handled by `class-validator` and `class-transformer`).
- **Guards**: Check permissions (e.g., `AuthGuard` using JWT, Role-based guards for Admins/Managers).
- **Interceptors**: Pre/Post-process the data (e.g., logging or response mapping).

### 3. Business Logic (Services)
The Controller or Resolver delegates the actual work to a **Service**. Services contain the primary business logic, ensuring it remains transport-agnostic.

### 4. Database Interaction (Prisma)
Services interact with the PostgreSQL database using the **Prisma Client**.

### 5. Response
The data flows back up the chain, potentially being transformed by interceptors, before being sent to the client.

## 📊 Data Flow Diagrams

### REST Request Flow
```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant Prisma
    participant DB

    Client->>Controller: HTTP Request (JSON)
    Controller->>Service: Call Method
    Service->>Prisma: Query/Mutation
    Prisma->>DB: SQL Query
    DB-->>Prisma: Result Set
    Prisma-->>Service: Typed Object
    Service-->>Controller: Business Object
    Controller-->>Client: HTTP Response (JSON)
```

### GraphQL Request Flow
```mermaid
sequenceDiagram
    participant Client
    participant Resolver
    participant Service
    participant Prisma
    participant DB

    Client->>Resolver: GraphQL Query/Mutation
    Resolver->>Service: Call Method
    Service->>Prisma: Query/Mutation
    Prisma->>DB: SQL Query
    DB-->>Prisma: Result Set
    Prisma-->>Service: Typed Object
    Service-->>Resolver: Business Object
    Resolver-->>Client: GraphQL Response
```

## 💡 Flow Rationale

### Centralized Service Logic
By keeping the core logic in **Services** and making **Controllers/Resolvers** thin wrappers, we achieve:
- **Reusability**: The same business logic can be exposed via both REST and GraphQL without duplication.
- **Testability**: Services are easy to unit test as they don't depend on HTTP contexts.
- **Consistency**: Ensures that validation and business rules are applied identically regardless of the entry point.
