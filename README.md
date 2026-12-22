# Courses API Testing with Postman & Newman

![API Tests](../../actions/workflows/api-tests.yml/badge.svg)

An API testing project for a **Courses REST API**. The tests are written in **Postman**, run from the command line with **Newman**, and automated with **GitHub Actions**.

The project goes beyond happy-path checks: it covers negative and security testing, data-driven testing and JSON schema validation, and it documents **8 real bugs** found in the API.

## At a glance

| Suite | Requests | Assertions | Result |
|---|---|---|---|
| Functional tests (`npm test`) | 18 | 44 | All pass |
| Data-driven tests (`npm run test:data`) | 1 request × 7 data rows | 21 | All pass |
| Bug hunting (`npm run test:bugs`) | 9 | 12 | 11 fail on purpose: 8 confirmed bugs |
| **Documented test cases** | | | **33** ([test-cases.md](docs/test-cases.md)) |

## Bugs found

| ID | Bug | Severity |
|---|---|---|
| BUG-01 | Users list is public and exposes password hashes | Critical |
| BUG-02 | Sending an existing id returns 500 and exposes internal details | High |
| BUG-03 | Login error message reveals whether an email is registered | Medium |
| BUG-04 | A course with an empty body is created | Medium |
| BUG-05 | A course without a title is created | Medium |
| BUG-06 | A course with a negative price is created | Medium |
| BUG-07 | A course with a text price is created | Medium |
| BUG-08 | An email without a domain ending is accepted | Medium |

Full reports with steps to reproduce, expected and actual results: [docs/bug-reports.md](docs/bug-reports.md).

## End-to-end flow

```mermaid
flowchart LR
    A[Register] --> B[Login]
    B -->|save token| C[Create course]
    C -->|save courseId| D[Get course]
    D --> E[Update - PUT]
    E --> F[Update price - PATCH]
    F --> G[Delete course]
    G --> H[Verify 404]
```

The token and the new course id are saved in environment variables and reused by the next requests (request chaining).

## What is tested

| Collection / folder | What it covers |
|---|---|
| **Functional** – 1. Auth | Register, login, duplicate email, short password, wrong password |
| **Functional** – 2. Courses - Read | Get all courses, get by id, get course 2, get a course that does not exist |
| **Functional** – 3. CRUD (E2E flow) | Create → Get → Update (PUT) → Update price (PATCH) → Delete → Verify deleted |
| **Functional** – 4. Security | Write requests without a token or with an invalid token return 401 |
| **Data-driven** | Register with 7 invalid inputs read from a CSV file |
| **Bug hunting** | Tests that describe the correct behaviour; each failure is a bug |

## What each test checks

- **Status codes:** 200, 201, 400, 401, 404
- **Response body:** returned values match the data that was sent
- **JSON schema:** required fields and data types (`pm.response.to.have.jsonSchema`)
- **Response time:** below 1000 ms
- **Security:** passwords are never returned, and protected endpoints need a valid token

## Testing techniques used

- Positive and negative testing
- Equivalence partitioning and boundary values
- End-to-end flow testing with request chaining
- Data-driven testing (CSV)
- JSON schema validation
- Exploratory and security testing

## Tools

| Tool | Used for |
|---|---|
| Postman | Writing and running the API tests |
| Newman | Running the collections from the command line |
| newman-reporter-htmlextra | HTML test reports |
| json-server + json-server-auth | A local REST API with authentication, used as the system under test |
| GitHub Actions | Running all suites on every push and every day |

## Project structure

```
courses-api-testing/
├── api/
│   ├── db.seed.json                                 # Starting data for the API
│   └── routes.json                                  # Protects write requests on /courses
├── postman/
│   ├── Courses-API.postman_collection.json          # Functional tests
│   ├── Courses-API-Data-Driven.postman_collection.json
│   ├── Courses-API-Bug-Hunting.postman_collection.json
│   ├── Local.postman_environment.json
│   └── data/register-invalid-data.csv               # Test data for the data-driven run
├── docs/
│   ├── test-cases.md                                # 33 test cases
│   └── bug-reports.md                               # 8 bug reports
├── .github/workflows/api-tests.yml                  # CI pipeline
└── package.json
```

## How to run it

**Requirements:** [Node.js](https://nodejs.org/) 18 or newer.

1. Install the dependencies:
   ```bash
   npm install
   ```
2. Start the API and keep this terminal open:
   ```bash
   npm run start:api
   ```
   The API runs on `http://localhost:3000`, with fresh data on every start.
3. In a second terminal, run the tests:
   ```bash
   npm test            # functional tests
   npm run test:data   # data-driven tests
   npm run test:bugs   # bug hunting (expected to fail)
   ```
4. Open the HTML reports in the `reports/` folder.

### Run it in Postman

1. Open Postman and click **Import**.
2. Import the files from the `postman/` folder.
3. Select the **Local** environment (top right).
4. Make sure the API is running (`npm run start:api`).
5. Right-click a collection and choose **Run collection**. For the data-driven collection, select the CSV file from `postman/data/` in the runner.

Run the folders in order: the Auth folder saves the token that the CRUD folder needs.

## Continuous integration

The GitHub Actions workflow starts the API and runs all three suites. The bug-hunting step is allowed to fail, because it reports known bugs. The HTML reports are uploaded as an artifact you can download from each run in the **Actions** tab.

It runs on every push to `main`, on pull requests, every day at 06:00 UTC, and on demand.

## Author

**Maram Alalyani** – Quality Engineer, ISTQB Certified Tester (CTFL)
