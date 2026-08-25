# Running Tests

This page covers every test suite in the `vs_core` module, the static-analysis tools that gate every commit, and how to read PHPUnit output. It is aimed at developers who want to run the test suite locally or extend it.

## Prerequisites

- **Lando running.** Start it if it is not already up:
  ```bash
  lando start
  ```
- **PHP dependencies installed.** Run this after any `composer.json` change:
  ```bash
  lando composer install
  ```
- **Database imported.** Required the first time or after a reset:
  ```bash
  lando db-import dump/voting_system.sql
  ```

The site must be reachable at `http://voting-system.lndo.site` for functional test suites (Contract and Integration). Unit and Kernel tests do not require a running HTTP server.

---

## Test Suites

The project uses four PHPUnit test suites defined in `phpunit.xml`. Each maps to a directory under `web/modules/custom/vs_core/tests/src/`.

### Unit — `lando test-unit`

```bash
lando test-unit
```

**What it covers:** pure PHP logic that does not need Drupal to boot. All Drupal dependencies are replaced with PHPUnit mocks.

Tests in this suite live under `tests/src/Unit/` and include:

| File | What it exercises |
|------|-------------------|
| `Unit/Service/AuthTokenServiceTest.php` | Token generation, hashing, and validation logic |
| `Unit/Service/VotingServiceTest.php` | Vote registration, duplicate detection, global-disable check |
| `Unit/Validator/VotePayloadValidatorTest.php` | Request payload validation (missing fields, wrong types) |

**Speed:** fast. No database, no Drupal kernel. Expect sub-second execution.

---

### Kernel — `lando test-kernel`

```bash
lando test-kernel
```

**What it covers:** services and entities running inside a real (in-memory) Drupal kernel with a live test database. No HTTP layer is involved.

Tests in this suite live under `tests/src/Kernel/` and include:

| File | What it exercises |
|------|-------------------|
| `Kernel/VotingEntityTest.php` | Entity creation, field defaults, and storage |
| `Kernel/VotingConcurrentTest.php` | DB-level `UNIQUE(uid, question_id)` constraint — proves two votes from the same user raise `DuplicateVoteException` |

**Speed:** moderate. Drupal bootstraps a kernel and applies the module schema on each run.

---

### Contract — `lando test-contract`

```bash
lando test-contract
```

**What it covers:** HTTP contract of every REST endpoint — status codes, JSON shape, and required headers. A contract test makes a real HTTP request and asserts the response matches the published specification, without caring about business logic details.

Tests live under `tests/src/Functional/Api/Contract/`:

| File | Endpoint covered |
|------|-----------------|
| `QuestionListContractTest.php` | `GET /api/v1/questions` |
| `QuestionDetailContractTest.php` | `GET /api/v1/questions/{uuid}` |
| `VoteContractTest.php` | `POST /api/v1/questions/{uuid}/vote` |
| `AdminResultsContractTest.php` | `GET /api/v1/admin/questions/{uuid}/results` |

Key scenarios verified per endpoint:
- Unauthenticated request → `401 Unauthorized`
- Valid request → `200 OK` with the expected JSON keys
- Duplicate vote → `409 Conflict`
- Missing or invalid payload → `422 Unprocessable Entity`
- Voting disabled globally → `403 Forbidden`

**Speed:** slow. Each test class boots Drupal in a full browser-test environment.

---

### Integration — `lando test-integration`

```bash
lando test-integration
```

**What it covers:** end-to-end flows that chain multiple API calls together. Where contract tests focus on a single endpoint in isolation, integration tests exercise the full sequence a real client would follow.

Tests live under `tests/src/Functional/Api/Integration/`:

| File | Scenario |
|------|----------|
| `VotingFullFlowTest.php` | Authenticate → list questions → view detail → cast vote → retrieve results |
| `VotingGlobalDisabledTest.php` | All mutating endpoints return `403` when `voting_enabled` is `false` in settings |

**Speed:** slow. Same full-bootstrap environment as Contract tests.

---

### Contract + Integration together — `lando test-functional`

```bash
lando test-functional
```

Runs the Contract and Integration suites in a single Drupal bootstrap, avoiding the overhead of two separate full installations. Use this when you need to validate both HTTP contracts and end-to-end flows at once. Equivalent to:

