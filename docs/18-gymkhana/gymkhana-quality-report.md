# Gymkhana: quality report

Sections 1, 2 and 3 were re-run on 2026-12-06 at `ff532d0` ("Q2 results") with the Q2 fixes
applied (one comment-only change to `journeys.spec.ts`, one new test in `test_concurrency.py`).
The read replay in section 8, the live probes in section 6 and the fresh install in section 7
are from 2026-12-05 at `2d20d11` ("Q1 triage"). All were run with PostgreSQL, the IAM on 8001
and `make dev` on 8002 running. The last module code change is `ed375ef` (2026-11-28); the
commits after it change only tests, `triage.md` and this report. Sections 4, 5 and 9, section 7's IAM seed, and section 8's hand
walkthrough are from 2026-11-22 at `6d303c1`. "Not run" means not run, with the reason;
nothing here is inferred.

## 1. `make check` and `make check-client`

Run on 2026-12-06 at `ff532d0` with the Q2 fixes:

```
$ make check            # exit 0
Contracts: 5 kept, 0 broken.          (incl. "Layering inside gymkhana KEPT")
no cross-module foreign keys
all contract getters are plural
nav items and client routes agree
permission manifest matches the registries
openapi schema matches the code
$ .venv/bin/python -m pytest -q --junitxml=…   # the suite make check runs, exit 0
865 cases: 865 passed, 0 failed, 0 skipped
  includes the 135 spec tests (FR 34, UC 29, BR 45, WF 27), all passing

$ make check-client     # exit 0
 Test Files  14 passed (14)
      Tests  82 passed (82)
✓ built in 4.16s

$ make e2e              # exit 0, IAM on 8001 and make dev on 8002
  25 passed (1.7m)         107 requests in the make dev log during the run, 0 of them 5xx

$ DJANGO_SETTINGS_MODULE=config.settings.prod … manage.py check --deploy --fail-level WARNING
System check identified no issues (2 silenced).
```

The e2e global setup signs every test account in to the IAM, which allows five logins a
minute; a run started within a minute of another can stop there with 429. Each run here
started at least a minute after the last.

The review's greps, on 2026-12-06: the AI-name grep over commit messages, the instruction-file
diff grep, the AI-name grep over the module's files and the skipped-test grep print nothing;
commit authors are only `revankumarz` and `Saroj Aman`; the reference script writes 77 ids and
`git status --porcelain` is empty afterwards.

The module's largest chunk is `MyClubsPage` at 3.75 kB gzip; all six pages, `routes` and
`hooks` together are under 20 kB gzip, inside the 150 kB budget.

## 2. Coverage (Step 5.14)

Run on 2026-12-06 at `ff532d0` with the Q2 fixes (both exit 0; 278 passed each time; the
module run repeated three times, the same total each time):

```
$ pytest modules/gymkhana --ignore=modules/gymkhana/tests/spec --cov=modules/gymkhana --cov-branch --cov-fail-under=90
modules/gymkhana/api/views.py   300  1  26  1  99%
TOTAL                          1652  1 234  1  99%
Required test coverage of 90% reached. Total coverage: 99.89%

$ pytest modules/gymkhana --ignore=modules/gymkhana/tests/spec --cov=modules/gymkhana/domain --cov-branch --cov-fail-under=95
TOTAL                           148  0  54  0 100%
Required test coverage of 95% reached. Total coverage: 100.00%
```

The one uncovered line is `OpenPollListView`'s `swagger_fake_view` guard, which only schema
generation reaches (and `make schema-check` exercises it). No `# pragma: no cover` is used.
Until Q2, `services/memberships.py:51-52` (the unique constraint refusing a duplicate
application that slipped past the check) was reached only when the threaded race test happened
to collide, so the total moved between runs; a test that forces that path now covers it every
run.

## 3. Test counts

| File | Tests | Concern |
|---|---|---|
| test_domain.py | 32 | every branch of every pure rule |
| test_state_machine.py | 54 | every illegal move and wrong actor, enumerated from the table |
| test_journeys.py | 44 | each use case through HTTP, with its alternate and exception flows |
| test_privilege_escalation.py | 79 | both gates on all 22 endpoints, 401, role switch, CSRF, 429, 400 filters |
| test_scoping_isolation.py | 10 | one club's or councillor's rows never reach another |
| test_concurrency.py | 7 | real threads on a barrier: booking, application, vote, approvals, names; the constraint behind a lost race |
| test_query_budgets.py | 10 | same query count with 2 and 22 clubs, ≤ 8 per list |
| test_notifications.py | 13 | the drain runs once, twice in a row, twice at once |
| test_schedule.py | 3 | beat entry merged, task registered and routed |
| test_contracts.py | 4 | `get_club_affiliations`, `students_in_cohorts` |
| test_commands.py | 9 | venue seeding, readiness, manual drain |
| test_service_edges.py | 10 | refusals reachable only below the API |
| test_client_route_guards.py | 3 | every route guarded by its nav item's permission |
| **Total** | **278** | |

