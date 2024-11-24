# Technical Documentation

## API Usage

You can interact with the FastAPI app via the following endpoints:
- **GET** `/items`: Retrieve all items.
- **POST** `/items`: Create a new item.

## Dockerfile Explanation

The Dockerfile for the application is set up as follows:
```dockerfile
FROM postgres:15
ARG POSTGRES_USER=postgres
ARG POSTGRES_PASSWORD=postgres
ARG POSTGRES_DB=postgres

ENV POSTGRES_USER=$POSTGRES_USER \
    POSTGRES_PASSWORD=$POSTGRES_PASSWORD \
    POSTGRES_DB=$POSTGRES_DB

COPY db/init.sql /docker-entrypoint-initdb.d/
