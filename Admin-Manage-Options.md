# Manage Options

Options are the answer choices that voters can select (e.g., "Python", "JavaScript", "Option A"). They are managed inline on the question edit form — there is no separate "Add Option" URL for typical use.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- At least one voting question already created (see [Manage Questions](Admin-Manage-Questions)).

---

## Opening the Options section

Navigate to the question edit form:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/edit
```

Replace `{id}` with the integer question ID (visible in the URL when you click **Edit** on the questions list).

Below the main fields (Title, Description, Active, Show results to voters, Closes at) there is an **Options** fieldset containing all current options for the question.

![Question edit form showing the inline Options section](screenshots/admin/23-question-edit-with-options.png)

---

## Adding an option

1. In the **Options** section, click **Add option**.
2. A new row appears in the options table with **Label**, **Description**, and **Weight** fields.
3. Fill in the **Label** (required) and optionally the **Description**.
4. Click **Save** to save the question and its options together.

> **Note:** You can click **Add option** multiple times before saving to add several options at once.

---

## Editing an option

On the question edit form, locate the option row you want to update. Edit the **Label** or **Description** fields inline, then click **Save**.

---

## Reordering options

Drag the handle at the left edge of each option row to change the display order. The **Weight** column updates automatically as you drag. Click **Save** to persist the new order.

Options are displayed to voters in ascending weight order (lowest weight first).

---

## Removing an option

Click **Remove** on the option row, then click **Save**.

> **Important:** If the option has existing votes, removal is blocked with an error message: *"This option cannot be deleted because it has existing votes. Delete the votes first."* Go to the [Votes page](Admin-Manage-Votes) and delete the relevant votes, then return to remove the option.

---

## Note on legacy URLs

The routes `/admin/content/voting-questions/{id}/options/add`, `.../options/{oid}/edit`, and `.../options/{oid}/delete` still exist in the routing table as internal implementation details. They should not be used manually. Use the inline Options section on the question edit form instead.

---

## Next Steps

- [Manage Questions](Admin-Manage-Questions) — create and manage the parent question.
- [Manage Votes](Admin-Manage-Votes) — view and delete votes.