Counted from the junit file of the coverage run in section 2 on 2026-12-06 (spec tests excluded). Journey tests by
the use case their name starts with (main flows that span two use cases
are named for both): UC-GYM-001 5, UC-GYM-001+011 1, UC-GYM-002 4, UC-GYM-003 3,
UC-GYM-004 4, UC-GYM-004+005 1, UC-GYM-005 3, UC-GYM-006 2, UC-GYM-006+007 1,
UC-GYM-007 4, UC-GYM-008 3, UC-GYM-009 2, UC-GYM-010 2, UC-GYM-010+012 1, UC-GYM-011 2,
UC-GYM-012 1. The remaining 5 journey tests cover listing, My Clubs and the people picker. Every one of the 77 live ids is cited by at least one test
(`grep -rn '<ID>' modules/gymkhana/tests`, test names normalised).

## 4. Five rules broken on purpose (Step 5.15)

Run on 2026-11-22 at `6d303c1`. Each file was copied to the scratchpad, broken, the module
suite run, and the copy restored.

| Rule broken | How | Caught by (failing count) |
|---|---|---|
| Scoping filter, BR-GYM-010 | `led_clubs` dropped its `user_id` filter | 13, e.g. `test_uc_gym_002_club_head_books_a_session…`, `test_uc_gym_008_club_head_replaces_both_leaders` |
| Permission gate, UC-GYM-002 | `SessionCreateView` lost `HasPermission` | 1, `test_module_grant_without_the_permission_is_403[post-sessions-…]` |
| Limit check, BR-GYM-017 | `amount < 0` became `amount < -1000` | 2, `test_br_gym_017_amount_is_zero_or_more`, `test_uc_gym_009_exception_flow…` |
| State transition, BR-GYM-004 | added `confirmed → confirmed` | 3, `test_uc_gym_011_exception_flow…`, `test_br_gym_004_approving_at_once_confirms_once`, `test_br_gym_004_and_011_confirmed_is_terminal` |
| Venue exclusivity under concurrency, BR-GYM-006 | removed the venue-day `select_for_update` | 1, `test_br_gym_006_overlapping_bookings_at_once_yield_one`, in 3 runs out of 3 |

The fifth was **not** caught at first. The test raced the day's first booking, which the
venue-day row's unique insert happens to serialize. The test now books an earlier slot first,
so only the lock can hold. After restoring: `273 passed`, and the concurrency file passed 3
runs out of 3.

## 5. Adversarial pass (Step 5.11)

| Question | Found | Done |
|---|---|---|
| Can an approver approve their own record? | A Club Head could approve their own application to the club they lead | Refused with `self_approval` (H2); the other leader approves. Tested |
| Can a thing appear in its own approval queue? | Same case; it appears, but cannot be approved by its owner | As above |
| Can a balance go negative? | No balance exists; a budget amount can't be negative | `check_amount` + `gym_budget_amount_non_negative` |
| Can something be back-dated without limit? | Bookings, poll expiry, report dates | Bookings: today to +365 days (H4). Polls: expiry not in the past, no upper limit (Q1). Reports: event not in the future (H5) and not before the club was created (R3-04 ruling), refused with `event_before_club`. Tested |
| Is a required third party unavailable? | The event's councillor may no longer be faculty | Event refused with `councillor_invalid`, telling them to ask Student Admin |
| Acting on an out-of-scope id directly? | Every Club Head write resolves its club through `led_clubs` | 404 for foreign clubs, reports, polls. Tested per write |
| Can a closed record still change? | Confirmed club/membership; expired poll | No edge out of `confirmed`; an expired poll answers 409 `poll_closed` |
| Does the same request twice take effect twice? | Application, vote, booking, approval | DB uniques plus row locks; threaded tests for each |
| Can a body field override server-owned state? | `status`, `user_id` sent on apply | Ignored; tested |
| Is the poll a secret ballot to the club? | Leaders see counts only; the audit trail omits the choice | Tested (`test_poll_counts_reach_only_the_creating_clubs_leaders`) |

## 6. Security self-audit (Step 7.7)

| Item | Result |
|---|---|
| Both gates on every view | Yes, all 22 endpoints, each gate tested separately; no `AllowAny`, no auth override |
| Serializers list fields; server fields read-only | Yes; no `__all__`/`exclude`; output serializers are entirely read-only |
| Reads start from `scoping.py`; ids in bodies checked | Yes: `club_id` through `led_clubs`/`clubs_for`; people ids through the directory |
| No raw SQL / eval / pickle / subprocess | grep clean |
| File uploads | None: documents are Drive links through `core/files/drive.py` (R1) |
| `throttle_scope` on every write | Yes (`gymkhana_write`, `gymkhana_vote`); 429 tested |
| Logs carry ids only | Two log lines, both ids and counts |
| No stack trace in errors | Tested |
| Cookie write without CSRF → 403 | Tested |
| Client: no `dangerouslySetInnerHTML`, no `localStorage`, all calls via `lib/http.ts` | grep clean |
| New dependencies | None |
| Deploy check, production settings | `System check identified no issues (2 silenced).` (the 2 predate this module) |

### Live probes over HTTP (2026-12-05, `2d20d11`)

Against the working database through a server on port 8012, with the real IAM. Each account
signed in, took `csrf_token`, and switched to the role shown; every write sent is one the
server must refuse.

