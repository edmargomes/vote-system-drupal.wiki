# CMS Vote Flow

The CMS voter interface lets authenticated Drupal users browse open questions and cast votes directly in the browser, without using the REST API. It is intended for site members who have a Drupal account.

## Prerequisites

- A Drupal user account. Anonymous users are redirected to the login page.
- The `vote` permission is required to submit a vote. No specific permission beyond being logged in is needed to view the question list.
- Voting must be globally enabled (see [System Settings](Admin-Settings)).

---

## Step 1 — View open questions

Navigate to:

```
http://voting-system.lndo.site/vote
```

A list of active, open questions appears. Each question shows its title, description, and a link to the detail page.

![CMS question list showing open questions](screenshots/admin/60-cms-question-list.png)

Key behaviours on this page:

- If the current user has already voted on a question, a **Voted** badge is displayed next to that question's title.
- Questions whose `closes_at` timestamp has passed are filtered out and do not appear.
- If voting is globally disabled by an administrator, a message is shown and no questions are listed.

---

## Step 2 — Open a question

Click a question title to open the detail page at `/vote/{uuid}`.

The page shows:

- The question title and description.
- A form with one radio button per option.

![CMS question detail page with vote form](screenshots/admin/61-cms-question-detail.png)

If the current user has already voted on this question, the vote form is replaced by a confirmation message showing which option they selected.

If the question is closed (`closes_at` is in the past), a "This question is closed" message is shown instead of the vote form.

---

## Step 3 — Cast a vote

1. Select an option using the radio buttons.
2. Click **Vote**.

The page reloads showing a success message confirming your vote was recorded.

If "Show results to voters" is enabled on the question, current vote tallies are displayed after a successful vote.

---

## Restrictions

| Restriction | Behaviour |
|------------|-----------|
| One vote per user per question | Enforced by the database unique constraint on `(uid, question_id)`. Attempting to vote twice returns an error. |
| Closed question | The vote form is hidden. A "This question is closed" message is shown. |
| Voting globally disabled | The question list shows a message. No questions appear and no votes can be cast. |
| Missing `vote` permission | Submitting the vote form is blocked. The user can view the list but cannot vote. |

---

## Next Steps

- [Manage Questions](Admin-Manage-Questions) — manage the questions that voters see here.
- [System Settings](Admin-Settings) — enable or disable voting globally.
