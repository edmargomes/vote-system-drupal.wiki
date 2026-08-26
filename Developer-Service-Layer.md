# Service Layer

The `vs_core` module's business logic is split across five services registered in `vs_core.services.yml`. Controllers delegate to these services — no business logic lives in controllers directly.

## Prerequisites

- Familiarity with Drupal 11 service container and dependency injection.
- The `vs_core` module enabled.

---

## vs_core.voting — VotingService

**Class:** `Drupal\vs_core\Service\VotingService`

**Purpose:** Global voting gate (`isVotingEnabled()`) and vote registration (`registerVote()`).

### Constructor dependencies

| Service | Injected via |
|---------|--------------|
| `entity_type.manager` | `EntityTypeManagerInterface` |
| `database` | `Connection` |
| `config.factory` | `ConfigFactoryInterface` |
| `vs_core.logger` | `VotingLogger` |
| `datetime.time` | `TimeInterface` (nullable; falls back to `time()`) |

### Methods

#### `isVotingEnabled(): bool`

Reads `vs_core.settings` config key `voting_enabled`. Returns `true` when voting is on, `false` when disabled by an administrator.

```php
if (!$this->votingService->isVotingEnabled()) {
  // Return 403
}
```

#### `registerVote(AccountInterface $user, VotingQuestionInterface $question, VotingOptionInterface $option): void`

Inserts a row into `voting_vote` inside a database transaction. Uses a raw `Connection::insert()` rather than entity storage, so that the `UNIQUE(uid, question_id)` constraint violation surfaces as `IntegrityConstraintViolationException` and can be caught cleanly.

The transaction uses PHP RAII: assigning `$transaction = $this->database->startTransaction()` and then calling `unset($transaction)` in the catch block triggers the rollback via `__destruct()`. Never call `->rollBack()` directly — this is documented in Drupal core's `Transaction` class as an anti-pattern.

```php
try {
  $this->votingService->registerVote($account, $question, $option);
} catch (DuplicateVoteException $e) {
  // User already voted — return 409
}
```

**Throws:** `Drupal\vs_core\Exception\DuplicateVoteException`

#### `hasVoted(AccountInterface $user, VotingQuestionInterface $question): bool`

Returns `TRUE` if a vote row exists for the given user and question. Used by the CMS controller to show the "Voted" badge on the question list and to suppress the vote form on the detail page.

#### `getUserVote(AccountInterface $user, VotingQuestionInterface $question): ?VotingOptionInterface`

Loads the `VotingOption` that the user selected for this question. Returns `NULL` if no vote exists. Used by the CMS detail page to display the voted option label.

---

## vs_core.question — QuestionService

**Class:** `Drupal\vs_core\Service\QuestionService`

**Purpose:** Query helpers for `voting_question` and `voting_option` entities.

### Constructor dependencies

| Service | Injected via |
|---------|--------------|
| `entity_type.manager` | `EntityTypeManagerInterface` |

### Methods

#### `findByUuid(string $uuid): ?VotingQuestionInterface`

Loads an active (`status = 1`) `voting_question` by UUID. Returns `NULL` if not found or not active.

#### `listActive(): VotingQuestionInterface[]`

Returns all active questions, ordered by creation date ascending.

#### `getOptions(VotingQuestionInterface $question): VotingOptionInterface[]`

Returns all `voting_option` entities referencing the given question, ordered by `weight` ascending.

#### `findOptionByUuid(string $uuid): ?VotingOptionInterface`

Loads a `voting_option` by UUID. Returns `NULL` if not found. Does not check the parent question — cross-question validation is done in the controller.

#### `isOpen(VotingQuestionInterface $question): bool`

Returns `TRUE` if the question is active (`status = 1`) and either has no `closes_at` or `closes_at` is in the future (evaluated using `TimeInterface`, making it testable without mocking `time()`). Used by the CMS controller to suppress the vote form when a question has expired.

---

## vs_core.result — ResultService

**Class:** `Drupal\vs_core\Service\ResultService`