| Who | Request | Status | Why |
|---|---|---|---|
| anonymous | `GET gymkhana/clubs` | 401 | not signed in |
| plain student stu00001 | `POST clubs/create` | 403 | lacks `gymkhana.club.create` |
| plain student | `POST clubs/1/approve` | 403 | lacks `gymkhana.club.approve` |
| plain student | `POST memberships/approve {"ids":[1]}` | 200, item 1 `refused` / `not_found` | the batch answers per item; leads no club, so nothing changed |
| plain student | `GET event-reports/1` | 404 | outside their scope |
| Club Head stu00002 | `GET memberships?club=abc` | 400 | not an integer |
| Club Head | `GET memberships?club=99999999999999999999999` | 200, empty | oversized id: no 500, no rows |
| Club Head | `GET memberships?club=999999`, `polls/managed?club=-1` | 200, empty | a filter on a club they do not lead returns no rows |
| Club Head | `POST sessions` with a club not led and missing fields | 400 | validation before scope |
| Club Head | `POST polls/create {"club_id":"x","question":[],"expires_at":"9999-99-99"}` | 400 | wrong types and a bad date |
| Club Head | `POST budget-requests/create {"amount":1e309,…}` | 400 | out-of-range amount |
| faculty fac00001 | `GET event-reports/999999` | 404 | no such report in scope |
| faculty | `GET clubs`, `POST clubs/create` | 403, 403 | module granted, permission not |

The server log for these 18 requests has 0 responses of 5xx. A list filter on another club
answers an empty 200, not 404: it is a filter over the caller's own scoped rows, and no row
leaks. The 404 rule applies to a record addressed by id, as `event-reports/<id>` shows.

## 7. Fresh install (Step 7.8)

Run on the throwaway `fusion_integrated_fresh` with `createdb`/`dropdb` (no Docker on this
machine), `DB_NAME` on every line.

```
Applying gymkhana.0001_initial... OK  |  Unapplying gymkhana.0001_initial... OK  |  Applying gymkhana.0001_initial... OK
gymkhana: registered but NOT active — 1 prerequisite(s) unmet:
    No Gymkhana venue list is in effect. Run `manage.py seed_gymkhana_venues --venue "<name>" ...` …
CommandError: gymkhana is not ready: 1 prerequisite(s) unmet.        (readiness exit=1)
$ seed_gymkhana_venues --venue "LHTC 101" --venue "Open Air Theatre"
Venue list 1 takes effect 2026-11-22 19:42: LHTC 101, Open Air Theatre
$ seed_modules → registered gymkhana (active)   |   gymkhana_readiness → gymkhana is ready. (exit=0)
accesscontrol_module: gymkhana|active
```

IAM seeded from the regenerated manifest, and one account granted its role:

```
$ seed_iam_permissions --manifest …/registry/permissions.json
  gymkhana: 18 mapping(s)
21 added, 0 revoked; 67 total
$ assign_role --user stf00063 --designation "Student Admin"
Granted 'Student Admin' on stf00063
  'Student Admin' was new, so it was added to the ERP's designations
```

Then `DB_NAME=fusion_integrated_fresh make dev`, and the first user action over HTTP: sign in
through the IAM as `stf00063`, list clubs, create one and confirm it.

```
POST auth/login -> 200
GET me -> active_role: Student Admin | gymkhana granted: True
GET gymkhana/clubs -> 200            {"results": []}
POST gymkhana/clubs/create -> 201    id 1, status open, leaders and councillor by name
POST gymkhana/clubs/1/approve -> 200 status confirmed
```

`runserver` log for those requests:

```
[22/Nov/2026 20:08:44] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:08:44] "GET /api/v1/me HTTP/1.1" 200 648
[22/Nov/2026 20:08:44] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 42
[22/Nov/2026 20:08:44] "POST /api/v1/gymkhana/clubs/create HTTP/1.1" 201 451
[22/Nov/2026 20:08:44] "POST /api/v1/gymkhana/clubs/1/approve HTTP/1.1" 200 486
```

The server was then stopped and the database dropped (`dropdb … fusion_integrated_fresh`;
`pg_database` count for it afterwards: 0).

**Re-run on 2026-12-05 at `2d20d11`**, as one shell command with `DB_NAME=fusion_integrated_fresh`
on every line (`dropdb --if-exists` through the second readiness run; the IAM was already
seeded and stf00063 already held `Student Admin`):

```
Applying gymkhana.0001_initial... OK  |  Unapplying gymkhana.0001_initial... OK  |  Applying gymkhana.0001_initial... OK
gymkhana: registered but NOT active — 1 prerequisite(s) unmet:
    No Gymkhana venue list is in effect. Run `manage.py seed_gymkhana_venues --venue "<name>" ...` …
CommandError: gymkhana is not ready: 1 prerequisite(s) unmet.        (readiness exit=1)
Venue list 1 takes effect 2026-12-05 13:54: LHTC 101, Open Air Theatre
  registered gymkhana (active)
gymkhana is ready.                                                    (readiness exit=0)
```

Then a server on the fresh database at 8012: sign in as stf00063, the first read, and one
write without `X-CSRF-Token`:

```
[05/Dec/2026 13:55:01] "POST /api/v1/auth/login HTTP/1.1" 200 91
[05/Dec/2026 13:55:01] "GET /api/v1/me HTTP/1.1" 200 648
[05/Dec/2026 13:55:01] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 42
[05/Dec/2026 13:55:01] "POST /api/v1/gymkhana/clubs/create HTTP/1.1" 403 222
```

