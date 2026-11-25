# Mission

<!-- Owner: humans only. This file is on the protected list; the factory cannot edit it. -->

**Derived from:** docs/PRD.md
**Last reconciled with it:** 2026-11-25

## What Tiny Todo is

Tiny Todo is a small HTTP API that lets one person keep a list of todos: add one,
list them, mark one done, delete one. Its purpose is to be a minimal, real product
for exercising the AI software factory end to end.

It assumes a single user, a single process and a single local SQLite file. Those
assumptions are invariants below.

## Who it is for

- A developer who wants a todo list they can drive with `curl` or a script.

Tiny Todo is not a task-management platform or a web app.

## Core capabilities (in scope)

**Todos**
- Create a todo with a non-empty title
- List todos in creation order
- Mark a todo done
- Delete a todo

**Operations**
- `GET /health` reports the service is up
- `GET /build-id` reports the commit the server was started from
- One documented start command; data persists across restarts

## Out of scope -- the factory must never build this

**Identity**
- User accounts, login, API keys or any authentication
- Multiple users or tenants sharing one instance

**Interface**
- A web or mobile UI
- Real-time push (websockets, SSE)

**Features**
- Due dates, reminders or notifications
- Tags, projects, priorities or search
- Syncing with external services (calendars, other todo apps)

## Hard invariants -- not tunable by any issue

1. **Single local SQLite store.** No external database or network storage; keeps the
   app runnable with one command and no setup.
2. **A write is acknowledged only after it is persisted.** A todo the API confirmed
   must survive a restart.
3. **The factory cannot modify governance files.** `MISSION.md`, `FACTORY_RULES.md`
   and the conventions file are the constitution. A PR touching any of them is an
   automatic reject.
4. **The factory cannot modify its own judge.** `harness/` and the holdout scenarios
   define what "working" means here. Adding an assertion is always welcome;
   removing or loosening one is a human decision, always.

## Allowed evolutions

- Choosing between the standard library and FastAPI for the HTTP layer
- Improving tests, error messages and code structure freely

## Definition of done

**Gate 1 -- static checks and tests pass.** `python harness/ci.py` and `pytest`.

**Gate 2 -- errors are explicit.** Invalid input returns 400 and unknown ids return
404, each with a JSON error message.

**Gate 3 -- the end-to-end path passes as a real user.**

1. Start the app with its documented start command.
2. `POST /todos` a new todo.
3. `PATCH` it to done.
4. `GET /todos` shows it, marked done, also after a restart.

## Open questions -- decisions nobody has made yet

The factory may propose an answer to any of these, build against it, and record what
it assumed -- the merge is then held for a human.

- **Q1** Should `GET /todos` support filtering by done/open?
- **Q2** What is the maximum title length?

**Except these, which do stop the factory:**

- Anything that introduces identity, auth, or who may act as whom
- Any migration or deletion of existing stored data

## Decisions

- 2026-11-25 **Which port does it listen on by default?** 8000, overridable by `PORT`.

## What the factory does NOT own -- permanently human

- Is the API pleasant to use -- naming, response shapes
- Is the README understandable to a first-time user

The factory owns the domain rules and the data model: the layer whose correctness
can be asserted.
