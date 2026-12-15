# Todoist API Testing (Postman)

Manual API testing of the **Todoist REST API v1** using **Postman**, with OAuth 2.0 (Authorization Code flow).

## What is covered
- OAuth 2.0 authorization flow and token exchange
- Sync, Projects, Tasks, Sections, Labels endpoints
- Task lifecycle: create, update, move, complete, reopen, delete
- Cursor-based pagination checks
- Revoke access token (positive and negative cases)
- Positive and negative scenarios (invalid IDs, missing fields, wrong scopes, wrong HTTP method)

## Results summary
| Item | Count |
|------|-------|
| Total test cases | 63 (11 OAuth + 52 API) |
| Pass | 61 |
| Fail | 2 (SYNC-01, TOKEN-REV-04) |

Failed cases and other observations are documented in section 19 of the report.

## Report
Full test documentation with test cases, actual results and Postman screenshots:
[`docs/Todoist_API_Testing_Documentation.docx`](docs/Todoist_API_Testing_Documentation.docx)

## Tools
Postman, Todoist API v1, OAuth 2.0

## Note
All tokens, client secrets and environment names in the screenshots are masked. No credentials are stored in this repository.