Server stopped, database dropped; `pg_database` count for it afterwards: 0.

## 8. Browser walkthrough (Step 6.9)

Automated in a real browser (Chromium, Playwright) against the real IAM and `make dev`:
`make e2e` → **25 passed** on 2026-11-28 and again on 2026-12-05 at `2d20d11`, 15 of them Gymkhana's. UC-GYM-003's main flow is
completed in the browser: the Club Head books an event (201) and sees it in the schedule. The spec fails on any uncaught page
error, console error or 5xx, so "passed" also means none of those happened.

Walked by hand on 2026-11-22 by the person running this session, following a 10-step
checklist (Student Admin creates and confirms a club; a student applies, hits a guarded URL,
sees the schedule and votes; the Club Head approves, books, is refused an overlapping event,
creates a poll, reads results, submits a budget request and a report; the councillor reviews;
another faculty member sees nothing; one application done by keyboard alone). Reported
result: **all 10 steps ok, no console errors.**

| Role | Dump account | Use case | Spec | Automated | By hand |
|---|---|---|---|---|---|
| Student Admin | stf00063 | UC-GYM-001, UC-GYM-011 | e2e/gymkhana/journeys.spec.ts | passed | ok |
| Student (applicant, voter) | stu00004 | UC-GYM-004, UC-GYM-007 | journeys.spec.ts | passed | ok |
| Club Head | stu00002 | UC-GYM-005, 002, 003, 006, 008, 009, 010 | journeys.spec.ts | passed | ok |
| Club Faculty Councillor | fac00001 | UC-GYM-012 | journeys.spec.ts | passed | ok |
| Plain student | stu00001 | guarded pages | guarded-pages.spec.ts | passed | ok |
| Faculty | fac00001 | guarded pages | guarded-pages.spec.ts | passed | ok |
| Keyboard-only flow | stu00004 | UC-GYM-004 | — | — | ok |

### Server log for each row

Captured from `make dev` on 2026-11-22 by replaying each row's requests over HTTP as that
row's account (the hand walkthrough itself was not logged). Every line is real `runserver`
output; 409 and 403 are the refusals the row checks for. No 5xx in any row.

**Student Admin · stf00063 · UC-GYM-001, UC-GYM-011**

```
[22/Nov/2026 20:31:09] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:31:09] "GET /api/v1/me HTTP/1.1" 200 648
[22/Nov/2026 20:31:09] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 4397
[22/Nov/2026 20:31:09] "POST /api/v1/gymkhana/clubs/create HTTP/1.1" 201 441
[22/Nov/2026 20:31:09] "POST /api/v1/gymkhana/clubs/10/approve HTTP/1.1" 200 476
```

**Student (applicant) · stu00004 · UC-GYM-004**

```
[22/Nov/2026 20:31:11] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:31:11] "GET /api/v1/me HTTP/1.1" 200 2092
[22/Nov/2026 20:31:11] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 4909
[22/Nov/2026 20:31:11] "POST /api/v1/gymkhana/memberships/apply HTTP/1.1" 201 227
```

**Club Head · stu00002 · UC-GYM-005, 002, 003, 006, 009, 010**

```
[22/Nov/2026 20:31:12] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:31:12] "GET /api/v1/me HTTP/1.1" 200 2092
[22/Nov/2026 20:31:12] "GET /api/v1/gymkhana/me/clubs HTTP/1.1" 200 3893
[22/Nov/2026 20:31:12] "GET /api/v1/gymkhana/memberships?club=10&status=open HTTP/1.1" 200 294
[22/Nov/2026 20:31:12] "POST /api/v1/gymkhana/memberships/approve HTTP/1.1" 200 71
[22/Nov/2026 20:31:12] "GET /api/v1/gymkhana/venues HTTP/1.1" 200 42
[22/Nov/2026 20:31:12] "POST /api/v1/gymkhana/sessions HTTP/1.1" 201 302
[22/Nov/2026 20:31:12] "POST /api/v1/gymkhana/events HTTP/1.1" 409 207
[22/Nov/2026 20:31:13] "POST /api/v1/gymkhana/polls/create HTTP/1.1" 201 256
[22/Nov/2026 20:31:13] "POST /api/v1/gymkhana/budget-requests/create HTTP/1.1" 201 279
[22/Nov/2026 20:31:13] "POST /api/v1/gymkhana/event-reports/create HTTP/1.1" 201 347
```

Same Club Head, a successful event booking and a successful leadership change (UC-GYM-003,
UC-GYM-008), replayed the same way:

```
[22/Nov/2026 20:51:47] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:51:47] "GET /api/v1/me HTTP/1.1" 200 2092
[22/Nov/2026 20:51:47] "GET /api/v1/gymkhana/me/clubs HTTP/1.1" 200 3893
[22/Nov/2026 20:51:47] "POST /api/v1/gymkhana/events HTTP/1.1" 201 374
[22/Nov/2026 20:51:47] "POST /api/v1/gymkhana/clubs/10/leadership HTTP/1.1" 200 42
```

**Student (voter) and Club Head (results) · stu00004, stu00002 · UC-GYM-007**

