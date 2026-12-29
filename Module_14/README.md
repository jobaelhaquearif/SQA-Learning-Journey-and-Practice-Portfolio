# QA Management — Jira + Trello

**Assignment:** OSTAD AI-Driven SQA — Assignment 02, Module 14  
**Project type:** Manual QA Management / Test Management  
**Tools:** Jira, Trello, Google Chrome  
**Practice application:** QA Practice Lab

## Project Overview

This project demonstrates an end-to-end QA management workflow using Jira for requirements, story and defect tracking, and Trello for test case organization, execution status and evidence management.

The work covers five Jira stories under a common Epic:

- Registration
- Login / Logout
- Practice Form
- Alerts & Frames
- Web Tables

## Execution Snapshot

| Metric | Result |
|---|---:|
| Total test cases | 27 |
| Passed | 25 |
| Failed | 2 |
| Blocked | 0 |
| Retest | 0 |
| Pass rate | 92.6% |

The test set includes positive, negative, boundary, validation and regression coverage. Test-type categories overlap, so their counts are not additive.

## Screenshot Evidence

The complete screenshot index is available in the [Evidence folder](./Evidence/README.md), including Jira/Trello management views and execution evidence for Registration, Login/Logout, Practice Form, Web Tables, and Alerts & Frames.

## Defect Management

| Bug ID | Summary | Severity / Priority | Status in submitted report |
|---|---|---|---|
| QPL-13 | Accept confirmation alert does not display confirmation outcome | Medium / Medium | To Do |
| QPL-14 | Dismiss confirmation alert does not display cancellation outcome | Medium / Medium | To Do |

Both defects are associated with the Alerts & Frames story. The report recommends **NO-GO for unconditional sign-off** until the defects are fixed and the two failed test cases are successfully retested.

## QA Management Activities Demonstrated

- Jira Epic and Story organization
- Test case planning and execution tracking in Trello
- Requirement-to-test traceability
- Positive, negative, boundary, validation and regression test design
- Defect identification, documentation and prioritization
- Evidence mapping to individual test cases
- Execution metrics and pass-rate calculation
- Risk, gap and release-readiness assessment

## Important Notes & Scope

- The submitted report records execution on Google Chrome / Windows 11 only; cross-browser testing was out of scope for this assignment.
- The 30-day automatic account-removal requirement was documented but not executed.
- TC-QPL-4-03 was executed on the Signup form because the Practice Form has no required field; this is disclosed in the report.
- The two failed cases remain open in the submitted report; this page does not imply that they have since been fixed or retested.
- Evidence screenshots are referenced from the corresponding Jira and Trello records. Do not publish private workspace URLs, credentials, personal identifiers, or confidential information.

## Deliverable

The portfolio summary is based on the submitted QA Management report. The original report contains personal student-identification information and workspace screenshots, so it has not been copied into this public repository. A sanitized report can be added separately after final visual review.

---

Maintained by **MD Jobael Haque** as part of an AI-Driven SQA learning and portfolio programme.
