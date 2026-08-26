# Using the Postman Collection

The file `docs/voting-system.postman_collection.json` is a Postman Collection v2.1 that documents every external API endpoint of the `vs_core` Drupal 11 module. Each request includes embedded `pm.test()` smoke-test scripts, so the collection doubles as a lightweight integration smoke-test suite you can run from Postman's Collection Runner without writing any additional code.

## Prerequisites

- Postman installed (desktop app or VS Code extension). No Postman account is required for local use.
- The Lando environment is running (`lando start`).
- At least one voting question with options exists in Drupal.

## Collection structure

The collection is organised into four folders.

| Folder | Contents |
|---|---|
| **Questions** | `GET /api/v1/questions` — list all active questions; `GET /api/v1/questions/{uuid}` — full detail with options |
| **Voting** | `POST /api/v1/questions/{uuid}/vote` — cast a vote; two variants depending on whether the question has `show_results` enabled |
| **Admin** | `GET /api/v1/admin/questions/{uuid}/results` — vote tallies for an admin user |
| **Error Cases** | Seven requests that exercise 401, 403, 404, 409, and 422 responses |

## How Basic auth works

Every endpoint in this module uses HTTP Basic authentication. There is no token endpoint or login step. On each request Postman sends an `Authorization: Basic <base64>` header, and Drupal's built-in `basic_auth` module resolves the credentials to a Drupal user.

The collection stores the Base64-encoded credential strings in two collection variables: `user_credentials` (for regular vote endpoints) and `admin_credentials` (for the Admin folder). You fill these once, and every request uses them automatically.

## Step 1 — Import the collection and environment

Two files are available in the `docs/` folder. Import **both** at once:

| File | Purpose |
|---|---|
| `docs/voting-system.postman_collection.json` | All 12 API requests with embedded test scripts |
| `docs/voting-system.postman_environment.json` | Environment variables — `base_url` pre-filled, credentials and UUIDs left blank for you to fill |

**How to import:**

1. Open Postman.
2. Click **File → Import** (or press `Ctrl+O` / `Cmd+O`).
3. Select (or drag) both JSON files at the same time.
4. Postman creates a collection named **Voting System API** and an environment named **Voting System — Lando (Local)**.
5. In the top-right environment selector, choose **Voting System — Lando (Local)** as the active environment.

> **Why a separate environment file?** Environment variables in Postman are kept separate from the collection, so you can share the collection (with `REPLACE-*` placeholders) without leaking real credentials. The environment file ships with `base_url` pre-filled (`http://voting-system.lndo.site`) and blank slots for everything else — fill them locally and they stay on your machine.

No workspace or account is required for local use.

## Step 2 — Identify or create Drupal users

You need two Drupal accounts: one with the `vote` permission for the regular endpoints, and one with the `administer voting` permission for the Admin folder. Navigate to `/admin/people` to review existing accounts or create new ones.

![Admin people list showing Drupal user accounts](screenshots/api/postman-admin-people.png)

> **Note:** Do not create a Drupal user with username `wrong` and password `credentials`. The "Wrong password (401)" error-case request uses that hardcoded pair (`d3Jvbmc6Y3JlZGVudGlhbHM=`) to guarantee a 401 response. A real user with those credentials would cause the test to return 200 instead.

## Step 3 — Generate Base64 credential strings

Run the following command in a terminal, substituting your actual username and password:

```bash
echo -n "username:password" | base64
```

Example:

```bash
echo -n "api_user:hunter2" | base64
# dXNlcjpodW50ZXIy... (your output will differ)
```

Repeat for the admin account:

```bash
echo -n "admin_voting:my_admin_pass" | base64
```

Keep both output strings ready — you will paste them into Postman in the next step.

## Step 4 — Set environment variables

1. Click the **Environments** icon in the left sidebar (or go to the top-right environment selector → **Edit**).
2. Select **Voting System — Lando (Local)**.
3. Paste the Base64 string for the regular user into the **Current Value** column of `user_credentials`.
4. Paste the Base64 string for the admin user into **Current Value** of `admin_credentials`.
5. Click **Save**.

> **Important:** Always fill the **Current Value** column, not the **Initial Value**. Current Values are local to your machine and never synced or committed. Initial Values would be exported if you share the environment file, so leave them blank for credentials.

## Step 5 — Fill UUID variables

The endpoints use UUIDs, not integer IDs. Navigate to `/admin/content/voting-questions` to find UUIDs for your questions and their options.

