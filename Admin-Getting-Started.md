# Getting Started

This page is for site administrators who need to manage the voting system through the Drupal back-end. It covers logging in and finding the voting system administration area.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- The `vs_core` module enabled on the site.
- The Lando environment running locally (`lando start`), or access to the production URL.

---

## Step 1 — Log in to Drupal

Navigate to the Drupal login page:

```
http://voting-system.lndo.site/user/login
```

Enter your username and password, then click **Log in**.

![Drupal login page](screenshots/admin/01-login.png)

> **Note:** If you do not see the admin toolbar, your account may not have sufficient permissions. Ask a site owner to assign the `administer voting` permission to your role.

---

## Step 2 — Navigate to Voting Questions

After logging in, go to:

```
http://voting-system.lndo.site/admin/content
```

Click the **Voting Questions** tab in the local task bar at the top of the page. This tab is only visible to users with the `administer voting` permission.

> **Note:** The tab takes you to `/admin/content/voting-questions`, the main list of all voting questions. You can also navigate there directly via that URL. The list page includes an **+ Add voting question** button at the top, which takes you straight to the question creation form.

---

## What you can manage from the admin area

The `vs_core` module provides a full Drupal administration interface for managing all voting content.

| Task | Location |
|------|----------|
| Manage user accounts and approvals | `/admin/people` — see [Managing Users](Admin-Manage-Users) |
| Enable or disable voting globally | `/admin/config/content/vs-core` |
| List all voting questions | `/admin/content/voting-questions` |
| Create a new question | `/admin/content/voting-questions/add` |
| Edit a question | `/admin/content/voting-questions/{id}/edit` |
| Delete a question | `/admin/content/voting-questions/{id}/delete` |
| Manage options inline | (no dedicated URL; done inside the question edit form) |
| View and delete votes for a question | `/admin/content/voting-questions/{id}/votes` |
| View vote results for a question | `/admin/content/voting-questions/{id}/results` |

---

## Next steps

- [Manage Questions](Admin-Manage-Questions) — create, edit, and delete voting questions.
- [Manage Options](Admin-Manage-Options) — add and manage voting options inline.
- [Manage Votes](Admin-Manage-Votes) — view and bulk-delete votes.
- [Results](Admin-Results) — view vote breakdowns per question.
- [System Settings](Admin-Settings) — enable or disable voting globally.
- [Endpoints Reference](Developer-Endpoints) — access results via the admin API endpoint.
