# Sample API test suite: hotel booking API

A small Postman suite you can run in about a minute. It shows how I test an API: the main flow first, then access control, then the mistakes real users make.

It runs against [Restful Booker](https://restful-booker.herokuapp.com), a public API made for testing practice. It is not a client project, and the sign-in details in the environment file are the practice API's own published ones.

## Run it

You need Node.js 18 or newer.

```bash
npm ci
npm test
```

Or import both `.json` files into Postman, choose the "Restful Booker" environment and run the collection.

## What it checks

| Folder | Requests | Purpose |
|---|---|---|
| 1. Smoke | 2 | The service is up and sign-in works |
| 2. Booking lifecycle | 5 | Create, read, search, replace and edit a booking |
| 3. Access control | 4 | Changes without a valid token are refused and change nothing |
| 4. Clean up and not found | 3 | The test booking is removed and missing records return 404 |
| 5. Known defects | 5 | Five defects, described in [docs/BUG-REPORTS.md](docs/BUG-REPORTS.md) |

A full run makes 22 requests (three of them remove test records) and 50 checks.

## Choices worth knowing

- **Each run creates its own guest**, so other people's data on the shared server can't affect the result.
- **Refused changes are checked twice**: once for the 403, and once by reading the booking again.
- **Known defects pass while the defect exists.** If one fails, the API's behavior has changed and the bug report needs a second look.
- **The suite cleans up** every record it creates.

## Limits

This is a sample, not full coverage. It has no load or security testing. The practice server is shared and resets its data regularly, so an occasional failed run can come from the server.

Built by Muhammad Umair with the help of AI coding tools. Every result in the bug reports came from a real run.
