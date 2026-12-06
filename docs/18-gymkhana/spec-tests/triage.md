# Spec tests: gymkhana

Student 1 (git author name): revankumarz
Student 2 (git author name): Saroj Aman
Design commit (hash and subject): f7b9608 Freeze spec test designs (FR, UC, BR, WF), written from the spec only
Baseline commit (hash and subject): the commit that adds this file, "Spec tests (FR, UC, BR, WF) and triage with baseline results"
Student 1's commit the baseline ran on (hash): 6d303c1 (not a 10/10 commit: review rounds 1-3 ended "not yet"; stopped for the deadline)

## Design notes
- WF: Prompt A ran seven times in fresh sessions and every attempt failed the source_id check (1 and 6 empty; 2 and 4 cited Problem Statement sections; 5 cited the Problem Statement in 15 of 31 cases; 7, run with high reasoning effort, in 16 of 35; 3 wrote WF-GYM-0x for the spec's BW-GYM-0x). Attempt 3 was frozen unchanged in f7b9608.
- Ruling on R4-05, agreed by Student 1 and Student 2 on 2026-12-03: the WF design frozen in f7b9608 (attempt 3) is accepted as the WF design, although it fails the source_id check. Every Problem-Statement-cited case in attempts 2, 4, 5 and 7 tests a function that Workflows.md lists under "Workflow Exclusions" (bookings, leadership change, budget requests, event reports); the prompt's "use the Problem Statement" and "do not omit an explicit test obligation" lead the model to cover them, and they have no workflow id, so a further re-run is not expected to pass without changing the prompt or its inputs, which the rules do not allow. In the frozen file, WF-GYM-01/02/03 (6 cases) are read as BW-GYM-01/02/03; the 11 cases citing BR-GYM ids and the 10 citing the Problem Statement are kept as frozen and judged against the cited rule or sentence. — T Revan Kumar (Student 1), 2026-12-03; Saroj Aman (Student 2), 2026-12-03
- Round 5, R5-02: the test citations now use the spec's BW-GYM-01/02/03 ids.
- Q3, RQ3-01: WF_DESIGN.json source_ids now use the spec's BW-GYM-01/02/03 ids (6 cases); no other field changed, so the tests already match.
- Q4 results ran on commit: RQ3 fix (this commit).

## Results
| Run | Strategy | Cases | Passed | Failed | Skipped | Line % | Branch % |
|-----|----------|-------|--------|--------|---------|--------|----------|
| baseline | FR | 34 | 34 | 0 | 0 | 79.8 | 45.9 |
| baseline | UC | 30 | 28 | 1 | 1 | 78.9 | 44.2 |
| baseline | BR | 46 | 42 | 3 | 1 | 77.8 | 45.5 |
| baseline | WF | 27 | 24 | 3 | 0 | 77.1 | 43.0 |
| Q1 | FR | 34 | 34 | 0 | 0 | 80.3 | 45.7 |
| Q1 | UC | 29 | 29 | 0 | 0 | 79.5 | 44.4 |
| Q1 | BR | 45 | 45 | 0 | 0 | 78.2 | 45.3 |
| Q1 | WF | 27 | 27 | 0 | 0 | 77.7 | 43.2 |
| Q2 | FR | 34 | 34 | 0 | 0 | 80.3 | 45.7 |
| Q2 | UC | 29 | 29 | 0 | 0 | 79.5 | 44.4 |
| Q2 | BR | 45 | 45 | 0 | 0 | 78.2 | 45.3 |
| Q2 | WF | 27 | 27 | 0 | 0 | 77.7 | 43.2 |
| Q3 | FR | 34 | 34 | 0 | 0 | 80.3 | 45.7 |
| Q3 | UC | 29 | 29 | 0 | 0 | 79.5 | 44.4 |
| Q3 | BR | 45 | 45 | 0 | 0 | 78.2 | 45.3 |
| Q3 | WF | 27 | 27 | 0 | 0 | 77.7 | 43.2 |
| Q4 | FR | 34 | 34 | 0 | 0 | 80.3 | 45.7 |
| Q4 | UC | 29 | 29 | 0 | 0 | 79.5 | 44.4 |
| Q4 | BR | 45 | 45 | 0 | 0 | 78.2 | 45.3 |
| Q4 | WF | 27 | 27 | 0 | 0 | 77.7 | 43.2 |

## Failures and skips
| Test id | Source id | Strategies | Category | Evidence | Outcome (fixing commit, covering test, or agreed reading with the spec sentence) |
|---------|-----------|------------|----------|----------|-----------------------------------------------------------------------------------|
| TC-UC-GYM-009-EXC | UC-GYM-009 Exception Flows | UC | Test-implementation | The request omitted `description`, a required field, so it was refused (400) before the amount was checked. Design: "rejected and is not stored"; it names no status. | Test sends a complete request with only the negative amount (and, separately, only the missing file) invalid; asserts refused (422, validation, api-conventions) and nothing stored. Fixing commit: d236cd1 |
| GYM-024 | budget path | WF | Test-implementation | Same as TC-UC-GYM-009-EXC (missing `description`). | Same fix: complete request, negative amount only; refused (422), nothing stored. Fixing commit: d236cd1 |
| GYM-025 | budget path | WF | Test-implementation | Same as TC-UC-GYM-009-EXC (missing `description`). | Same fix: complete request, no file only; refused (422), nothing stored. Fixing commit: d236cd1 |
| BR-GYM-007-02 | BR-GYM-007 condition-false | BR | Test-implementation | Refused with 404, nothing stored. The design says "not permitted" and names no status; an open club is not visible to a student, and api-conventions gives 404 for "exists but is outside your visibility". | Assert refused (404) and no membership stored. Fixing commit: d236cd1 |
| BR-GYM-010-03 | BR-GYM-010 condition-false | BR | Test-implementation | Refused with 404, leaders unchanged. The design says "not authorized" and names no status; api-conventions: 403 is "never used for 'not found but you also lack access'", so a club outside one's lead scope gives 404. | Assert refused (404) and leaders unchanged. Fixing commit: d236cd1 |
| BR-GYM-014-03 | BR-GYM-014 condition-false | BR | Environment / setup | Setup created an already-expired poll through the API, which refuses it (422 expiry_in_past), so the vote step never ran. | Create a valid poll, then expire it in the database; assert the vote is refused (409, poll closed: state conflict) and no vote stored. Fixing commit: d236cd1 |
| GYM-014 | BW-GYM-02 transition 2 | WF | Test-implementation | The vote is recorded (201); the test read `response["id"]`, but the API returns `choice_id`. | Find the vote by poll and student; assert it is recorded. Expected result unchanged. Fixing commit: d236cd1 |
| UC storage-failure case (deleted) | UC-GYM-001 Exception Flows | UC | Covered by another test | Spec: "If required data cannot be stored, the club is not created and the system reports failure." A real storage outage cannot be caused without mocking the behaviour under test. | Covering test: modules/gymkhana/tests/test_concurrency.py::test_same_name_clubs_at_once_yield_one (two real concurrent creates; the database refuses the second; exactly one club exists; the refusal is reported, 409). Skipped test deleted in d236cd1; the frozen design keeps the case. |
| BR inactive-poll case (deleted) | BR-GYM-014 | BR | Specification ambiguity | BR-GYM-014: "A student may participate only in an active, unexpired poll". No document defines a way to deactivate a poll, so "inactive" has no state of its own. | Agreed reading (2026-12-03): "active" means unexpired. Covered by modules/gymkhana/tests/test_journeys.py::test_uc_gym_007_exception_flow_expired_poll_takes_no_vote and BR-GYM-014-03. Skipped test deleted in d236cd1; the frozen design keeps the case. |

A rebase gives every commit a new hash. After one, update every hash in this file.
