# Requirements Traceability Matrix (RTM)

## What is this document?

- It links each requirement to the test cases that verify it and to any defects found.

## When do you prepare it for an Agile project?

- It is started when the user stories and acceptance criteria are agreed, and updated in every sprint until release.

## What is the purpose of this document?

- It shows which requirements are tested, which are failing, and which have no test cases.
- It also shows which test cases to review when a requirement changes.

## Template sheets

| Sheet | What it contains |
| --- | --- |
| Requirements | One row per requirement. Test counts and coverage status are calculated. |
| Trace Links | One row for each link between a requirement and a test case, with the test status and any defect. |
| Summary | Coverage figures for the project. Everything is calculated. |
| How to Use | Steps for filling in the template. |

If one test case covers two requirements, add two rows to Trace Links.

## Coverage statuses

| Status | Meaning |
| --- | --- |
| No test cases | Nothing is linked to the requirement yet |
| Not executed | Test cases are linked but none has passed or failed yet |
| Partly executed | Some linked test cases have passed and the others have not been executed |
| Failing | At least one linked test case failed |
| Passed | Every linked test case passed |
| Out of scope | The requirement is marked as not in scope |
