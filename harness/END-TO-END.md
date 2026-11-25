# Runtime scenarios

Observable journeys for Tiny Todo, driven over HTTP. Shared runtime verification owns
execution and evidence.

## A person captures a todo and finishes it

1. `POST /todos` with title `refill the kalimba humidifier`.
2. `GET /todos` shows it, with `done: false`.
3. `PATCH /todos/{id}` with `{"done": true}`.
4. `GET /todos` again. It is still there and marked done; no other todo changed.

**What would make this fail:** the todo does not come back, its state is stale, or
completing one todo changes the state of another.

## The list survives a restart

1. Add two todos with distinct titles.
2. Mark one of them done.
3. Restart the app.
4. Both todos are still listed, and exactly the one you completed is done.

**What would make this fail:** anything held only in memory, or a write that is
acknowledged before it is persisted.

## Bad input is rejected

1. `POST /todos` with an empty title. The response is 400 and nothing is added.
2. `PATCH /todos/999999` with `{"done": true}`. The response is 404.

**What would make this fail:** an empty todo appears in the list, or an unknown id
returns 200 or 500.
