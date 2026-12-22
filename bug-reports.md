# Bug Reports – Courses API

8 bugs were found during exploratory and negative testing. Each one is reproduced automatically by the **Courses API - Bug Hunting** collection (`npm run test:bugs`): the tests describe the correct behaviour, so they fail while the bug exists.

## Summary

| ID | Title | Area | Severity | Priority |
|---|---|---|---|---|
| BUG-01 | Users list is public and exposes password hashes | Security | Critical | High |
| BUG-02 | Sending an existing id returns 500 and exposes internal details | Security / Error handling | High | High |
| BUG-03 | Login error message reveals whether an email is registered | Security | Medium | Medium |
| BUG-04 | A course with an empty body is created | Validation | Medium | Medium |
| BUG-05 | A course without a title is created | Validation | Medium | Medium |
| BUG-06 | A course with a negative price is created | Validation | Medium | High |
| BUG-07 | A course with a text price is created | Validation | Medium | Medium |
| BUG-08 | An email without a domain ending is accepted | Validation | Medium | Medium |

**Environment (all bugs):** local API on `http://localhost:3000`, json-server 0.17.4 + json-server-auth 2.1.0, tested with Postman and Newman 6.

---

## BUG-01: Users list is public and exposes password hashes

**Severity:** Critical | **Priority:** High

**Steps to reproduce**
1. Without logging in, send `GET /users`.

**Expected result:** 401 Unauthorized or 403 Forbidden. User passwords are never returned.

**Actual result:** 200 OK. The response lists every user with their email and password hash:
```json
[
  { "email": "user@test.com", "password": "$2a$10$j81Na5rg...", "id": 1 }
]
```

**Impact:** anyone can collect all user emails and try to crack the password hashes offline.

---

## BUG-02: Sending an existing id returns 500 and exposes internal details

**Severity:** High | **Priority:** High

**Precondition:** logged in (valid Bearer token).

**Steps to reproduce**
1. Send `POST /courses` with the body:
   ```json
   { "id": 1, "title": "Duplicate id", "price": 10 }
   ```

**Expected result:** 400 Bad Request or 409 Conflict with a clear message. The client should not be able to choose the id.

**Actual result:** 500 Internal Server Error. The response contains a stack trace with server file paths (`node_modules/lodash-id/...`).

**Impact:** the server crashes on a simple input, and internal details help attackers learn how the system is built.

---

## BUG-03: Login error message reveals whether an email is registered

**Severity:** Medium | **Priority:** Medium

**Steps to reproduce**
1. Send `POST /login` with an email that is not registered and any password.
2. Send `POST /login` with a registered email and a wrong password.

**Expected result:** the same generic message in both cases, for example "Invalid email or password".

**Actual result:** step 1 returns "Cannot find user", step 2 returns "Incorrect password".

**Impact:** attackers can find out which emails have accounts (user enumeration).

---

## BUG-04: A course with an empty body is created

**Severity:** Medium | **Priority:** Medium

**Precondition:** logged in (valid Bearer token).

**Steps to reproduce**
1. Send `POST /courses` with the body `{}`.

**Expected result:** 400 Bad Request with a message that title and price are required.

**Actual result:** 201 Created. A course with only an id is saved: `{ "id": 7 }`.

---

## BUG-05: A course without a title is created

**Severity:** Medium | **Priority:** Medium

**Precondition:** logged in (valid Bearer token).

**Steps to reproduce**
1. Send `POST /courses` with the body:
   ```json
   { "instructor": "Maram", "price": 100 }
   ```

**Expected result:** 400 Bad Request with the message "Title is required".

**Actual result:** 201 Created. The course is saved without a title.

---

## BUG-06: A course with a negative price is created

**Severity:** Medium | **Priority:** High

**Precondition:** logged in (valid Bearer token).

**Steps to reproduce**
1. Send `POST /courses` with the body:
   ```json
   { "title": "Negative price", "price": -50 }
   ```

**Expected result:** 400 Bad Request with a message that the price must be 0 or more.

**Actual result:** 201 Created with `"price": -50`.

**Impact:** a negative price could cause wrong totals or refunds in billing.

---

## BUG-07: A course with a text price is created

**Severity:** Medium | **Priority:** Medium

**Precondition:** logged in (valid Bearer token).

**Steps to reproduce**
1. Send `POST /courses` with the body:
   ```json
   { "title": "Text price", "price": "free" }
   ```

**Expected result:** 400 Bad Request with a message that the price must be a number.

**Actual result:** 201 Created with `"price": "free"`.

**Impact:** any screen or report that does math with the price can break.

---

## BUG-08: An email without a domain ending is accepted

**Severity:** Medium | **Priority:** Medium

**Steps to reproduce**
1. Send `POST /register` with the body:
   ```json
   { "email": "maram@test", "password": "Test@1234" }
   ```

**Expected result:** 400 Bad Request with the message "Email format is invalid".

**Actual result:** 201 Created. The account is created and an access token is returned.

**Impact:** users can register with fake emails that cannot receive messages, such as password reset emails.

**Found by:** data-driven test (`postman/data/register-invalid-data.csv`).