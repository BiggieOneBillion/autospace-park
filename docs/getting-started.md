# Getting Started

Follow these instructions to set up the Autospace project on your local machine.

## Prerequisites

Ensure you have the following installed:
- **Node.js**: (Version 18 or higher recommended)
- **Yarn**: (Version 1.22.x or higher)
- **Docker**: For running the database and other services.
- **Git**: For version control.

## Installation Steps

### 1. Clone the Repository
```bash
git clone https://github.com/karthickthankyou/autospace-workshop.git
cd autospace-workshop
```

### 2. Install Dependencies
```bash
yarn install
```

### 3. Environment Configuration
Create a `.env` file in the root directory and in `apps/api/`. You can copy the examples:
```bash
cp apps/api/.env.example apps/api/.env
```
*Note: Make sure to update the environment variables with your local configuration.*

### 4. Start Infrastructure
Run Docker Compose to start the PostgreSQL database:
```bash
docker-compose up -d
```

### 5. Database Setup
Apply Prisma migrations to initialize the database schema and seed initial data:
```bash
yarn nx run api:prisma-migrate
yarn nx run api:seed
```

## Running Applications

You can start the applications individually using Nx:

- **Launch API**: `yarn nx serve api`
- **Launch Web (Main)**: `yarn nx serve web`
- **Launch Admin**: `yarn nx serve web-admin`

Alternatively, you can navigate into individual app directories and run `yarn dev`.

## Common Commands

- **Format Code**: `yarn format:write`
- **Lint Code**: `yarn lint`
- **Build All**: `yarn build`
- **Run Tests**: `yarn nx test api`
```
