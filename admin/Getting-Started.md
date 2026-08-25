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

---

## Step 2 — Verify you are logged in

After logging in you will be taken to your user profile page. The admin toolbar at the top of the page confirms you are authenticated.

![Admin dashboard after login](screenshots/admin/02-dashboard.png)

> **Note:** If you do not see the admin toolbar, your account may not have sufficient permissions. Ask a site owner to assign the `administer voting` permission to your role.

---

## Step 3 — Navigate to Voting System Settings

The voting system settings are located under **Admin > Configuration > Content**. You can reach them directly at:

```
http://voting-system.lndo.site/admin/config/content/vs-core
```

You can also navigate there from the admin menu: **Configuration** > **Content** > **Voting System Settings**.

![Voting System Settings form](screenshots/admin/03-settings-enabled.png)

---

## What you can manage from the admin area

| Task | Location |
|------|----------|
| Enable or disable voting globally | `/admin/config/content/vs-core` (see [System Settings](admin/Settings)) |
| View full results for a question (API) | `GET /api/v1/admin/questions/{uuid}/results` (see [Endpoints Reference](developer/Endpoints)) |

> **Note:** Creating and editing questions and options is done directly in the database or via the Drupal entity API. There is no Drupal UI for managing questions in the current version of vs_core.

---

## Next steps

- [System Settings](admin/Settings) — enable or disable voting.
- [Endpoints Reference](developer/Endpoints) — access results via the admin API endpoint.
