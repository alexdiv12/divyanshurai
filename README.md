# Java Task Tracker API

A small Java 17 + Spring Boot REST API for managing tasks. It is designed as a hands-on project for learning Maven, Dockerfiles, Docker images, containers, and Docker Compose.

## Tech stack

- Java 17
- Spring Boot 3.4
- Spring Web
- Spring Data JPA
- H2 in-memory database
- Maven
- Docker

## Run locally (without Docker)

You need Java 17+ and Maven installed.

```bash
mvn spring-boot:run
```

The API starts at `http://localhost:8080`.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/{id}` | Get one task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

### Create a task

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Docker"}'
```

### Get all tasks

```bash
curl http://localhost:8080/api/tasks
```

### Mark a task complete

```bash
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Docker","completed":true}'
```

### Delete a task

```bash
curl -X DELETE http://localhost:8080/api/tasks/1
```

## Run with Docker

Make sure Docker Desktop is running.

### 1. Build the image

```bash
docker build -t java-task-tracker .
```

### 2. Start a container

```bash
docker run --name task-tracker -p 8080:8080 java-task-tracker
```

Open `http://localhost:8080/api/tasks` or use the curl examples above.

### 3. Useful Docker commands

```bash
docker ps
docker logs task-tracker
docker stop task-tracker
docker rm task-tracker
docker images
```

To run the container again after stopping and removing it:

```bash
docker run --name task-tracker -p 8080:8080 java-task-tracker
```

### 4. Use Docker Compose

```bash
docker compose up --build
```

Stop it with:

```bash
docker compose down
```

## Learn the Dockerfile

- `FROM`: chooses the base image.
- `AS build`: names the build stage.
- `WORKDIR`: sets the working directory inside the image.
- `COPY`: copies files into the image.
- `RUN`: executes a command while building the image.
- `EXPOSE`: documents the port used by the application.
- `ENTRYPOINT`: defines the command used to start the container.
- `COPY --from=build`: copies the JAR from the build stage into the smaller runtime stage.

This is a multi-stage Docker build: Maven and the JDK are used to compile the app, while the final image only needs a Java runtime.

## Important note about the database

This starter project uses an H2 in-memory database. Tasks are reset when the application stops. That keeps the first Docker exercise simple. A useful next improvement is replacing H2 with PostgreSQL and adding it as a second service in Docker Compose.

## Suggested GitHub repository description

`A beginner-friendly Java Spring Boot REST API demonstrating Maven dependencies, CRUD operations, multi-stage Docker builds, and Docker Compose.`
# divyanshurai