![Voting questions admin list showing question UUIDs](screenshots/api/postman-voting-questions.png)

Copy the relevant values and paste them into the **Voting System — Lando (Local)** environment (not the collection Variables tab):

| Variable | Where to find it |
|---|---|
| `question_uuid` | UUID column in the voting questions list |
| `option_uuid` | UUID of an option that belongs to the question above |
| `other_question_option_uuid` | UUID of an option that belongs to a **different** question (used only for the 422 error case) |

The default values in the collection JSON are placeholder strings (`REPLACE-WITH-REAL-UUID`). Requests will fail with 404 until you replace them.

## Step 6 — Run the happy path

Follow these steps in order to verify the core flow.

### List questions

Run **Questions → List questions**.

Expected response: `200 OK` with a body like:

```json
{
  "data": [
    {
      "uuid": "xxxxxxxx-...",
      "title": "Which framework do you prefer?",
      "status": "open"
    }
  ],
  "meta": { "total": 1 }
}
```

If you have not yet filled `question_uuid`, copy a UUID from `data[0].uuid` in this response and paste it into the collection variable now.

### Get question detail

Run **Questions → Get question detail**.

Expected response: `200 OK` with `data.options` containing an array of option objects, each with `uuid` and `title`. Copy one option UUID and paste it into `option_uuid` if you have not done so already.

### Cast a vote

Run **Voting → Cast vote (show_results false)**.

Expected response: `200 OK`:

```json
{
  "status": "success",
  "message": "Vote registered."
}
```

When `show_results` is `true` for the question, use **Cast vote (show_results true)** instead — the response will include a `results` array with per-option vote counts and percentages.

### Get results as admin

Run **Admin → Get results (admin)**.

This request uses `admin_credentials`. Expected response: `200 OK` with a `question` object and a `results` array:

```json
{
  "question": {
    "uuid": "xxxxxxxx-...",
    "title": "Which framework do you prefer?",
    "show_results": false,
    "total_votes": 1
  },
  "results": [
    {
      "option_uuid": "yyyyyyyy-...",
      "title": "Option A",
      "votes": 1,
      "percentage": 100
    }
  ]
}
```

## Error-case requests

Some error cases require manual Drupal setup before the request will return the expected status code.

### Duplicate vote (409)

This request sends the same vote a second time. You must run **Cast vote (show_results false)** first with the same `user_credentials` and `question_uuid` to ensure a prior vote exists. The second submission returns:

```json
{
  "error": "duplicate_vote",
  "message": "You have already voted on this question."
}
```

### Voting disabled (403)

Before running this request, navigate to `/admin/config/content/vs-core` and disable the "Enable voting" toggle. With voting disabled, all write endpoints return:

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

Remember to re-enable voting after testing this case.

### Wrong password (401)

This request uses a hardcoded `Authorization` header (`d3Jvbmc6Y3JlZGVudGlhbHM=` = `wrong:credentials`). No Drupal setup is needed — as long as there is no Drupal user with that exact username and password, the response is `401 Unauthorized`.

### No credentials (401)

Sends a request to `GET /api/v1/questions` with no `Authorization` header at all. Returns `401` immediately.

### Question not found (404)

Uses the nil UUID `00000000-0000-0000-0000-000000000000`, which will never match a real question. Returns `404` with `error: not_found`. No Drupal setup needed.

### Missing option_uuid (422)

Sends an empty JSON body `{}` to the vote endpoint. Returns `422` with `error: validation_error`.

### Option from different question (422)

Sends `other_question_option_uuid` as the `option_uuid` for a vote on `question_uuid`. The option does not belong to that question, so the API returns `422` with `error: invalid_option`. Ensure `other_question_option_uuid` is set to an option UUID from a different question than `question_uuid`.

## Running the full suite

To run all requests in sequence:

1. Click the three-dot menu on the **Voting System API** collection.
2. Select **Run collection**.
3. In the Collection Runner, keep the default order and click **Run Voting System API**.

The runner reports pass/fail for each `pm.test()` assertion. Error-case requests are only meaningful if you have completed the Drupal setup steps described above before running the suite.

## Next Steps

- [Endpoints Reference](Developer-Endpoints) — complete API specification with all request and response schemas.
- [Authentication](Developer-Authentication) — details on how Basic auth is implemented and which Drupal permissions are required.
- [Vote Flow](Developer-Vote-Flow) — end-to-end flow diagram from request to database.
