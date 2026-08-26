# Managing Users

This page is for site administrators who need to manage user accounts. The site is configured with administrator-approved registration (`visitors_admin_approval`), which means visitors can create accounts but cannot log in until an administrator explicitly approves them. Only approved users with the `vote` permission can access the voting features.

## Prerequisites

- A Drupal administrator account (uid 1, or a user with the `administer users` permission).
- The Lando environment running locally (`lando start`), or access to the production URL.

---

## How Registration Works

When a visitor arrives at the site, they are redirected to `/user/login`. The login page presents three tabs: **Log in**, **Create new account**, and **Reset your password**.

The self-registration flow:

1. Visitor clicks **Create new account** and fills in username, email, and password.
2. The account is created in a **blocked (pending)** state — the user cannot log in yet.
3. The user receives an email confirming their account is pending approval.
4. The administrator receives an email notification that a new account is awaiting approval.
5. The administrator navigates to `/admin/people` and approves (unblocks) the account.
6. The administrator assigns a role with the `vote` permission to the user.
7. The user can now log in and cast votes.

> **Note:** Skipping step 6 means the user can log in but will receive a 403 Forbidden response when attempting to vote. Always assign the appropriate role after approving an account.

---

## Approving a Pending Account

Pending accounts appear in `/admin/people` with a **Blocked** status.

### Option A — Edit the individual account

1. Go to `http://voting-system.lndo.site/admin/people`.
2. Locate the account with status **Blocked**.
3. Click the username to open the account profile.
4. Click **Edit** in the local task bar.
5. In the **Status** field, select **Active**.
6. Click **Save**.

### Option B — Bulk unblock (recommended for multiple accounts)

1. Go to `http://voting-system.lndo.site/admin/people`.
2. Check the checkbox next to each user you want to approve.
3. In the **Action** dropdown at the bottom of the page, select **Unblock the selected user(s)**.
4. Click **Apply to selected items**.

![People list at /admin/people showing user accounts with their status and the bulk action toolbar](screenshots/admin/70-admin-people-list.png)

![Bulk action dropdown on /admin/people with "Unblock the selected user(s)" option visible](screenshots/admin/71-admin-people-bulk-action.png)

> **Tip:** Use the **Status** filter at the top of the people list and set it to **Blocked** to quickly see all accounts awaiting approval.

---

## Assigning the Vote Permission

After approving an account, make sure the user has a role that grants the `vote` permission. Without it, the user cannot access the voting endpoints or the `/vote` CMS page.

### Check which roles have the `vote` permission

Go to `/admin/people/permissions` and search for `vote` in the permission list to see which roles include it.

Alternatively, go to `/admin/people/roles` to view all roles and their associated permissions.

### Assign a role to an individual user

1. Go to `/admin/people`, find the user, and click **Edit**.
2. Scroll to the **Roles** section.
3. Check the box next to the role that has the `vote` permission.
4. Click **Save**.

### Assign a role in bulk

1. Go to `/admin/people`.
2. Check the checkboxes next to the users you want to update.
3. In the **Action** dropdown, select **Add the [Role name] role to the selected user(s)**.
4. Click **Apply to selected items**.

---

## Creating Accounts Manually (Admin)

Administrators can bypass self-registration and create active accounts directly, which is useful for staff accounts or test users.

1. Go to `http://voting-system.lndo.site/admin/people/create`.
2. Fill in **Username**, **Email address**, and **Password**.
3. Set **Status** to **Active** — this skips the pending-approval state.
4. In the **Roles** section, assign a role with the `vote` permission.
5. Click **Create new account**.

The user can log in immediately without any approval step.

---

## Blocking a User

To revoke a user's access without deleting their account or their existing votes:

1. Go to `http://voting-system.lndo.site/admin/people`.
2. Find the user and click **Edit**.
3. Set **Status** to **Blocked**.
4. Click **Save**.

The user will be unable to log in. Their previously cast votes remain intact in the database.

---

## Important Notes

- **Do not** create a Drupal user with username `wrong` and password `credentials`. This combination is hardcoded as an invalid credential pair in the Postman collection error-case tests. Using it as a real account will cause those tests to behave unexpectedly.
- The administrator account (uid 1) always has full access regardless of which roles or permissions are assigned.
- The `vote` permission is defined by the `voting_system` module. If it does not appear in the permissions list, verify the module is enabled at `/admin/modules`.

---

## Next Steps

- [Getting Started](Admin-Getting-Started) — overview of the admin area and navigation.
- [Manage Questions](Admin-Manage-Questions) — create and manage voting questions.
- [System Settings](Admin-Settings) — enable or disable voting globally.
- [Developer Authentication](Developer-Authentication) — how the API token system works for authenticated vote submissions.