**Purpose:** Aggregated vote tallies for a question.

### Constructor dependencies

| Service | Injected via |
|---------|--------------|
| `database` | `Connection` |
| `entity_type.manager` | `EntityTypeManagerInterface` |

### Methods

#### `getResults(VotingQuestionInterface $question): array`

Runs a GROUP BY query joining `voting_vote` and `voting_option`. Returns an array of rows, each containing:

```php
[
  'option_uuid' => string,
  'title'       => string,
  'votes'       => int,
  'percentage'  => float,  // rounded to 2 decimal places
]
```

Returns `[]` when no votes have been cast (guards against division-by-zero during percentage calculation).

#### `getTotalVotes(VotingQuestionInterface $question): int`

Counts all rows in `voting_vote` for the given question. Used by the admin results endpoint to populate `question.total_votes`.

---

## vs_core.logger — VotingLogger

**Class:** `Drupal\vs_core\Service\VotingLogger`

**Purpose:** Structured logging wrapper around Drupal's logger factory. Keeps log call sites consistent and testable.

### Constructor dependencies

| Service | Injected via |
|---------|--------------|
| `logger.factory` | `LoggerChannelFactoryInterface` |

### Methods

| Method | When called | Log level |
|--------|-------------|-----------|
| `logVote(AccountInterface, VotingQuestionInterface, VotingOptionInterface)` | After a successful vote insert | `info` |
| `logDuplicateVote(AccountInterface, VotingQuestionInterface)` | When a duplicate vote is detected | `warning` |
| `logVotingDisabled(AccountInterface)` | When a request is rejected due to voting being disabled | `notice` |
| `logError(string $message, \Throwable $e)` | On unexpected exceptions | `error` |

---

## vs_core.validator — VotePayloadValidator

**Class:** `Drupal\vs_core\Validator\VotePayloadValidator`

**Purpose:** Validates the JSON body of the POST /vote request before any database calls are made.

### Methods

#### `validate(array $data): string[]`

Accepts the decoded JSON payload. Returns an array of error message strings. An empty array means the payload is valid.

Validation rules:
1. `option_uuid` key must be present in `$data`.
2. The value must be a non-empty string matching the UUID pattern `^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$` (case-insensitive).

```php
$errors = $this->validator->validate($data);
if (!empty($errors)) {
  // Return 422
}
```

---

## Custom exceptions

| Class | Thrown by | Caught by | Meaning |
|-------|-----------|-----------|---------|
| `DuplicateVoteException` | `VotingService::registerVote()` | `VoteApiController::vote()` | UNIQUE constraint violation: user already voted. |
| `VotingDisabledException` | (available for future use) | — | Voting is globally disabled. |
| `VotingNotFoundException` | (available for future use) | — | Entity not found. |

---

## Event subscriber

**Class:** `Drupal\vs_core\EventSubscriber\VotingRequestSubscriber`

Listens on `KernelEvents::REQUEST` (priority 20) and `KernelEvents::RESPONSE` (priority 0). Only acts on paths under `/api/v1/`.

- **On request:** reads the incoming `X-Correlation-ID` header, or generates a new UUID if absent. Stores it for the duration of the request lifecycle.
- **On response:** injects `X-Correlation-ID`, `X-Content-Type-Options`, and `X-Frame-Options` headers.

---

## Using services in custom code

Inject `vs_core.*` services via the Drupal service container like any other service:

```php
// In a custom service definition (my_module.services.yml):
my_module.my_service:
  class: Drupal\my_module\Service\MyService
  arguments: ['@vs_core.question', '@vs_core.result']
```

```php
// In the class constructor:
public function __construct(
  private readonly QuestionService $questionService,
  private readonly ResultService $resultService,
) {}
```

---

## Next steps

- [Entity Schema](Developer-Entity-Schema) — the database tables these services query.
- [Endpoints Reference](Developer-Endpoints) — how services are used by API controllers.
- [Vote Flow](Developer-Vote-Flow) — the full request lifecycle.
