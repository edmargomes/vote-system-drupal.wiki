# Endpoints Reference

Full reference for all REST API endpoints provided by the `vs_core` module. All endpoints require Basic Authentication (see [Authentication](developer/Authentication)).

## Base URL

```
http://voting-system.lndo.site
```

## Common response headers

Every response from paths under `/api/v1/` includes these headers:

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Correlation-ID` | UUID (generated or echoed from request) | Request tracing. Send your own `X-Correlation-ID` header to propagate it. |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing. |
| `X-Frame-Options` | `DENY` | Prevents framing. |
| `Cache-Control` | `no-store` | Prevents caching of response data. |

---

## GET /api/v1/questions

Returns a list of all active voting questions.

**Permission required:** `vote`

**Authentication:** Basic Auth

### Request

```http
GET /api/v1/questions HTTP/1.1
Host: voting-system.lndo.site
Authorization: Basic <base64(user:pass)>
Accept: application/json
```

### Responses

#### 200 OK — voting enabled

```json
{
  "data": [
    {
      "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "title": "Best programming language?",
      "description": "Vote for your favourite language.",
      "options_count": 3
    }
  ],
  "meta": {
    "total": 1
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data[].uuid` | string | Question UUID (use in other endpoints). |
| `data[].title` | string | Human-readable question text. |
| `data[].description` | string\|null | Optional longer description. |
| `data[].options_count` | integer | Number of options available for this question. |
| `meta.total` | integer | Total number of questions in `data`. |

#### 403 Forbidden — voting disabled

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

---

## GET /api/v1/questions/{uuid}

Returns the detail of a single question, including all its answer options.

**Permission required:** `vote`

**Authentication:** Basic Auth

### Path parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uuid` | string (UUID) | The UUID of the voting question. |

### Request

```bash
curl -u "myuser:mypassword" \
     http://voting-system.lndo.site/api/v1/questions/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

### Responses

#### 200 OK

```json
{
  "data": {
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Best programming language?",
    "description": "Vote for your favourite language.",
    "options": [
      {
        "uuid": "11111111-2222-3333-4444-555555555555",
        "title": "PHP",
        "description": "Server-side scripting language.",
        "image_url": null
      },
      {
        "uuid": "66666666-7777-8888-9999-aaaaaaaaaaaa",
        "title": "Python",
        "description": null,
        "image_url": "http://voting-system.lndo.site/sites/default/files/python.png"
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `data.uuid` | string | Question UUID. |
| `data.title` | string | Question title. |
| `data.description` | string\|null | Optional description. |
| `data.options[].uuid` | string | Option UUID — use this when casting a vote. |
| `data.options[].title` | string | Option label. |
| `data.options[].description` | string\|null | Optional option description. |
| `data.options[].image_url` | string\|null | Absolute URL of the option's image, if one was uploaded. |

#### 403 Forbidden — voting disabled

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

#### 404 Not Found

```json
{
  "error": "not_found",
  "message": "Question not found."
}
```

---

## POST /api/v1/questions/{uuid}/vote

Casts a vote for one option on the specified question. Each user may vote only once per question.

**Permission required:** `vote`

**Authentication:** Basic Auth

### Path parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uuid` | string (UUID) | The UUID of the voting question. |

### Request body

```json
{
  "option_uuid": "11111111-2222-3333-4444-555555555555"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `option_uuid` | string (UUID) | Yes | The UUID of the option to vote for. Must belong to the question in the URL. |

### Request

```bash
curl -u "myuser:mypassword" \
     -X POST \
     -H "Content-Type: application/json" \
     -d '{"option_uuid": "11111111-2222-3333-4444-555555555555"}' \
     http://voting-system.lndo.site/api/v1/questions/a1b2c3d4-e5f6-7890-abcd-ef1234567890/vote
```

### Responses

#### 200 OK — vote registered (show_results = false)

```json
{
  "status": "success",
  "message": "Vote registered successfully."
}
```

#### 200 OK — vote registered (show_results = true)

When the question has the "show results" flag set, the response includes the current results:

```json
{
  "status": "success",
  "message": "Vote registered successfully.",
  "results": [
    {
      "option_uuid": "11111111-2222-3333-4444-555555555555",
      "title": "PHP",
      "votes": 7,
      "percentage": 58.33
    },
    {
      "option_uuid": "66666666-7777-8888-9999-aaaaaaaaaaaa",
      "title": "Python",
      "votes": 5,
      "percentage": 41.67
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `results[].option_uuid` | string | The option's UUID. |
| `results[].title` | string | The option's label. |
| `results[].votes` | integer | Total votes cast for this option. |
| `results[].percentage` | float | Share of votes, rounded to 2 decimal places. |

#### 403 Forbidden — voting disabled

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

#### 404 Not Found

```json
{
  "error": "not_found",
  "message": "Question not found."
}
```

#### 409 Conflict — duplicate vote

```json
{
  "error": "duplicate_vote",
  "message": "User has already voted on this question."
}
```

#### 422 Unprocessable Entity — missing field

```json
{
  "error": "validation_error",
  "message": "option_uuid is required"
}
```

#### 422 Unprocessable Entity — invalid UUID or wrong option

```json
{
  "error": "invalid_option",
  "message": "option_uuid must be a valid UUID string"
}
```

---

## GET /api/v1/admin/questions/{uuid}/results

Returns the full aggregated results for a question. Always returns results regardless of the `show_results` flag on the question. Intended for administrators.

**Permission required:** `administer voting`

**Authentication:** Basic Auth

### Path parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uuid` | string (UUID) | The UUID of the voting question. |

### Request

```bash
curl -u "admin_voting:password" \
     http://voting-system.lndo.site/api/v1/admin/questions/a1b2c3d4-e5f6-7890-abcd-ef1234567890/results
```

### Responses

#### 200 OK

```json
{
  "question": {
    "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Best programming language?",
    "show_results": false,
    "total_votes": 12
  },
  "results": [
    {
      "option_uuid": "11111111-2222-3333-4444-555555555555",
      "title": "PHP",
      "votes": 7,
      "percentage": 58.33
    },
    {
      "option_uuid": "66666666-7777-8888-9999-aaaaaaaaaaaa",
      "title": "Python",
      "votes": 5,
      "percentage": 41.67
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `question.uuid` | string | Question UUID. |
| `question.title` | string | Question title. |
| `question.show_results` | boolean | Whether voters see results after voting. |
| `question.total_votes` | integer | Total votes cast on this question. |
| `results[]` | array | Per-option vote tallies. Same schema as the vote response. |

#### 403 Forbidden — insufficient permission

Returned when the authenticated user does not have the `administer voting` permission.

#### 404 Not Found

```json
{
  "error": "not_found",
  "message": "Question not found."
}
```

---

## Next steps

- [Authentication](developer/Authentication) — how to set up credentials.
- [Vote Flow](developer/Vote-Flow) — end-to-end flow with error paths explained.
- [Service Layer](developer/Service-Layer) — how the services behind these endpoints work.
