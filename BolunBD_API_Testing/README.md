# BolunBD — Postman API & Web Security Testing

**Application:** Bolun (বলুন) — https://www.bolunbd.com  
**Test type:** Black-box HTTP/API-level QA  
**Primary tool:** Postman  
**Supporting tool:** Chrome DevTools  
**Test environment in submitted report:** Public production site; read-only testing with explicitly scoped negative requests  
**Report date:** 30 September 2026

## Project Overview

This instructor-assigned exercise evaluates public page availability, routing, HTTP error handling, security/privacy response headers and data-integrity claims. Chrome DevTools was used where a static HTTP response could not establish runtime behaviour.

The scope deliberately excluded load/stress testing, moderator-login brute forcing, bypassing or replaying Cloudflare Turnstile, and submission of a real-looking harassment report.

## Execution Snapshot

| Metric | Submitted result |
|---|---:|
| Test cases designed | 29 |
| Test cases executed and scored | 28 |
| Passed | 23 |
| Failed | 5 |
| Pass rate | 82.1% |
| Defects raised | 5 |
| Excluded | TC29 — fake-token test |

All five failed cases concerned security/privacy response headers (TC18–TC22). The report also records two QA process observations.

## Test Areas

| Area | Coverage | Cases |
|---|---|---|
| A | Availability and routing | TC01–TC10 |
| B | Redirects and error handling | TC11–TC16 |
| C | Security and privacy headers | TC17–TC23 |
| D | Data integrity and published claims | TC24–TC27 |
| E | Negative report API checks | TC28; TC29 excluded |

## Defect Register

| Defect | Linked test | Severity | Finding |
|---|---|---|---|
| DEF-01 | TC18 | Medium | X-Content-Type-Options header missing |
| DEF-02 | TC19 | High | Clickjacking protection missing on the report page |
| DEF-03 | TC20 | Medium | Content-Security-Policy header missing |
| DEF-04 | TC21 | Medium–High | Referrer-Policy header missing |
| DEF-05 | TC22 | Low | X-Powered-By discloses technology stack |

These findings reflect the captured test session on 30 September 2026. They are not assertions about the site's current production configuration.

## QA Considerations

- TC29 was excluded because the fake-token probe would not safely establish real Turnstile verification behaviour.
- TC28 confirmed that a direct POST without the required verification context was rejected with HTTP 405; the real report-submission path was not bypassed.
- Static HTML inspection alone does not rule out client-side analytics or network beacons; the report explicitly qualifies this limitation.
- Dynamic homepage and institution data should be rechecked close to any later submission.
- No real harassment report was submitted.

## Evidence Handling

A 68-image Postman evidence archive was supplied. One exact duplicate image was detected in the archive. The raw screenshots are **not published in this folder yet** because Postman screenshots can expose request headers, tokens, environment values or other sensitive data. Review and redact each image before adding it to a public repository.

## Portfolio Notes

The original DOCX contains personal identifying information and detailed live-site observations. This summary intentionally omits personal identifiers and should be treated as a portfolio synopsis, not a replacement for the instructor submission.

---
Maintained by **MD Jobael Haque** as part of an AI-Driven SQA portfolio.
