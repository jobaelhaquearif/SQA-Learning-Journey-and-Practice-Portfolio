# ProtoShop Form Practice — QA Management & Functional Testing

**Application:** QA Practice Lab — ProtoShop Form Practice  
**URL:** https://www.qapracticelabs.com/protoshop  
**Testing approach:** Manual, black-box, SRS-driven testing  
**Management tools:** Jira  
**Test environment in submitted report:** Windows 11, Chrome and Microsoft Edge; mobile viewport checks via Chrome DevTools  
**Execution period:** 20–22 December 2026

## Project Overview

This project validates the ProtoShop Form Practice page against the QA Practice Lab Public Practice Module SRS dated 15 December 2026. The test scope covers 10 functional requirements (FR-01 to FR-10), validation rules V-01 to V-08 and six non-functional requirements (NFR-01 to NFR-06).

The Shop product grid, cart, checkout, other practice modules, APIs and chaos mode were explicitly out of scope.

## Execution Snapshot

| Metric | Submitted result |
|---|---:|
| Functional test cases | 42 |
| Non-functional test cases | 6 |
| Total executed | 48 |
| Passed | 31 |
| Failed | 17 |
| Pass rate | 64.58% |
| Defects documented | 16 |

These are historical results from the submitted execution report, not a fresh rerun performed during portfolio curation.

## Requirements Coverage

| Requirement | Coverage |
|---|---|
| FR-01 | Page access and visibility |
| FR-02 | Name field validation |
| FR-03 | Email field validation |
| FR-04 | Password validation and masking |
| FR-05 | Optional checkbox behaviour |
| FR-06 | Gender selection |
| FR-07 | Employment status and disabled option |
| FR-08 | Date-of-birth validation and boundaries |
| FR-09 | Form submission and result messages |
| FR-10 | Two-way data binding |
| NFR-01–NFR-06 | Performance, usability, accessibility, compatibility, security and testability |

## Jira Structure

- Epic: `PQT-1` — ProtoShop Form Practice Page, QA Testing
- Stories: `PQT-2` through `PQT-11` — one story per functional requirement
- Test cases: 48 cases linked to the Epic and relevant requirement
- Defect tracking: Epic `SCRUM-5`, with 16 defects `SCRUM-6` through `SCRUM-21`

## Key Quality Findings

The submitted report identifies validation gaps affecting Name, Email, Password, Date of Birth and form submission, plus default-state and testability issues. The defects include:

- Missing Student default for Employment Status
- Name character and maximum-length validation gaps
- Email format and maximum-length validation gaps
- Password length, composition and required-field validation gaps
- Date-of-birth future-date, minimum-age and lower-bound validation gaps
- Invalid and empty form submission behaviour
- Missing DOM id/name attributes for selected controls

## Evidence

Three source screenshots were supplied for the FR-01 area:

1. Form page access without login
2. Required-field validation messages
3. Home and Shop navigation visibility

The complete report contains an evidence register (EV-01 to EV-20). Only the three standalone screenshots supplied for this curation pass are identified here; the remaining evidence is not claimed as separately uploaded.

## Portfolio Notes

- The original SRS and report contain personal student-identification details; they are not copied into this public folder.
- Jira links and workspace screenshots should be reviewed for access/privacy before publication.
- The report records 16 defects. Their status must be checked in Jira before claiming any fix or closure.
- The instructor clarification on negative-test coverage applies: do not require a negative case in every story; the assignment-wide expectation is 3–4 negative cases across the assignment.

---
Maintained by **MD Jobael Haque** as part of an AI-Driven SQA portfolio.
