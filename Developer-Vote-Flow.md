# Vote Flow

This page describes the end-to-end lifecycle of casting a vote through the `vs_core` REST API, including all error paths. It mirrors the behaviour verified by the integration test suite (`VotingFullFlowTest`).

## Prerequisites

- A Drupal user account with the `vote` permission.
- At least one active `voting_question` entity with at least one `voting_option`.
- Voting must be globally enabled (see [System Settings](Admin-Settings)).

---

## Step-by-step flow

### 1. Discover available questions

```bash
curl -u "myuser:mypassword" \
     http://voting-system.lndo.site/api/v1/questions
```

**Success response (200):**

```json
{
  "data": [
    {
      "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "title": "Best programming language?",
      "description": null,
      "options_count": 2
    }
  ],
  "meta": { "total": 1 }
}
```

Save the `uuid` of the question you want to vote on.

---

### 2. Fetch question details and options

```bash
curl -u "myuser:mypassword" \
     http://voting-system.lndo.site/api/v1/questions/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Success response (200):**

```json
{
  "data": {
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Best programming language?",
    "description": null,
    "options": [
      { "uuid": "11111111-2222-3333-4444-555555555555", "title": "PHP", "description": null, "image_url": null },
      { "uuid": "66666666-7777-8888-9999-aaaaaaaaaaaa", "title": "Python", "description": null, "image_url": null }
    ]
  }
}
```

Save the `uuid` of the option you want to select.

---

### 3. Cast the vote

```bash
curl -u "myuser:mypassword" \
     -X POST \
     -H "Content-Type: application/json" \
     -d '{"option_uuid": "11111111-2222-3333-4444-555555555555"}' \
     http://voting-system.lndo.site/api/v1/questions/a1b2c3d4-e5f6-7890-abcd-ef1234567890/vote
```

**Success response (200):**

```json
{
  "status": "success",
  "message": "Vote registered successfully."
}
```

If the question's `show_results` flag is `true`, the response will also include a `results` array with current vote tallies. See [Endpoints Reference — POST /vote](Developer-Endpoints) for the full schema.

---

## Error paths

### Voting is globally disabled

If an administrator has unchecked "Voting enabled" in the settings form, every voting endpoint returns:

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

HTTP status: **403**. This applies to `GET /questions`, `GET /questions/{uuid}`, and `POST /questions/{uuid}/vote`.

---

### Missing or invalid payload

If the request body omits `option_uuid`:

```json
{
  "error": "validation_error",
  "message": "option_uuid is required"
}
```

If `option_uuid` is present but is not a valid UUID string:

```json
{
  "error": "invalid_option",
  "message": "option_uuid must be a valid UUID string"
}
```

HTTP status: **422** in both cases.

---

### Option does not belong to the question

If a valid UUID is sent but the option belongs to a different question:

```json
{
  "error": "invalid_option",
  "message": "The provided option does not belong to this question."
}
```

HTTP status: **422**

---

### Duplicate vote

If the authenticated user has already voted on this question, the database UNIQUE constraint on `(uid, question_id)` fires and is caught by `VotingService`:

```json
{
  "error": "duplicate_vote",
  "message": "User has already voted on this question."
}
```

HTTP status: **409 Conflict**

The duplicate is detected at the database level using a UNIQUE key, not application-level checking. This guarantees correctness even under concurrent requests.

---

### Question not found

If the UUID in the URL does not match any active question:

```json
{
  "error": "not_found",
  "message": "Question not found."
}
```

HTTP status: **404**

---

## Sequence diagram

```
Client                      API                     Database
  |                          |                          |
  |-- GET /questions ------> |                          |
  |                          |-- listActive() --------> |
  |                          |<-- [questions] --------- |
  |<-- 200 {data:[...]} ---- |                          |
  |                          |                          |
  |-- GET /questions/{uuid}->|                          |
  |                          |-- findByUuid() --------> |
  |                          |<-- question ------------ |
  |                          |-- getOptions() --------> |
  |                          |<-- [options] ----------- |
  |<-- 200 {data:{...}} ---- |                          |
  |                          |                          |
  |-- POST /vote ----------> |                          |
  |   {option_uuid: "..."}   |-- validate payload       |
  |                          |-- findByUuid() --------> |
  |                          |-- findOptionByUuid() --> |
  |                          |-- registerVote() ------> |
  |                          |   INSERT voting_vote     |
  |                          |   (UNIQUE constraint)    |
  |<-- 200 {status:success}--|                          |
```

---

## Request tracing

Every request and response on `/api/v1/` paths includes an `X-Correlation-ID` header. If you send one in the request, the same value is echoed back. If you do not send one, a new UUID is generated per request.

Use this ID to correlate client-side logs with Drupal watchdog entries.

---

## Next steps

- [Endpoints Reference](Developer-Endpoints) — complete response schemas and all status codes.
- [Service Layer](Developer-Service-Layer) — how `VotingService`, `QuestionService`, and `ResultService` work internally.
- [System Settings](Admin-Settings) — how to enable and disable voting.
