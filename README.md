# Todo API

A simple Node.js API for managing todos, dockerized with MongoDB.

## Endpoints

- GET /todos — get all todos
- POST /todos — create a new todo (body: {title, description})
- GET /todos/:id — get a single todo by id
- PUT /todos/:id — update a single todo by id (body: {title, description, completed})
- DELETE /todos/:id — delete a single todo by id

## Running

1. Ensure Docker and Docker Compose are installed.
2. Run `docker-compose up` in the root directory.
3. API will be available at http://localhost:3000

Data is persisted in the mongo-data volume.