# Holdout scenarios

Acceptance checks the agents building the code never see. They are written from the product document,
not from the issues or the code, and they test the space between issues: one rule on every surface,
sequences, what must never happen by any route, and old behaviour that has to keep working.

This file is committed so the team shares it. People read and edit it freely. Agents cannot: the hook
in `.factory/hooks/holdout_fence.py` refuses every agent except the `holdout-writer` and
`holdout-verifier` subagents, and `.ignore` keeps the folder out of searches. The app check and the
manager run these through the verifier, which reports only a verdict and what a user sees.

No scenarios yet. Write the first set before the backlog is built (ask your coding agent to dispatch
the holdout-writer with the product document), or by hand in this form:

```
## H-01 A short title in the user's words
Protects: the product rule it guards (PRD section or rule number)
Touches: the product areas it exercises, so a change is checked only against scenarios it can affect
Setup: the state to start from
Steps: what a user does, through the app's public surface
Expect: what a user sees, exactly where the product document fixes it
Author: owner
```

Scenarios are added and tightened, never loosened, except by the owner with a reason recorded here.

## H-01 A todo I create shows up in the list exactly as it was returned to me
Protects: PRD requirements 1 and 2 (create returns the todo with an id and done false; list shows all todos)
Touches: create, list
Setup: a freshly started server with no todos
Steps: create a todo titled "Buy milk"; immediately list todos
Expect: the create response carries the title "Buy milk", an id, and done false; the very next list contains exactly one todo, with the same id, the same title and done false
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-02 An empty title never creates a todo, by any route
Protects: PRD requirement 1 (empty title -> 400)
Touches: create, list, persistence
Setup: a running server holding one todo, "Keep me"
Steps: try to create a todo with title ""; then with the title field missing from the JSON body; then with title null; then with a body that is not JSON at all; list todos; restart the server; list todos again
Expect: the empty-string attempt is answered with 400 (fixed by the PRD); every other attempt is rejected with a client error, never a server error and never a success; both lists show only "Keep me", unchanged
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-03 The list keeps creation order through any mix of changes
Protects: PRD requirement 2 (list in creation order), with requirements 3 and 4
Touches: create, mark done, delete, list
Setup: a freshly started server with no todos
Steps: create "A", "B", "C", "D" in that order; mark "C" done; delete "A"; create "E"; mark "B" done; list todos
Expect: the list is exactly B, C, D, E in that order; B and C are done, D and E are not; marking done never moves a todo in the list
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-04 Creation order and done states survive a restart
Protects: PRD requirement 5 (data persists in a SQLite file across restarts) together with requirement 2
Touches: persistence, list, mark done, delete
Setup: a server started with its one command, with no todos
Steps: create "one", "two", "three", "four"; mark "two" done; delete "three"; record the list; stop the server and start it again with the same one command; list todos
Expect: the list after the restart is identical to the one recorded before it: same todos, same ids, same titles, same done states, same order (one, two, four; only two done)
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-05 A deleted todo stays gone, even after a restart
Protects: PRD requirements 4 and 5
Touches: delete, list, mark done, persistence
Setup: a running server holding "Gone" and "Stays"
Steps: delete "Gone"; list todos; try to mark "Gone" done using its old id; try to delete "Gone" again; restart the server; list todos; again try to mark "Gone" done and to delete it
Expect: every list shows only "Stays"; every attempt on the old id of "Gone", before and after the restart, is answered with 404 (fixed by the PRD) and brings nothing back; "Stays" is untouched throughout
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-06 Unknown ids are refused the same way on every change
Protects: PRD requirements 3 and 4 (unknown id -> 404)
Touches: mark done, delete
Setup: a running server holding a single todo, "Real"
Steps: mark done, then delete, an id that was never issued (for example a very large number); then do the same with an id that is not a number at all (for example "abc"); list todos
Expect: the never-issued id is answered with 404 on both mark done and delete; the non-numeric id is answered with a client error (404 or a validation error), never a server error; "Real" is still listed and still not done
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-07 Marking one todo done touches nothing else
Protects: PRD requirement 3 (mark a todo done) with requirement 2
Touches: mark done, list
Setup: a running server holding "First", "Second", "Third", none done
Steps: mark "Second" done; mark "Second" done a second time; list todos
Expect: both mark-done requests succeed; the list shows "Second" done with its title and id unchanged, and "First" and "Third" still not done, all in their original order
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-08 New todos after a restart get fresh ids and go to the end
Protects: PRD requirements 1, 2 and 5
Touches: create, delete, persistence, list
Setup: a running server where "A", "B", "C" were created, then "C" was deleted
Steps: restart the server; create "D"; list todos; try to mark "C" done using its old id
Expect: "D" gets an id different from every id issued before the restart, including the deleted "C"'s; the list is A, B, D in that order; the old id of "C" is still answered with 404 and does not reach "D"
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-09 Titles come back exactly as I typed them, now and after a restart
Protects: PRD requirements 1, 2 and 5
Touches: create, list, persistence
Setup: a freshly started server with no todos
Steps: create todos titled: "Café ☕ 日本語", a title containing both single and double quotes, "'); DROP TABLE todos; --", "  leading and trailing spaces  ", and a 1000-character title; list todos; restart the server; list todos again
Expect: each create succeeds; both lists show all five titles exactly as sent, in creation order, and the server keeps working (a further create and list succeed); nothing is lost, altered or executed
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-10 Rejected requests leave no trace anywhere
Protects: PRD requirements 1, 3, 4 and 5 (failed requests change nothing)
Touches: create, mark done, delete, list, persistence
Setup: a running server holding "Alpha" (done) and "Beta" (not done); record the list
Steps: send a create with an empty title; mark done an unknown id; delete an unknown id; list todos; restart the server; list todos
Expect: each request is refused (400, 404, 404, as the PRD fixes); both lists are identical to the recorded one, including ids, done states and order
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-11 Health says ok whatever state the data is in
Protects: PRD requirement 6 (GET /health returns 200 {"status": "ok"})
Touches: health, persistence
Setup: a freshly started server with no todos
Steps: check health; create several todos, mark one done, delete one; check health; restart the server; check health
Expect: every health check returns 200 with exactly {"status": "ok"}, before any data, with data, and right after a restart
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-12 The build id names the commit the server was started from, not the latest one
Protects: PRD requirement 7 (GET /build-id returns the git commit SHA the server was started from)
Touches: build id, startup
Setup: a clean checkout at a known commit; record that commit's full SHA
Steps: start the server with its one command; read the build id; without restarting, make a new commit in the checkout; read the build id again; restart the server; read the build id
Expect: the first two reads show the SHA recorded at setup (an abbreviation is acceptable only if it is an unambiguous prefix of that SHA); the read after the restart shows the new commit's SHA
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7

## H-13 A fresh checkout starts with one command and an empty list
Protects: PRD Tech (started with one command) and requirements 2, 5 and 6
Touches: startup, persistence, list, health
Setup: a fresh clone with no database file present and dependencies installed as the project documents
Steps: start the server with its single documented command; check health; list todos; create a todo; stop and start again with the same command; list todos
Expect: the server starts without any manual setup step (no hand-made database or tables); health is ok; the first list is empty; after the restart the created todo is listed
Author: writer, 2026-11-25, initial set from docs/PRD.md requirements 1-7
