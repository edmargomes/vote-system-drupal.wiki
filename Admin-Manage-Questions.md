# Manage Questions

This page explains how to create, view, edit, and delete voting questions using the Drupal admin interface. Voting questions are the top-level entities that contain options and collect votes.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- You are already logged in (see [Getting Started](Admin-Getting-Started)).

---

## The Questions List

The questions list is the main overview page for all voting questions. Navigate to:

```
http://voting-system.lndo.site/admin/content/voting-questions
```

You can also reach it from the Drupal menu under **Content > Voting Questions** if your site has that menu link configured.

The table shows each question's **Title**, **Status**, **Options** count, **Show Results** setting, **Created** date, and an **Actions** column with Edit, Delete, and Votes links.

![Questions list with one active question](screenshots/admin/13-questions-list-with-question.png)

> **Note:** When there are no questions, the table displays "No voting questions found." This is expected on a fresh installation.

---

## Creating a Question

1. Navigate to the questions list at `/admin/content/voting-questions`.
2. Click **Add Voting Question**, or go directly to `/admin/content/voting-questions/add`.

   The **Add Voting Question** form opens.

   ![Empty Add Voting Question form](screenshots/admin/11-add-question-form.png)

3. Fill in the form fields:

   | Field | Required | Description |
   |-------|----------|-------------|
   | **Title** | Yes | The question text shown to voters via the API. Maximum 255 characters. |
   | **Description** | No | Optional additional context for the question. |
   | **Active** | No | When checked, the question is active. Defaults to checked. |
   | **Show results to voters** | No | When checked, voters can see the current vote counts after voting. |

   ![Add Voting Question form filled with realistic data](screenshots/admin/12-add-question-filled.png)

4. Click **Save**.

   Drupal redirects you to the questions list and displays a **"Voting question saved."** status message. The new question appears in the table.

> **Note:** The **Title** field is required. Submitting the form without a title shows the validation error: *"Title field is required."*

---

## Editing a Question

1. On the questions list, find the question you want to edit.
2. Click **Edit** in the Actions column.

   The **Edit Voting Question** form opens pre-populated with the current values.

   ![Edit Voting Question form with pre-populated values](screenshots/admin/23-question-with-options.png)

3. Update the fields as needed.
4. Click **Save**.

The changes are saved immediately. The question list shows the updated values.

---

## The Active / Inactive Status

- **Active (status = 1):** The question is returned by the API (`GET /api/v1/questions`) and accepts votes.
- **Inactive (status = 0):** The question is not returned by the public API. Votes cannot be cast against it. It remains visible in the admin list.

Unchecking **Active** on the edit form and saving deactivates the question without deleting it.

---

## Deleting a Question

> **Important:** A question cannot be deleted if it has votes. You must first delete all votes via the [Votes page](Admin-Manage-Votes), then delete the question.

1. On the questions list, click **Delete** in the Actions column for the question.
2. A confirmation page appears. If the question has no votes, a **Delete** button is shown.

   ![Delete Voting Question confirmation with no votes](screenshots/admin/40-delete-question-confirm.png)

3. Click **Delete** to permanently remove the question and all its options.

   If the question has existing votes, you will see an error message instead of the Delete button:

   ![Delete blocked because the question has votes](screenshots/admin/41-delete-question-blocked.png)

   > *"This question cannot be deleted because it has 3 vote(s). Go to Votes page to delete all votes first."*

   Follow the **Votes page** link, delete all votes, then return to delete the question.

> **Cascade:** Deleting a question also deletes all its child voting options automatically. Vote records must be deleted manually first via the Votes page.

---

## Common Mistakes

**"Title field is required" validation error.**
Enter a value in the Title field. The form will not save without it.

**Edit or Delete URL returns 404.**
The question ID in the URL does not match an existing question. Return to the questions list and click the correct link.

**The question I deleted still appears in the list.**
Clear the Drupal cache: run `lando drush cr` or go to **Administration > Configuration > Performance > Clear all caches**.

---

## Next Steps

- [Manage Options](Admin-Manage-Options) — add voting choices to a question.
- [Manage Votes](Admin-Manage-Votes) — view and delete votes for a question.
- [System Settings](Admin-Settings) — enable or disable voting globally.
