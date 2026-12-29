# Module 07 — REST API Testing

## Overview
API testing practice using the Restful Booker practice API. The supplied materials include a Markdown test-case file, a Postman collection, an environment file, and a Newman helper script.

## Collection workflow
The supplied Postman collection contains:
1. POST /auth — authentication/token workflow.
2. POST /booking — create a booking.
3. GET /booking/{{bookingid}} — retrieve a booking using the environment variable.

The environment defines token and bookingid variables. The uploaded environment values are blank, so the collection is expected to populate them during execution.

## Test target
https://restful-booker.herokuapp.com

## Supplied source materials
- test_cases.md — Restful Booker API test cases.
- collection.json — Postman collection.
- environment.json — Postman environment.
- run_newman.bat and newman_command.txt — Newman execution helpers.

## Execution
Import the collection and environment into Postman, inspect the request scripts and variable handling, then execute the collection. Alternatively, use the supplied Newman command/helper after verifying local paths and environment selection.

## Security and validation
The uploaded environment has blank token and booking ID values, but inspect all request bodies and scripts before publishing. Do not commit real tokens or credentials. No fresh Newman run was performed during this portfolio update, so no current pass-rate is claimed.