```
[22/Nov/2026 20:31:14] "GET /api/v1/gymkhana/bookings HTTP/1.1" 200 1834
[22/Nov/2026 20:31:14] "GET /api/v1/gymkhana/polls HTTP/1.1" 200 1705
[22/Nov/2026 20:31:14] "POST /api/v1/gymkhana/polls/6/votes HTTP/1.1" 201 16
[22/Nov/2026 20:31:14] "GET /api/v1/gymkhana/polls/managed?club=10 HTTP/1.1" 200 365
```

**Club Faculty Councillor · fac00001 · UC-GYM-012**

```
[22/Nov/2026 20:31:15] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:31:15] "GET /api/v1/me HTTP/1.1" 200 581
[22/Nov/2026 20:31:15] "GET /api/v1/gymkhana/event-reports HTTP/1.1" 200 2354
[22/Nov/2026 20:31:16] "GET /api/v1/gymkhana/event-reports/6 HTTP/1.1" 200 372
```

**Plain student · stu00001 · guarded: Student Admin actions refused**

```
[22/Nov/2026 20:31:17] "POST /api/v1/auth/login HTTP/1.1" 200 91
[22/Nov/2026 20:31:17] "GET /api/v1/me HTTP/1.1" 200 2092
[22/Nov/2026 20:31:17] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 4874
[22/Nov/2026 20:31:17] "POST /api/v1/gymkhana/clubs/create HTTP/1.1" 403 166
[22/Nov/2026 20:31:17] "POST /api/v1/gymkhana/clubs/10/approve HTTP/1.1" 403 166
```

**Faculty · fac00001 · guarded: student pages refused**

```
[22/Nov/2026 20:31:18] "GET /api/v1/gymkhana/clubs HTTP/1.1" 403 166
[22/Nov/2026 20:31:18] "POST /api/v1/gymkhana/sessions HTTP/1.1" 403 166
```

**Keyboard-only flow · stu00004 · UC-GYM-004 (the requests it makes)**

```
[22/Nov/2026 20:31:20] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 4916
[22/Nov/2026 20:31:20] "POST /api/v1/gymkhana/memberships/apply HTTP/1.1" 201 226
```

Defects the E2E run found, each fixed with a test that fails without the fix:

- People showed as raw user ids ("4093 / 5974"). The API now returns names from one batched
  directory call (`selectors/people.py`), and the client shows them.
- The person picker searched again with the chosen person's label, got no match, and lost the
  choice. The server log proved the IAM search was correct: `q=stu00003` returned one
  student every time, and no `/people` request was throttled (zero 429s).
- Re-picking the current leader deselected them (`allowDeselect` now off).

The role-switch defect found during this run is outside the module; see section 10.

### Read replay (2026-12-05, `2d20d11`)

One read per row, replayed through a server on 8012 against the working database: sign in,
`PATCH /api/v1/me` to the row's role with the `X-CSRF-Token`, then the read. No other write.
Every status matches the line pasted above; sizes differ because the database now holds the
e2e runs' data.

```
[05/Dec/2026 13:55:58] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 9239         Student Admin, stf00063
[05/Dec/2026 13:56:11] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 9341         applicant, stu00004
[05/Dec/2026 13:56:25] "GET /api/v1/gymkhana/me/clubs HTTP/1.1" 200 4863      Club Head, stu00002
[05/Dec/2026 13:56:40] "GET /api/v1/gymkhana/polls HTTP/1.1" 200 3990         voter, stu00004
[05/Dec/2026 13:56:53] "GET /api/v1/gymkhana/event-reports HTTP/1.1" 200 5081 councillor, fac00001
[05/Dec/2026 13:57:07] "GET /api/v1/gymkhana/clubs HTTP/1.1" 200 9239         plain student, stu00001
[05/Dec/2026 13:57:21] "GET /api/v1/gymkhana/clubs HTTP/1.1" 403 166          faculty, fac00001
```

## 9. Scheduled task run by hand

```
$ gymkhana_deliver_notifications          (one row queued for a recipient with no address)
expanded=0 sent=0 failed=1 deferred=0
$ gymkhana_deliver_notifications
expanded=0 sent=0 failed=0 deferred=1
row: manual-check-1 | pending | attempts=1 | No email address on record for this recipient.
```

The second run deferred the row under backoff instead of re-sending it. A real delivery to a
dump account needs the IAM running, and is part of the walkthrough not yet run.

## 10. Known gaps accepted

| Spec id | Gap | Reason | Approval |
|---|---|---|---|
| UC-GYM-002/003 (H7) | No booking cancellation | Not in the baseline | Student 2, 2026-11-22 (blueprint quote) |
| H1 | Real post holding `Student Admin` unknown | Academic office's decision | Student 2, 2026-11-22 |

### Known platform issue (shared code, not this module)

**Role switch replies with the previous role.** `fusion_auth/views.py::MeView.patch` changes
the role at the IAM, then answers with `self.get(request)`, whose principal was resolved
before the change. The switch does take effect; the reply is one step behind, so the role
picker shows the role just left until the next `GET /me` (a reload fixes it). Reproduced over
HTTP on 2026-11-22: `PATCH` to `student` replied `ug_student`, and a `GET` straight after said
`student`; switching back behaved the same way in reverse. It affects every module, Placement
included. Per the session owner's instruction (2026-11-22), `fusion_auth/views.py` is not
changed here; it is for the platform's owner. Gymkhana does not depend on it: its server reads
permissions and club data only. The E2E accounts avoid it because each account's stored role
already equals the role its spec acts as, so no switch is needed.

