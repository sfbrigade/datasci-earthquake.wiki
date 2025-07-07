### High-level Architecture

![high-level architecture](https://github.com/user-attachments/assets/b8997f1f-e68a-47a9-a258-6ffe61ec0bec)

### Overview
This project is a modern, cloud-native web application for earthquake hazard data, featuring a Next.js frontend, a FastAPI backend, ETL data pipelines (GitHub Actions), and a Postgres database hosted on Neon Cloud. The application is designed for both local development (using Docker) and cloud deployment (using Vercel and Neon).

### Docker Containers 
For local development and testing, the project uses Docker Compose to orchestrate several containers:

`frontend`:
Runs the Next.js application. Depends on the backend container to serve API requests during development.

`backend`:
Runs the FastAPI application. Depends on the db container for persistent data storage.

`db`:
A Postgres database container that stores real data. Data is persisted using a Docker volume, so it is not lost when the container is stopped or recreated.

`test_db`:
A separate Postgres database container used for running tests. It contains mock/test data and also depends on the main db container for initialization or migrations.

**Note**:
These containers are only used for local development and testing. In production, the frontend and backend are deployed as serverless functions on Vercel, and the database is hosted on Neon Cloud.

### More information
* [Backend](https://github.com/sfbrigade/datasci-earthquake/wiki/Backend)
* [Frontend](https://github.com/sfbrigade/datasci-earthquake/wiki/Frontend)
* [Database](https://github.com/sfbrigade/datasci-earthquake/wiki/Database)