```bash
./vendor/bin/phpunit --testsuite=Contract,Integration
```

---

### All suites — `lando phpunit`

```bash
lando phpunit
```

Runs Unit → Kernel → Contract → Integration in sequence. Use this before pushing to confirm nothing is broken end-to-end. Equivalent to:

```bash
./vendor/bin/phpunit
```

---

## Static Analysis

GrumPHP runs `phpcs` and `phpstan` automatically on every `git commit`. The same commands are available individually.

### Coding Standards — `lando phpcs`

```bash
lando phpcs
```

Checks all source files against the `Drupal` and `DrupalPractice` rulesets defined in `phpcs.xml.dist`. A clean run produces no output. Any violation prints the file, line number, and rule name.

### Auto-fix — `lando phpcbf`

```bash
lando phpcbf
```

Automatically corrects the subset of violations that are safe to fix mechanically (indentation, spacing, trailing whitespace, etc.). Run this before `phpcs` to reduce manual fixes. Not all violations can be auto-fixed — review the remaining `phpcs` output after running `phpcbf`.

### Static Analysis — `lando phpstan`

```bash
lando phpstan
```

Analyses the source at **level 5** using the configuration in `phpstan.neon`. Reports type errors, unreachable code, and incorrect method signatures without executing the code. Level 5 catches undefined variables, wrong argument counts, and return-type mismatches.

> **Note:** PHPStan must report zero errors before any commit is accepted. GrumPHP enforces this automatically.

---

## Reading PHPUnit Output

A passing run looks like this:

```
PHPUnit 10.x by Sebastian Bergmann.

Runtime: PHP 8.4
Configuration: /app/phpunit.xml

...........                                                 11 / 11 (100%)

Time: 00:03.421, Memory: 32.00 MB

OK (11 tests, 27 assertions)
```

Each `.` represents one passing test. Other symbols:

| Symbol | Meaning |
|--------|---------|
| `.` | Test passed |
| `F` | Assertion failed — output shows expected vs. actual |
| `E` | PHP error or exception was thrown |
| `S` | Test was skipped (usually missing environment config) |
| `W` | Test passed but triggered a warning |

A failing run shows the failure detail immediately after the progress line:

```
FAILURES!
Tests: 11, Assertions: 26, Failures: 1.

1) Drupal\Tests\vs_core\Unit\Service\VotingServiceTest::testRegisterVoteInsertsRowOnSuccess
Failed asserting that false is true.
```

The output includes the fully qualified test class and method name, which maps directly to a file under `tests/src/`.

To run a single test class and see verbose output:

```bash
lando phpunit --filter VotingServiceTest --verbose
```

To run a single test method:

```bash
lando phpunit --filter testRegisterVoteInsertsRowOnSuccess
```

---

## Where Tests Live

```
web/modules/custom/vs_core/tests/src/
├── Unit/
│   ├── Service/
│   │   ├── AuthTokenServiceTest.php   # token logic
│   │   ├── ResultServiceTest.php      # result aggregation
│   │   └── VotingServiceTest.php      # vote registration, deduplication
│   └── Validator/
│       └── VotePayloadValidatorTest.php  # request validation
├── Kernel/
│   ├── VotingEntityTest.php           # entity schema and storage
│   └── VotingConcurrentTest.php       # DB unique constraint enforcement
└── Functional/
    └── Api/
        ├── Contract/
        │   ├── AdminResultsContractTest.php
        │   ├── QuestionDetailContractTest.php
        │   ├── QuestionListContractTest.php
        │   └── VoteContractTest.php
        └── Integration/
            ├── VotingFullFlowTest.php
            └── VotingGlobalDisabledTest.php
```

---

## Coverage Reports

```bash
# Full HTML coverage report (all suites)
lando coverage

# Unit tests only (faster)
lando coverage-unit
```

The HTML report is served at **http://coverage.voting-system.lndo.site** once generated.

---

## Next Steps

- [Authentication](developer/Authentication) — how tokens are issued and validated
- [Endpoints Reference](developer/Endpoints) — full request/response documentation for every API endpoint
- [Vote Flow](developer/Vote-Flow) — walkthrough of the cast-vote flow from HTTP request to database
