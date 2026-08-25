# Authentication

All API endpoints in `vs_core` use **HTTP Basic Authentication** provided by Drupal core's `basic_auth` module. No custom token system is involved — credentials are the standard Drupal username and password.

## Prerequisites

- A Drupal user account with at least the `vote` permission assigned to their role.
- For admin endpoints, the user needs the `administer voting` permission.
- The `basic_auth` module must be enabled (it is installed automatically with `vs_core`).

## How it works

The client encodes credentials as `username:password` in Base64 and sends them in the `Authorization` header on every request:

```
Authorization: Basic <base64(username:password)>
```

Drupal verifies the credentials against its own user table on each request. There are no session cookies or API tokens to manage.

## Sending credentials

### curl

```bash
curl -u "myuser:mypassword" \
     -H "Accept: application/json" \
     http://voting-system.lndo.site/api/v1/questions
```

### Generic HTTP client

```http
GET /api/v1/questions HTTP/1.1
Host: voting-system.lndo.site
Authorization: Basic bXl1c2VyOm15cGFzc3dvcmQ=
Accept: application/json
```

Where `bXl1c2VyOm15cGFzc3dvcmQ=` is the Base64 encoding of `myuser:mypassword`.

## Error responses

| Scenario | HTTP status | Response body |
|----------|-------------|---------------|
| No `Authorization` header | `403 Forbidden` | Drupal HTML or JSON error page |
| Wrong credentials | `403 Forbidden` | Drupal HTML or JSON error page |
| Correct credentials, missing `vote` permission | `403 Forbidden` | Drupal HTML or JSON error page |

> **Note:** The API does not distinguish between "not authenticated" (401) and "authenticated but not authorized" (403) at the HTTP level. Drupal core's access system returns 403 for both cases when using `_user_is_logged_in` route requirements.

## Security notes

- Credentials are transmitted on every request. Always use HTTPS in production.
- The `user_id` of the voter is always derived from the authenticated session on the server side. Clients cannot spoof the voter identity by passing a user ID in the request body.
- Plain passwords are never stored by vs_core. Drupal core hashes them using its own password hashing scheme.

## Permissions reference

| Permission | Who needs it | What it unlocks |
|-----------|--------------|-----------------|
| `vote` | End-users casting votes | `GET /api/v1/questions`, `GET /api/v1/questions/{uuid}`, `POST /api/v1/questions/{uuid}/vote` |
| `administer voting` | Administrators | `GET /api/v1/admin/questions/{uuid}/results`, the settings form at `/admin/config/content/vs-core` |

## Next steps

- [Endpoints Reference](developer/Endpoints) — full list of routes and response schemas.
- [Vote Flow](developer/Vote-Flow) — step-by-step sequence for casting a vote.