## 11. Approvals

> "I approve the Gymkhana blueprint (docs/18-gymkhana/gymkhana-blueprint.md) including R1–R10,
> R9 (directory contracts change) and H1–H9 defaults. — Saroj Aman, 22 Nov 2026"
> (written, WhatsApp, 2026-11-22). Covers the blueprint, R1–R10, the `modules/directory/contracts.py`
> change and H1–H9.

Shared-file changes made under Step 4.0's pre-approval: `config/settings/base.py`,
`config/urls.py`, `config/celery.py`, `.importlinter`, `client/src/app/registry.ts`,
`client/e2e/accounts.ts` (four entries), `ops/docs/gymkhana_reference.py`, and the regenerated
`openapi/fusion-integrated.v1.yaml`, `registry/permissions.json` and
`docs/02-iam/permission-catalog.generated.md`.

Approver answers to round 2's questions, agreed by Student 2 and Student 1 on 2026-11-22:

- Q1: poll expiry has no upper limit; the spec sets none, so none is invented.
- Q2: The reviewer's home folder holds only tool caches and plugin files; no instruction file
  exists.

Rulings on round 3, agreed by Student 1 and Student 2 on 2026-11-22:

- R3-01: the Q2 answer is reworded so it names no tool (above). The AI-name grep prints
  nothing.
- R3-04: an event report's `event_at` may not be earlier than the club's creation date.
  Enforced by `rules.check_event_after_club`, with a message giving the earliest date to
  enter; tested in `test_domain.py` and `test_journeys.py`.

Rulings on round 4, agreed by Student 1 and Student 2 on 2026-12-03 (written, WhatsApp):

- R4-05 (WF design ids): the WF design frozen in `f7b9608` (attempt 3) is kept. Prompt A for
  WF was run seven times in fresh sessions; no run produced only spec ids, because every
  Problem-Statement-cited case tests a function that `Workflows.md` lists under "Workflow
  Exclusions", and the prompt may not be changed. In the frozen file, WF-GYM-01/02/03 are read
  as BW-GYM-01/02/03; the cases citing BR-GYM ids and the Problem Statement are kept unchanged
  and judged against the cited sentence. The full ruling is under "Design notes" in
  `spec-tests/triage.md`.
- R4-01 to R4-04 (spec test failures and skips): all nine `triage.md` rows were agreed with
  no implementation defect. Six are test-implementation and one setup (the status taken from
  `api-conventions.md` where the design names none). The UC-GYM-001 storage-failure skip is
  covered by `test_concurrency.py::test_same_name_clubs_at_once_yield_one`. The BR-GYM-014
  "inactive poll" skip is a spec ambiguity, read as "active means unexpired".

Departures from the blueprint, confirmed by Student 2:

> "I confirm departures 1–3. — Saroj Aman, 22 Nov 2026" (written, WhatsApp, 2026-11-22)

1. **People picker** uses the IAM's `search_users` through `get_client()`, the way Placement's
   `services/facts.py` does, instead of `directory.search`. `directory.search` reads only the
   local projection, which on this fixture holds almost no students.
2. **"Active" is not checked** for leaders, councillors or the student in charge.
   `directory.get_users` carries no `is_active` field, so only kind is checked. Adding it is
   another change to `modules/directory`, which has not been approved.
3. **Poll target groups** are checked for shape only (batch year 2000–2100, branch ≤ 40
   characters), not against the IAM's list of batches.

## 12. Review scorecards

Round 1, reviewing commit `e52b101`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 10 | 10 | 7 (R1-01, major) | 10 | 10 | 9 (R1-02, minor) |

Verdict: not yet, 2 open findings. The review ran in auto mode, and it skipped its hands-on
probes after it was asked to be quick.

Findings and what was done:

- R1-01 (dimension 6, major): walkthrough rows had no server log lines. Each row in section 8
  now carries the real `runserver` lines for its requests.
- R1-02 (dimension 9, minor): two header lines matched the AI-name grep. Reworded in
  `modules/gymkhana/migrations/0001_initial.py` and in the reference generator (and so in
  `gymkhana-reference.md`); the grep now prints nothing.

Every gate re-run afterwards: `make check` exit 0 (698 passed), `make check-client` exit 0
(82 passed), coverage 99.89% and 100%, reference 77 ids, deploy check clean.

Round 2, reviewing commit `8f68bb2`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 7 (R2-02..04) | 10 | 10 | 7 (R2-01) | 10 | 9 (R2-05) | 10 |

Verdict: not yet, 5 findings. Fixes:

- R2-01: the Club Head row in section 8 now has a 201 event booking and a 200 leadership change.
- R2-02: a report outside one's scope (or missing) answers 404 `report_not_found`, "No such
  event report among the clubs you lead or review. Open one from the report list instead."
  Tested.
- R2-03: a bad batch year now says "Enter a year from 2000 to 2100, such as 2023." Tested.
- R2-04: `_book` is 29 lines, split into `_check_slot`, `_event_faculty` and `_reserve`, still
  one transaction.
