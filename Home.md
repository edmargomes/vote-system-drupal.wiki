# Voting System — Wiki

Welcome to the `vote-system-drupal` wiki. This site documents the **vs_core** Drupal 11 module, which implements a poll/voting system with a REST API, an admin configuration interface, inline options management, and a CMS voter interface for authenticated Drupal users.

## Who is this wiki for?

- **Developers** building or integrating with the voting API.
- **Administrators** managing the Drupal back-end.

## Sections

### Developer (API)

| Page | Description |
|------|-------------|
| [Authentication](Developer-Authentication) | How Basic Auth works with the API and how to obtain credentials. |
| [Endpoints Reference](Developer-Endpoints) | Full reference for all REST API endpoints. |
| [Vote Flow](Developer-Vote-Flow) | End-to-end flow for casting a vote, including error paths. |
| [Entity Schema](Developer-Entity-Schema) | Database tables and field definitions for the three content entities. |
| [Service Layer](Developer-Service-Layer) | Internal PHP services and how to use them in custom code. |

### Admin (Drupal Interface)

| Page | Description |
|------|-------------|
| [Getting Started](Admin-Getting-Started) | How to log in and navigate to voting system administration. |
| [Manage Questions](Admin-Manage-Questions) | Create, edit, and delete voting questions including the inline options section. |
| [Manage Options](Admin-Manage-Options) | Manage voting options inline on the question edit form. |
| [Manage Votes](Admin-Manage-Votes) | View and bulk-delete votes for a question. |
| [Results](Admin-Results) | View a bar-chart-style vote breakdown for a specific question. |
| [System Settings](Admin-Settings) | How to enable or disable voting globally via the admin form. |

### CMS (Voter Interface)

| Page | Description |
|------|-------------|
| [CMS Vote Flow](Admin-CMS-Vote-Flow) | How authenticated Drupal users browse open questions and cast votes in the browser. |

## Environment quick reference

```bash
lando start          # start the local environment
lando drush cr       # clear Drupal cache
lando test-contract  # run API contract tests
lando test-integration # run integration tests
```

Site URL: http://voting-system.lndo.site
