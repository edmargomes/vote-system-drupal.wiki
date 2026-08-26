# Entity Schema

The `vs_core` module defines three Drupal 11 content entity types. Each entity maps to its own database table and is defined using the `#[ContentEntityType]` PHP attribute.

## voting_question

Represents a poll. A question must be active (`status = 1`) to appear in the public API.

**Database table:** `voting_question`

**Entity class:** `Drupal\vs_core\Entity\VotingQuestion`

| Field | Drupal field type | DB column | Required | Notes |
|-------|--------------------|-----------|----------|-------|
| `id` | `integer` | `id` | auto | Auto-increment primary key. |
| `uuid` | `uuid` | `uuid` | auto | Generated on create. Used as the public identifier in the API. |
| `title` | `string` | `title` | yes | Max 255 chars. Maps to the `label` entity key. |
| `description` | `text_long` | `description__value`, `description__format` | no | Optional long text with text format. |
| `status` | `boolean` | `status` | yes | `1` = active (visible in API), `0` = inactive. Defaults to `1`. |
| `show_results` | `boolean` | `show_results` | yes | When `1`, the POST /vote response includes the current results. Defaults to `0`. |
| `closes_at` | `timestamp` | `closes_at` | no | Optional Unix timestamp. When set, `VotingQuestion::isOpen()` returns `FALSE` after this time. The `listActive()` service method filters out questions past this timestamp. |
| `uid` | `entity_reference` → `user` | `uid` | yes | Author. Set from current user on create. |
| `created` | `created` | `created` | auto | Unix timestamp, set on insert. |
| `changed` | `changed` | `changed` | auto | Unix timestamp, updated on save. |

> **Note:** The `uid` default value callback is a procedural function in `vs_core.module` rather than a static method in the entity class, to avoid calling `\Drupal::currentUser()` inside `src/Entity/` (which breaks tests that do not boot the full Drupal kernel).

---

## voting_option

Represents one answer choice for a question. A question can have any number of options.

**Database table:** `voting_option`

**Entity class:** `Drupal\vs_core\Entity\VotingOption`

| Field | Drupal field type | DB column | Required | Notes |
|-------|--------------------|-----------|----------|-------|
| `id` | `integer` | `id` | auto | Auto-increment primary key. |
| `uuid` | `uuid` | `uuid` | auto | Used as the public identifier in the API (`option_uuid` in vote payload). |
| `question_id` | `entity_reference` → `voting_question` | `question_id` | yes | Parent question. |
| `label` | `string` | `label` | yes | Max 255 chars. Maps to the `label` entity key. Serialised as `title` in JSON responses. |
| `description` | `text_long` | `description__value`, `description__format` | no | Optional description. |
| `image` | `image` | (managed file reference) | no | Optional image. The API returns an absolute URL via `FileUrlGeneratorInterface`. |
| `weight` | `integer` | `weight` | yes | Sort order. Defaults to `0`. |
| `created` | `created` | `created` | auto | Unix timestamp. |

> **Note:** The entity key `label` maps to the `label` field, not `title`. The API serialises this field under the JSON key `title` to match the contract expected by API consumers.

---

## voting_vote

Records a single vote cast by a user. The database UNIQUE constraint on `(uid, question_id)` enforces the one-vote-per-user-per-question rule at the storage level.

**Database table:** `voting_vote`

**Entity class:** `Drupal\vs_core\Entity\VotingVote`

| Field | Drupal field type | DB column | Required | Notes |
|-------|--------------------|-----------|----------|-------|
| `id` | `integer` | `id` | auto | Auto-increment primary key. |
| `uuid` | `uuid` | `uuid` | auto | Generated on insert via `UuidGenerator`. |
| `question_id` | `entity_reference` → `voting_question` | `question_id` | yes | The question being voted on. Part of the UNIQUE constraint. |
| `option_id` | `entity_reference` → `voting_option` | `option_id` | yes | The option selected by the voter. |
| `uid` | `entity_reference` → `user` | `uid` | yes | The voter. Always set from the authenticated session — never from the request body. Part of the UNIQUE constraint. |
| `source` | `string` | `source` | yes | Max 32 chars. Defaults to `api`. Reserved for future use (e.g., `cms`, `import`). |
| `created` | `created` | `created` | auto | Unix timestamp of when the vote was cast. |

### UNIQUE constraint

The constraint `uq_user_question` on `(uid, question_id)` is added in `vs_core_install()` via `DatabaseSchema::addUniqueKey()`:

```php
\Drupal::database()->schema()->addUniqueKey(
  'voting_vote',
  'uq_user_question',
  ['uid', 'question_id'],
);
```

It cannot be expressed through entity field annotations, so it is applied in the module's install hook. This is the authoritative source of truth for vote deduplication — not application-level checks.

Votes are inserted via a raw `Connection::insert()` call (not entity storage) specifically so that `IntegrityConstraintViolationException` can be caught and converted to `DuplicateVoteException`. Entity storage wraps exceptions in a way that prevents clean interception.

---

## Entity relationships

```
voting_question  <──(1:N)──  voting_option
      │
      └──(1:N)──  voting_vote  ──(N:1)──  voting_option
                       │
                       └──(N:1)──  user
```

Each `voting_question` has zero or more `voting_option` records. Each `voting_vote` references exactly one question, one option, and one user.

---

## Next steps

- [Service Layer](Developer-Service-Layer) — how services query these tables.
- [Endpoints Reference](Developer-Endpoints) — what is exposed publicly via the API.
