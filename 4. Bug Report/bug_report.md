# Bug Report

## What is this document?

- It describes one defect in enough detail for someone else to reproduce, fix, and retest it.

## When do you prepare it for an Agile project?

- It is prepared as soon as a defect is found and confirmed, at any point in the sprint.

## What is the purpose of this document?

- It gives developers what they need to fix the defect, and gives the team what it needs to prioritize it.

## Tips

- Report one defect per bug report.
- Search for an existing report before creating a new one.
- Write a title that says what goes wrong and where, e.g. "Login: error message reveals that a username exists".
- Reproduce the defect again using only the steps you wrote.
- Remove passwords, tokens, and personal data from screenshots and logs.

If your team uses Jira or a similar tool, use this template as a guide to the fields each ticket needs.

## Severity and priority

Severity is the impact of the defect on the system. Priority is how soon it should be fixed. They can differ: a spelling mistake in the company name on the home page is low severity but can be high priority.

| Severity | Meaning |
| --- | --- |
| Critical | The system or a core feature is unusable, or data is lost, and there is no workaround |
| High | A major feature does not work and the workaround is difficult |
| Medium | A feature works incorrectly but there is a reasonable workaround |
| Low | A minor or cosmetic issue |

| Priority | Meaning |
| --- | --- |
| High | Fix in the current sprint, before other work |
| Medium | Fix in the current or next sprint |
| Low | Fix when time allows |

## Statuses

| Status | Meaning |
| --- | --- |
| New | Reported but not yet being worked on |
| In Progress | A developer is working on the fix |
| Ready for Retest | The fix is deployed to the test environment |
| Closed | The fix was retested and works, or the team decided not to fix it and recorded why |

A defect that fails retesting is reopened and goes back to In Progress.
