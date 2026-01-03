# Backend Setup Guide

This guide provides detailed instructions for setting up and running the Autospace API (`apps/api`) locally.

## Prerequisites

Ensure you have the following installed:
- **Node.js**: (v18+)
- **Yarn**: (v1.22+)
- **Docker**: For running the PostgreSQL database.

## 🛠 Installation & Configuration

### 1. Environment Variables
The API requires several environment variables to function. Create a `.env` file in `apps/api/` based on `.env.example`.

```bash
# apps/api/.env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/autospace?schema=public"
JWT_SECRET="your_highly_secure_secret_here"
PORT=3000
```

### 2. Database Initialization
The project uses **Prisma** as the ORM. You need to apply migrations to create the database schema and seed the initial data.

```bash
# From the root directory
yarn nx run api:prisma-migrate
yarn nx run api:seed
```

## 🚀 Running the API

### Development Mode
Runs the NestJS server with hot-reload enabled:
```bash
yarn nx serve api
```

### Production Mode
Builds the project and runs the compiled output:
```bash
yarn nx build api
node dist/apps/api/main.js
```

## 🔍 API Documentation

Once the server is running, you can access the documentation at:

- **Swagger (REST)**: [http://localhost:3000/](http://localhost:3000/)
- **GraphQL Playground**: [http://localhost:3000/graphql](http://localhost:3000/graphql)

> [!TIP]
> Use the Apollo Studio Explorer for a better GraphQL development experience by connecting it to your local endpoint.