- R2-05: the blueprint's endpoint table now names `clubs/create`, `memberships/apply`,
  `polls/create`, `budget-requests/create` and `event-reports/create`, matching `api/urls.py`.

Round 3, reviewing commit `518bfb6`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 9 | 8 | 7 | 10 | 6 | 9 | 6 | 3 |

Verdict: not yet, 10 findings.

Fixes for round 3, at the working tree after `f52590b` (R3-01 and R3-04 were fixed in `6d303c1`):

- R3-02: `journeys.spec.ts` now books an event at 12:00–13:00 after the refused overlap,
  expects 201, and finds the event's row in the schedule. The run also showed the event
  report step had gone stale with R3-04 (it was dated before its club); it is now dated today.
- R3-03: sections 1, 2 and 3 and the `make e2e` result re-measured on 2026-11-28 after these
  fixes.
- R3-05: every message listed names the next step, for example "No such club among the
  clubs you lead. Choose one of your clubs from My Clubs." and "That branch name is too long.
  Enter at most 40 characters."
- R3-06: one helper, `services/inputs.py::required_text`, and one `NOT_LED` message, used by
  all six services.
- R3-07: `gym_audit_object_idx` and `gym_outbox_recipient_idx` are dropped from the models and
  from `0001_initial`; `gym_outbox_pending_idx` stays, for the drain's
  `status="pending" … order_by("created_at")`.
- R3-08: the serializers publish `category`, `status`, `kind`, `outcome`, `my_membership`,
  `Person.kind` and the budget `status` as enums, each named after its own component, so no
  shared `ENUM_NAME_OVERRIDES` is needed. The claim that the schema then matched `api/types.ts`
  was not checked field by field, and round 4 found it wrong (R4-06).
- R3-09: each poll card is an `article` named by its title; the spec finds it by role and name.
- R3-10: the blueprint's BR-GYM-001 row, needs table and model table describe departures 1
  and 2 and the dropped indexes.

Fresh install re-run on 2026-11-28 because the migration changed: `0001_initial` unapplied and
reapplied OK; readiness refused with the venue-list message until `seed_gymkhana_venues`, then
`gymkhana is ready.`; the database dropped (count 0). Deploy check with CI's environment:
`System check identified no issues (2 silenced).`

Round 4, reviewing commit `2f181f7`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 10 | 0 | 10 | 7 | 10 | 10 |

Verdict: not yet, 6 findings. R4-01 to R4-05 are in the spec tests and `triage.md`, which are
Student 2's (the 7 failures that keep `make check` red, 9 open triage rows, 2 skipped tests,
and the WF design's source ids); they were handed to Student 2 with Student 1's evidence for
each row. Fixed by Student 1:

- R4-06: every `SerializerMethodField` that returned a plain `dict` or `list[dict]` now names
  its shape for the schema: `leaders` (`GymkhanaClubLeaders`), `leader_names`
  (`GymkhanaClubLeaderNames`), poll `choices` (`GymkhanaChoiceOut`) and managed-poll
  `targets` (`GymkhanaTargetOut`, `discipline` required). `api/types.ts` adds `LeaderNames`,
  `LeadersOut` (both fields required, returned by `useChangeLeadership`) and `TargetInput`
  (`discipline` optional, for `PollInput`). Checked by a script that compares every interface
  in `types.ts` with its schema component on names, optional fields, enums and nulls:
  0 mismatches. The same script run against `2f181f7` reports the `Leaders` mismatch.
