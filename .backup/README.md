# Autospace Workshop 🚗💨

Welcome to the **Autospace Workshop** project! This repository is a full-stack monorepo designed for parking management and automated vehicle services. Built with scalability and modern developer experience in mind, it utilizes the latest tools in the TypeScript ecosystem.

---

## 🚀 Quick Start

Get the project up and running on your local machine in minutes.

1.  **Clone the Repo**:
    ```bash
    git clone https://github.com/karthickthankyou/autospace-workshop.git
    cd autospace-workshop
    ```
2.  **Install Dependencies**:
    ```bash
    yarn install
    ```
3.  **Start Services**:
    ```bash
    docker-compose up -d
    ```
4.  **Run Migrations**:
    ```bash
    yarn nx run api:prisma-migrate
    ```

For detailed instructions, see the [Getting Started Guide](docs/getting-started.md).

---

## 📚 Documentation

Detailed documentation is available in the `docs/` directory to help you understand and contribute to the project:

- **[Architecture](docs/architecture.md)**: Overview of the monorepo structure, backend, and frontend design.
- **[Technology Stack](docs/tech-stack.md)**: Complete list of tools, frameworks, and libraries used.
- **[Getting Started](docs/getting-started.md)**: Step-by-step setup, environment configuration, and running the apps.

---

## 🏗 Project Structure

This monorepo is powered by **Nx** and is organized into applications and shared libraries:

- **`apps/`**: Contains the API, Web, Admin, Manager, and Valet applications.
- **`libs/`**: Contains shared UI components, form schemas, networking tools, and utilities.

---

## 🛠 Main Commands

| Command | Description |
| :--- | :--- |
| `yarn nx serve api` | Start the backend API |
| `yarn nx serve web` | Start the main web application |
| `yarn format:write` | Format all code using Prettier |
| `yarn lint` | Lint the codebase |
| `yarn build` | Build all projects in the monorepo |

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
