# Bug reports: Restful Booker

Found on 27 December 2026 at https://restful-booker.herokuapp.com. This practice API contains bugs on purpose, so these reports show how I write them up. Severity assumes a real hotel booking product.

| ID | Defect | Severity |
|---|---|---|
| BUG-01 | A wrong password returns 200 OK | Medium |
| BUG-02 | Missing fields cause a server error | High |
| BUG-03 | Checkout before check-in is accepted | High |
| BUG-04 | A negative price is accepted | High |
| BUG-05 | A text price is stored as null | High |

## BUG-01: A wrong password returns 200 OK

- **Request:** `POST /auth` with `{"username":"admin","password":"wrong"}`
- **Expected:** 401 Unauthorized
- **Actual:** 200 OK with `{"reason":"Bad credentials"}`. No token is issued.
- **Impact:** apps and monitoring that rely on the status code will treat a failed sign-in as a success.

## BUG-02: Missing fields cause a server error

- **Request:** `POST /booking` with `{"firstname":"Sana"}`
- **Expected:** 400 Bad Request, naming the missing fields
- **Actual:** 500 Internal Server Error, plain text
- **Impact:** the user can't tell what to correct, and ordinary input mistakes look like outages.

## BUG-03: Checkout before check-in is accepted

- **Request:** `POST /booking` with check-in `2027-03-05` and checkout `2027-03-01`
- **Expected:** 400 Bad Request
- **Actual:** 200 OK, and the booking is saved
- **Impact:** impossible stays reach room planning and billing.

## BUG-04: A negative price is accepted

- **Request:** `POST /booking` with `"totalprice": -50`
- **Expected:** 400 Bad Request
- **Actual:** 200 OK, and the price is saved as `-50`
- **Impact:** revenue totals are wrong, and a negative charge could be treated as a refund.

## BUG-05: A text price is stored as null

- **Request:** `POST /booking` with `"totalprice": "abc"`
- **Expected:** 400 Bad Request
- **Actual:** 200 OK, and the price is saved as `null`
- **Impact:** the price is lost without any error, so nobody knows to fix it.
