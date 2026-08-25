# Manage Options

This page explains how to add, edit, and delete voting options for a question. Each option represents one of the choices a voter can select.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- At least one voting question already created (see [Manage Questions](Admin-Manage-Questions)).
- You are already logged in (see [Getting Started](Admin-Getting-Started)).

---

## Overview

Options belong to a specific question and are managed through URLs that include the parent question's ID:

| Action | URL |
|--------|-----|
| Add an option | `/admin/content/voting-questions/{id}/options/add` |
| Edit an option | `/admin/content/voting-questions/{id}/options/{oid}/edit` |
| Delete an option | `/admin/content/voting-questions/{id}/options/{oid}/delete` |

The `{id}` is the question's database ID, visible in the Edit and Delete links on the [questions list](Admin-Manage-Questions).

---

## Adding an Option

1. From the [questions list](Admin-Manage-Questions), click **Edit** on the question you want to add options to.

   Note the question ID in the URL: `/admin/content/voting-questions/{id}/edit`.

2. Navigate to `/admin/content/voting-questions/{id}/options/add` (replace `{id}` with the actual ID).

   The **Add Voting Option** form opens.

   ![Empty Add Voting Option form](screenshots/admin/20-add-option-form.png)

3. Fill in the form fields:

   | Field | Required | Description |
   |-------|----------|-------------|
   | **Label** | Yes | The option text displayed to voters. Maximum 255 characters. |
   | **Description** | No | Optional additional context for this option. |
   | **Image** | No | Optional image associated with the option. Accepted formats: PNG, GIF, JPG, JPEG, WEBP. Uploaded to `public://voting-options/`. |
   | **Weight** | Yes | Controls the display order. Lower numbers appear first. Defaults to `0`. |

   ![Add Voting Option form with Python filled in](screenshots/admin/21-add-option-filled.png)

4. Click **Save**.

   Drupal redirects you to the question's edit form and shows a **"Voting option saved."** status message.

   ![Question edit form after saving an option](screenshots/admin/22-question-edit-after-option1.png)

5. Repeat for each additional option.

   After adding multiple options, the question list shows the updated options count in the **Options** column.

   ![Question list showing 3 options](screenshots/admin/13-questions-list-with-question.png)

> **Note:** The **Label** field is required. Submitting without a label shows the error: *"Label field is required."*

---

## Ordering Options with Weight

The **Weight** field controls display order in API responses. Use it to arrange options intentionally:

- Weight `0` — appears first.
- Weight `1` — appears second.
- Weight `2` — appears third.
- Negative values appear before zero.

When adding multiple options, assign sequential weights (`0`, `1`, `2`, …) to control the order voters see them.

---

## Adding an Image to an Option

Images are optional and allow you to associate a visual with each voting choice (for example, a photo of a candidate or a product image).

1. On the **Add Voting Option** or **Edit Voting Option** form, click **Choose File** in the Image field.
2. Select a PNG, GIF, JPG, JPEG, or WEBP file from your computer.
3. Click **Upload** to upload the file.
4. Fill in the other fields and click **Save**.

The uploaded file is stored permanently in `public://voting-options/`.

---

## Editing an Option

1. Navigate to `/admin/content/voting-questions/{id}/options/{oid}/edit`.

   The **Edit Voting Option** form opens pre-populated with the current values.

   ![Edit Voting Option form with pre-populated values](screenshots/admin/24-edit-option-form.png)

2. Update the fields as needed.
3. Click **Save**.

> **Security note:** The form validates that the option belongs to the question specified in the URL. Accessing option `{oid}` via a different question's URL returns `HTTP 404`, preventing IDOR (Insecure Direct Object Reference) attacks.

---

## Deleting an Option

1. Navigate to `/admin/content/voting-questions/{id}/options/{oid}/delete`.

   A confirmation page appears.

   ![Delete Voting Option confirmation](screenshots/admin/25-delete-option-confirm.png)

2. Click **Delete** to permanently remove the option.

> **Important:** Deleting an option does not automatically remove votes cast for that option. Handle vote cleanup via the [Manage Votes](Admin-Manage-Votes) page before deleting an option that has received votes.

---

## Common Mistakes

**"Label field is required" validation error.**
Enter a value in the Label field before saving.

**Edit or Delete URL returns 404.**
Either the option ID does not exist, or you are using the wrong question ID in the URL. Use the links from the question edit form to navigate to option management pages safely.

**Options appear in the wrong order in API responses.**
Adjust the **Weight** values. Lower weight = higher position in the list.

---

## Next Steps

- [Manage Questions](Admin-Manage-Questions) — create and manage the parent question.
- [Manage Votes](Admin-Manage-Votes) — view and delete votes.
- [Endpoints Reference](Developer-Endpoints) — see how options appear in API responses.
