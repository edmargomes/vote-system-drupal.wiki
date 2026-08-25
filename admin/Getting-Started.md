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

## What you can manage from the admin area

The `vs_core` module provides a full Drupal administration interface for managing all voting content.

| Task | Location |
|------|----------|
| Enable or disable voting globally | `/admin/config/content/vs-core` |
| List all voting questions | `/admin/content/voting-questions` |
| Create a new question | `/admin/content/voting-questions/add` |
| Edit a question | `/admin/content/voting-questions/{id}/edit` |
| Delete a question | `/admin/content/voting-questions/{id}/delete` |
| Add an option to a question | `/admin/content/voting-questions/{id}/options/add` |
| Edit an option | `/admin/content/voting-questions/{id}/options/{oid}/edit` |
| Delete an option | `/admin/content/voting-questions/{id}/options/{oid}/delete` |
| View and delete votes for a question | `/admin/content/voting-questions/{id}/votes` |

---

## Next steps

- [Manage Questions](admin/Manage-Questions) — create, edit, and delete voting questions.
- [Manage Options](admin/Manage-Options) — add and manage voting options.
- [Manage Votes](admin/Manage-Votes) — view and bulk-delete votes.
- [System Settings](admin/Settings) — enable or disable voting globally.
- [Endpoints Reference](developer/Endpoints) — access results via the admin API endpoint.
