# Results

The Results page shows a bar-chart-style breakdown of votes per option for a specific voting question. It is available to any user with the `administer voting` permission.

## Prerequisites

- A Drupal user account with the `administer voting` permission.
- At least one voting question exists (see [Manage Questions](Admin-Manage-Questions)).

---

## How to reach the Results page

From the questions list at `/admin/content/voting-questions`, click **Results** in the Actions column for the question you want to inspect.

Alternatively, navigate directly to:

```
http://voting-system.lndo.site/admin/content/voting-questions/{id}/results
```

Replace `{id}` with the integer question ID.

![Admin results page showing vote breakdown per option](screenshots/admin/50-admin-results.png)

---

## Reading the Results page

The page displays:

- **Question title** at the top.
- **Total vote count** — the sum of all votes cast for this question.
- **Per-option breakdown** — each option is listed with its vote count and percentage shown as a visual bar.
- Options with zero votes appear in the list with 0 votes and 0%.
- A **Back to questions list** link at the bottom for easy navigation.

---

## Relationship to "Show results to voters"

This admin page **always** shows results, regardless of whether the question has "Show results to voters" enabled. The `show_results` flag only controls what the public API and CMS voter interface return to voters after they cast a vote. Administrators always have full visibility.

---

## Relationship to the API

The same data is available programmatically via:

```
GET /api/v1/admin/questions/{uuid}/results
```

See [Endpoints Reference](Developer-Endpoints) for the full request format and response schema.

---

## Next Steps

- [Manage Questions](Admin-Manage-Questions) — manage the question whose results you are viewing.
- [Endpoints Reference](Developer-Endpoints) — access results programmatically via the admin API endpoint.
