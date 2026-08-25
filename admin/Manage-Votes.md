# Manage Votes

This page explains how to view all votes for a question and bulk-delete selected votes using the Drupal admin interface. Vote management is the required step before you can delete a question that has received votes.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- You are already logged in (see [Getting Started](admin/Getting-Started)).

---

## Navigating to the Votes Page

From the [questions list](admin/Manage-Questions), click **Votes** in the Actions column for the question you want to inspect.

Alternatively, navigate directly to:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/votes
```

Replace `{id}` with the question's database ID.

---

## Reading the Votes Table

When votes exist for the question, the page shows a table with the following columns:

| Column | Description |
|--------|-------------|
| **Select** | Checkbox to select individual votes for bulk deletion. |
| **User** | The display name of the voter. |
| **Option** | The label of the option chosen. |
| **Source** | How the vote was cast — `api` for votes via the REST API, `cms` for votes created directly through the CMS. |
| **Created** | The date and time the vote was recorded. |

![Votes page showing three votes from different users](screenshots/admin/31-votes-page-with-votes.png)

---

## Empty State

When the question has received no votes, the page shows:

> *"No votes found for this question."*

![Votes page with no votes](screenshots/admin/30-votes-page-empty.png)

---

## Bulk Deleting Votes

> **Warning:** Vote deletion is permanent and cannot be undone.

1. Navigate to the Votes page for the question.
2. Check the boxes next to the votes you want to delete.

   To delete all votes, check each row individually — there is no "select all" shortcut.

3. Click **Delete selected votes**.

   A status message confirms the action:

   > *"1 vote(s) deleted."* (the count reflects the number of votes removed)

   The page reloads showing only the remaining votes.

---

## Why You Must Delete Votes Before Deleting a Question

The system enforces a hard guard: a question with existing votes **cannot be deleted**. Attempting to delete it shows:

> *"This question cannot be deleted because it has N vote(s). Go to Votes page to delete all votes first."*

![Delete Voting Question blocked by existing votes](screenshots/admin/41-delete-question-blocked.png)

This protects the integrity of vote records. The correct workflow to delete a question is:

1. Go to the Votes page and delete all votes.
2. Return to the question list and click **Delete**.
3. Confirm deletion on the confirmation page.

---

## Vote Sources

Each vote record includes a `source` field that records how the vote arrived:

| Source | When it appears |
|--------|-----------------|
| `api` | Vote submitted via `POST /api/v1/questions/{uuid}/vote` |
| `cms` | Vote created programmatically within the CMS (e.g. via test fixtures or Drush) |

The source is read-only and cannot be changed from the admin interface.

---

## Common Mistakes

**The Votes page returns "Access denied".**
Your account does not have the `administer voting` permission. Ask a site owner to grant it.

**I deleted votes but the question delete form still blocks deletion.**
Refresh the page cache: run `lando drush cr`. If votes still appear in the database, check that the delete operation completed without errors.

**I need to delete votes for all questions at once.**
There is no bulk operation across questions. Navigate to each question's Votes page and delete votes there.

---

## Next Steps

- [Manage Questions](admin/Manage-Questions) — delete a question after its votes are cleared.
- [Manage Options](admin/Manage-Options) — add and manage the voting choices.
- [System Settings](admin/Settings) — disable voting globally to prevent new votes.
