# Test Cases – Courses API

Base URL: `http://localhost:3000`

| ID | Module | Test Case | Preconditions | Steps | Expected Result | Type |
|---|---|---|---|---|---|---|
| TC-01 | Auth | Register a new user | Email not registered | POST `/register` with a new email and a valid password | 201 Created, response has `accessToken`, password not returned | Positive |
| TC-02 | Auth | Register with an existing email | TC-01 passed | POST `/register` with the same email | 400, message "Email already exists" | Negative |
| TC-03 | Auth | Register with a short password | – | POST `/register` with password "12" | 400, message "Password is too short" | Negative |
| TC-04 | Auth | Login with valid credentials | User registered | POST `/login` with correct email and password | 200, response has `accessToken` | Positive |
| TC-05 | Auth | Login with a wrong password | User registered | POST `/login` with a wrong password | 400, message "Incorrect password" | Negative |
| TC-06 | Courses | Get all courses | – | GET `/courses` | 200, non-empty list, each course has id, title, price | Positive |
| TC-07 | Courses | Get a course by id | Course 1 exists | GET `/courses/1` | 200, course title is "Postman Basics" | Positive |
| TC-33 | Courses | Get course 2 | Course 2 exists | GET `/courses/2` | 200, title "JMeter for Beginners", price 150, instructor "Mariam" | Positive |
| TC-08 | Courses | Get a course that does not exist | – | GET `/courses/999` | 404 Not Found | Negative |
| TC-09 | Courses | Create a course | Logged in (valid token) | POST `/courses` with title, instructor, price | 201 Created, response has the sent data and a new id | Positive |
| TC-10 | Courses | Get the created course | TC-09 passed | GET `/courses/{id}` | 200, data matches the created course | Positive |
| TC-11 | Courses | Update a course (PUT) | TC-09 passed | PUT `/courses/{id}` with new title and price | 200, all fields updated | Positive |
| TC-12 | Courses | Update the price only (PATCH) | TC-11 passed | PATCH `/courses/{id}` with a new price | 200, price updated, title unchanged | Positive |
| TC-13 | Courses | Delete a course | TC-09 passed | DELETE `/courses/{id}` | 200 OK | Positive |
| TC-14 | Courses | Get a deleted course | TC-13 passed | GET `/courses/{id}` | 404 Not Found | Negative |
| TC-15 | Security | Create a course without a token | – | POST `/courses` with no Authorization header | 401 Unauthorized | Negative |
| TC-16 | Security | Create a course with an invalid token | – | POST `/courses` with an invalid Bearer token | 401 Unauthorized | Negative |
| TC-17 | Security | Delete a course without a token | – | DELETE `/courses/1` with no Authorization header | 401 Unauthorized | Negative |

## Data-driven test cases

Run with `npm run test:data`. One request, one iteration per row of `postman/data/register-invalid-data.csv`.

| ID | Test Case | Email | Password | Expected Result |
|---|---|---|---|---|
| TC-18 | Empty email | *(empty)* | Test@1234 | 400, "Email and password are required" |
| TC-19 | Empty password | user.a@test.com | *(empty)* | 400, "Email and password are required" |
| TC-20 | Spaces-only password | user.b@test.com | "   " | 400, "Email and password are required" |
| TC-21 | Invalid email format | notanemail | Test@1234 | 400, "Email format is invalid" |
| TC-22 | Email without domain | user@ | Test@1234 | 400, "Email format is invalid" |
| TC-23 | Password too short | user.c@test.com | 12 | 400, "Password is too short" |
| TC-31 | Email with a space | maram @test.com | Test@1234 | 400, "Email format is invalid" |

## Bug-hunting test cases

Run with `npm run test:bugs`. These tests describe the correct behaviour and currently **fail**: each failure is a bug documented in [bug-reports.md](bug-reports.md).

| ID | Test Case | Expected Result | Actual Result | Bug |
|---|---|---|---|---|
| TC-24 | GET `/users` without a token | 401 / 403, no passwords returned | 200, all emails and password hashes | BUG-01 |
| TC-25 | POST `/courses` with an existing id | 400 / 409, no internal details | 500 with a stack trace | BUG-02 |
| TC-26 | POST `/login` with an unregistered email | Generic error message | "Cannot find user" | BUG-03 |
| TC-27 | POST `/courses` with an empty body | 400 | 201 | BUG-04 |
| TC-28 | POST `/courses` without a title | 400 | 201 | BUG-05 |
| TC-29 | POST `/courses` with a negative price | 400 | 201 | BUG-06 |
| TC-30 | POST `/courses` with a text price | 400 | 201 | BUG-07 |
| TC-32 | POST `/register` with an email without a domain ending (`maram@test`) | 400, "Email format is invalid" | 201, account created | BUG-08 |

## Test design techniques used

- **Positive and negative testing:** every module has valid and invalid scenarios.
- **Equivalence partitioning:** valid vs. invalid passwords, existing vs. new emails, existing vs. non-existing ids.
- **Boundary values:** negative price (below 0), very short password.
- **Data-driven testing:** many invalid inputs from one CSV file through one request.
- **Schema validation:** the structure and data types of responses are checked with JSON Schema.
- **Exploratory and security testing:** used to find BUG-01 to BUG-07.
- **Data-driven negative testing:** used to find BUG-08.
- **End-to-end flow:** create → read → update → partial update → delete → verify deletion.
- **Request chaining:** the token and the new course id are saved in environment variables and reused.
