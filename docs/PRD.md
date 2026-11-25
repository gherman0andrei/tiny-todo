# Tiny Todo — PRD

## Summary
A single-user todo HTTP API in Python. Proof of concept for running the AI software factory.

## Requirements
1. `POST /todos` with JSON `{"title": "..."}` creates a todo and returns it with an `id` and `done: false`. Empty title -> 400.
2. `GET /todos` lists all todos in creation order.
3. `PATCH /todos/{id}` with `{"done": true}` marks a todo done. Unknown id -> 404.
4. `DELETE /todos/{id}` removes a todo. Unknown id -> 404.
5. Data persists in a SQLite file across restarts.
6. `GET /health` returns 200 `{"status": "ok"}`.
7. `GET /build-id` returns the git commit SHA the server was started from.

## Tech
Python 3.10+, standard library or FastAPI, pytest for tests, started with one command.

## Out of scope
Users, authentication, a web UI, multi-tenancy, due dates, tags, search.
