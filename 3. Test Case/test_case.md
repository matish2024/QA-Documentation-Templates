# Test Case

## What is this document?

- It outlines individual test scenarios, inputs, expected outcomes, and execution steps.

## When do you prepare it for an Agile project?

- It is developed as part of the sprint planning before the actual testing begins. But in some projects, the test cases are created alongside development.

## What is the purpose of this document?

- It provides detailed instructions for testers to execute during the testing phase.

## Template columns

| Column | What to enter |
| --- | --- |
| Module/Feature | The feature under test |
| Case ID | A unique ID, e.g. TC_01 |
| Description | What the test case verifies |
| Pre-Condition | What must be true before the first step |
| Steps | Numbered actions for the tester to follow |
| Test Data | The input values, numbered if there is more than one set |
| Expected Outcome | The result that means the test passed |
| Actual Outcome | What happened when the test was run |
| Status | Current status (see below) |
| TC Written Sprint | The sprint the test case was written in |
| Executed Sprint | The sprint the test case was last run in |
| Type | The kind of test, e.g. Positive, Negative, UI |
| Remarks | Defect ID, reason for blocking or deferring, or other notes |

## Statuses

| Status | Meaning | Counts as executed? |
| --- | --- | --- |
| Pass | The actual outcome matched the expected outcome | Yes |
| Fail | The actual outcome did not match the expected outcome | Yes |
| In Progress | Execution has started but is not finished | No |
| Not Tested | Execution has not started | No |
| Blocked | Cannot be run until something else is resolved | No |
| Deferred | Postponed to a later sprint or release | No |
