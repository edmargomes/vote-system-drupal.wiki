# System Settings

The Voting System Settings page provides a single global control: enabling or disabling all voting activity on the site. This page is for administrators who need to suspend voting temporarily — for example, during maintenance or at the end of a voting period.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- You are already logged in (see [Getting Started](admin/Getting-Started)).

---

## Reaching the settings page

Navigate to:

```
http://voting-system.lndo.site/admin/config/content/vs-core
```

Or follow the path in the admin menu: **Configuration** > **Content** > **Voting System Settings**.

---

## The settings form

The form contains a single option:

**Voting enabled** — a checkbox that controls whether the voting API is active.

![Settings form with voting enabled](screenshots/admin/03-settings-enabled.png)

| Checkbox state | API behaviour |
|----------------|--------------|
| Checked (enabled) | `GET /api/v1/questions`, `GET /api/v1/questions/{uuid}`, and `POST /api/v1/questions/{uuid}/vote` return normal responses. |
| Unchecked (disabled) | All three endpoints return `HTTP 403` with `{"error": "voting_disabled", ...}`. |

> **Note:** The admin results endpoint `GET /api/v1/admin/questions/{uuid}/results` is **not** affected by this setting. Administrators can always retrieve results regardless of whether voting is enabled.

---

## Disabling voting

1. Navigate to the settings page.
2. Uncheck **Voting enabled**.

   ![Settings form with voting disabled](screenshots/admin/04-settings-disabled.png)

3. Click **Save configuration**.

After saving, any voter who calls the API will receive:

```json
{
  "error": "voting_disabled",
  "message": "Voting is currently disabled."
}
```

---

## Re-enabling voting

1. Navigate to the settings page.
2. Check **Voting enabled**.
3. Click **Save configuration**.

A green status message confirms the change was saved.

![Settings form after saving](screenshots/admin/05-settings-saved.png)

---

## Common mistakes

**I disabled voting but voters are still getting 200 responses.**

Drupal may have cached the config. Run `lando drush cr` to clear the cache, or navigate to **Administration > Configuration > Development > Performance** and click **Clear all caches**.

**The settings page returns "Access denied".**

Your user account does not have the `administer voting` permission. Ask a site owner to assign the `Administrator` role or the specific `administer voting` permission to your account.

**I cannot find the page in the admin menu.**

Ensure the `vs_core` module is enabled: go to **Administration > Extend** and search for "VS Core". If it is not enabled, check the box and click **Install**.

---

## Next steps

- [Getting Started](admin/Getting-Started) — log in and navigate to the admin area.
- [Endpoints Reference](developer/Endpoints) — full API reference including error responses.