- Round 4's question 2: the two per-application approval outcomes now say what to do next
  ("… Refresh the membership requests and choose again." and "… already approved, so nothing
  more is needed.").

Gates after these fixes (2026-11-28): `make check` exits 2 on the same 7 spec failures only,
with every earlier step passing; `make check-client` 82 passed; coverage 99.89%
(`TOTAL 1652 1 234 1`) and domain 100%; spec suites unchanged (FR 34/0/0, UC 28/1/1,
BR 42/3/1, WF 24/3/0); reference script 77 ids; AI-name grep prints nothing.
`make e2e`: the first run had 1 failure ("approves the application": the click on the My Clubs
link never navigated, with no `me/clubs` request in the server log, and the page stayed on the
welcome screen) and 6 tests that did not run after it; the next run, with fresh servers, gave
25 passed (25.7s), with 0 responses of 5xx. Both runs are reported; the first is treated as a
flake, not fixed.

Round Q1 (Student 2's first review, 2026-12-03 to 2026-12-04), reviewing commit `2d20d11`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 7 | 7 | 7 | 10 | 7 | 10 |

Verdict: not yet, 4 Major findings. PostgreSQL, the IAM and `make dev` were not running in the
review's environment, so it could not run the database-backed gates. Every finding asked for
current measurements; no module code changed.

- RQ1-01 (security probes not verifiable): run on 2026-12-05 with every service up. Live HTTP
  probes are in section 6, the fresh install and its CSRF refusal in section 7.
- RQ1-02 (backend tests, coverage and spec suites not verifiable): re-run on 2026-12-05 at
  `2d20d11`. `make check` exit 0 (864 passed, 0 failed, 0 skipped), coverage 99.89% and 100%,
  spec suites FR 34, UC 29, BR 45, WF 27 all passing (sections 1 and 2).
- RQ1-03 (`make e2e` not verifiable): 25 passed on 2026-12-05 at `2d20d11`, 0 responses of 5xx
  (section 1), and every walkthrough row's read replayed with a matching status (section 8).
- RQ1-04 (report dates and spec results stale): the opening paragraph and sections 1, 2, 3, 6,
  7 and 8 now name the date and commit each measurement covers, and section 1 shows the spec
  suites passing.

Round 5, reviewing commit `20d3bdf`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 9 | 10 | 10 | 10 | 10 | 7 | 10 | 10 | 10 |

Verdict: not yet, 2 findings. R5-02 (the WF design tests cite `WF-GYM-01/02/03`, which the spec
does not contain; its ids are `BW-GYM-01/02/03`) is in the spec tests, which are Student 2's,
and was handed to Student 2. Fixed by Student 1:

- R5-01 (`make e2e` intermittent; the same failure as round 4's first run): the cause is a race,
  not a flake. `AuthProvider.switchRole` ends in `navigate("/")` once its `PATCH /me` resolves,
  while `actAs` moves on as soon as it sees that response, so the sidebar click could land first
  and be sent back to the welcome screen. `open()` in `journeys.spec.ts` now clicks inside
  `expect(...).toPass()` until the screen's heading stays. A second cause found while repeating
  the runs: the booking test picked a random day 30–329 days ahead, but the dev database keeps
  every run's bookings (24 days already held a 10:00 booking at LHTC 101, about a 7% clash
  each run), so it got 409 on its first booking. It now moves to the next day when the first
  booking is refused. That path was forced once by pinning the start to a held day: one 409,
  then 25 passed.

Gates after these fixes (2026-12-05, `20d3bdf` plus the `journeys.spec.ts` change): `make check`
exit 0 (864 passed, 0 failed, 0 skipped); `make check-client` 82 passed; coverage 99.89%
(`TOTAL 1652 1 234 1`) and domain 100%; deploy check `no issues (2 silenced)`; spec suites
FR 34, UC 29, BR 45, WF 27, all passing; reference script 77 ids; AI-name and skip greps print
nothing. `make e2e`, each run on the same servers: before the day fix, 5 runs gave 4 × 25 passed
and 1 clash (409); after it, 5 runs gave 3 × 25 passed and 2 failures that were 429s from
`gymkhana_write` (60/hour per user), because ten back-to-back runs as one Club Head exceed it.
That is the limit working, not a flake. With fresh servers, the forced run and 3 more runs gave
4 × 25 passed, with 0 responses of 5xx or 429. More than about four full runs an hour as the
same accounts will meet the limit again.

Round 6, reviewing commit `ee58918`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |

Verdict: 10/10 in all nine dimensions, no findings.

Round Q2 (Student 2's second review, 2026-12-06), reviewing commit `ff532d0`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 8 | 10 | 10 | 10 | 10 | 7 | 10 |

Verdict: not yet, 3 findings, all Student 1's. Fixed:

- RQ2-01 and RQ2-02 (two comments in `journeys.spec.ts` spanned two lines): each is one line
  now. Every comment and docstring in the module's own files was checked the same way; no
  other one spans more than a line.
- RQ2-03 (the review measured 99.79% with `services/memberships.py:51-52` missed; this report
  said 99.89%): both numbers were real. Those lines only ran when the threaded race test's
  applications collided, which depends on timing. `test_concurrency.py` now has a test that
  makes the duplicate check miss the earlier row, so the unique constraint refuses it on every
  run (it covers lines 51-52 on its own). Three module coverage runs in a row then gave the same
  `TOTAL 1652 1 234 1`, 99.89% (section 2).

Gates after these fixes (2026-12-06): `make check` exit 0 (865 passed, 0 failed, 0 skipped);
`make check-client` 82 passed; coverage 99.89% and 100%; deploy check clean; spec suites
FR 34, UC 29, BR 45, WF 27, all passing; reference script 77 ids; the greps print nothing;
`make e2e` 25 passed with 0 responses of 5xx.

The review's question on the Problem Statement's "v1.0" header (the other spec files say
v1.1) is about the spec set, which neither student edits; the set is used as given.

Round Q3 (Student 2's third review, 2026-12-06), reviewing commit `db15260`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 10 | 7 | 10 | 10 | 10 | 10 |

Verdict: not yet, 1 finding. RQ3-01 (`WF_DESIGN.json` still wrote `WF-GYM-01/02/03` for the
spec's `BW-GYM-01/02/03`) was Student 2's; fixed in `3b2fa64`, recorded in `triage.md`.

Round Q4 (Student 2's fourth review, 2026-12-06), reviewing commit `3b2fa64`:

| Spec | Arch | Code | Security | Backend tests | E2E | Frontend | Ops | Hygiene |
|---|---|---|---|---|---|---|---|---|
| 10 | 10 | 10 | 10 | 10 | 10 | 10 | 7 | 10 |

Verdict: not yet, 1 finding. RQ4-01: this report had no Q3 scorecard. The Q3 and Q4 scorecards
are above now. Every gate on `3b2fa64` passed in that review and again in Student 1's own run
(2026-12-06): `make check` 865 passed, `make check-client` 82 passed, coverage 99.89% and
100%, spec suites FR 34, UC 29, BR 45, WF 27, `make e2e` 25 passed; this change is to this
report only.
