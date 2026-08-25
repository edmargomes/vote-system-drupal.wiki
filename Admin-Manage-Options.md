# Manage Options

Options are the answer choices that voters can select (e.g., "Option A", "Option B", "Option C"). They are managed separately from the question itself, one at a time, via a dedicated URL that includes the parent question's ID.

> **Important:** The question edit form does NOT have an embedded section for options. You must use the URL below to add each option individually after creating the question.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- At least one voting question already created (see [Manage Questions](Admin-Manage-Questions)).

---

## Step 1 — Find the question ID

Navigate to the questions list:

```
http://voting-system.lndo.site/admin/content/voting-questions
```

Click **Edit** on the question you want to add options to. The URL in your browser will look like:

```
/admin/content/voting-questions/3/edit
```

The number between `voting-questions/` and `/edit` is the question ID. In this example, the ID is **3**. Write it down — you will need it in the next step.

---

## Step 2 — Open the Add Option form

Navigate to:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/options/add
```

Replace `{id}` with the question ID from Step 1. For example, if the ID is 3:

```
http://voting-system.lndo.site/admin/content/voting-questions/3/options/add
```

The **Add Voting Option** form opens.

---

## Step 3 — Fill in the option fields

| Field | Required | Description |
|-------|----------|-------------|
| **Label** | Yes | The answer text shown to voters (e.g., "Python", "Option A"). Max 255 characters. |
| **Description** | No | Optional extra context for this choice. |
| **Image** | No | Optional image for this choice. Accepted formats: PNG, GIF, JPG, JPEG, WebP. |
| **Weight** | Yes | Controls display order. Lower numbers appear first. Use `0`, `1`, `2`, … for sequential ordering. |

Click **Save**.

Drupal redirects you to the question edit form and confirms **"Voting option saved."**

---

## Step 4 — Repeat for each additional option

To add the next option, navigate to the same URL again:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/options/add
```

Repeat Steps 2–3 for every choice you want to offer. For example, to create a question with four options, you will submit this form four times.

---

## Editing an option

To edit an existing option, you need both the question ID and the option ID. The option ID is visible in the edit link when you are on the question edit page.

Navigate to:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/options/{oid}/edit
```

Update the fields and click **Save**.

---

## Deleting an option

Navigate to:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/options/{oid}/delete
```

Confirm the deletion. The option is permanently removed.

> **Note:** Deleting an option does not remove votes cast for it. Clear those votes first via [Manage Votes](Admin-Manage-Votes) if needed.

---

## Controlling option order

The **Weight** field determines the order options appear in API responses. Assign sequential weights when adding options:

| Weight | Position |
|--------|----------|
| `0` | First |
| `1` | Second |
| `2` | Third |
| `3` | Fourth |

Negative weights appear before zero. Options with the same weight have undefined order.

---

## Common Mistakes

**I can't find where to add options on the question form.**
The question form (Title, Description, Active, Show Results) does not include options. Options are added via a separate URL: `/admin/content/voting-questions/{id}/options/add`.

**The URL returns 404.**
The question ID is wrong. Go back to the questions list, click Edit on the correct question, and read the ID from the URL.

**"Label field is required" validation error.**
Enter a value in the Label field. The form will not save without it.

---

## Next Steps

- [Manage Questions](Admin-Manage-Questions) — create and manage the parent question.
- [Manage Votes](Admin-Manage-Votes) — view and delete votes.
