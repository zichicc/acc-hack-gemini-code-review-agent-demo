# Project: FastAPI User Management API

## Project Overview

This project is a modernized, cloud-native API service for managing users, built with FastAPI. It was originally a Flask application and has been refactored to leverage modern, asynchronous Python capabilities.

The key technologies used are:

-   **FastAPI**: A high-performance Python web framework for building APIs.
-   **Docker**: For containerizing the application and its dependencies.
-   **PostgreSQL**: As the database for storing user data.
-   **asyncpg**: An asynchronous Python driver for PostgreSQL.
-   **Pydantic**: For data validation and settings management.

The application is designed to be run in a containerized environment and uses an asynchronous connection pool to efficiently manage database connections.

## Building and Running

### Prerequisites

-   Docker
-   Docker Compose

### Building the Docker Image

To build the application's Docker image, run the following command from the `fastapi-sample-modernized` directory:

```bash
docker build -t app-image .
```

### Running the Application

To run the application and the PostgreSQL database, use Docker Compose:

```bash
docker-compose up
```

The API will be available at `http://localhost:8080`.

## Development Conventions

-   **Asynchronous Code**: All API endpoints and database interactions are implemented using `async/await` for improved performance and scalability.
-   **Data Validation**: Pydantic models are used for request and response data validation, ensuring data integrity and providing clear API documentation.
-   **Configuration**: Application settings are managed through environment variables, following the 12-factor app methodology. A `Settings` class in `app/config.py` loads these variables.
-   **Dependency Injection**: FastAPI's dependency injection system is used to provide database connections and configuration to the API endpoints.

## API Endpoints

| Method | Path               | Description        |
|--------|--------------------|--------------------|
| GET    | `/health`          | Health check       |
| GET    | `/`                | API info           |
| GET    | `/api/users`       | List all users     |
| POST   | `/api/users`       | Create a new user  |
| GET    | `/api/users/{id}`  | Get user by ID     |
| DELETE | `/api/users/{id}`  | Delete a user      |
