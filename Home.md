# Voting System — Wiki

Welcome to the `vote-system-drupal` wiki. This site documents the **vs_core** Drupal 11 module, which implements a poll/voting system with a REST API and an admin configuration interface.

## Who is this wiki for?

- **Developers** building or integrating with the voting API.
- **Administrators** managing the Drupal back-end.

## Sections

### Developer (API)

| Page | Description |
|------|-------------|
| [Authentication](developer/Authentication) | How Basic Auth works with the API and how to obtain credentials. |
| [Endpoints Reference](developer/Endpoints) | Full reference for all REST API endpoints. |
| [Vote Flow](developer/Vote-Flow) | End-to-end flow for casting a vote, including error paths. |
| [Entity Schema](developer/Entity-Schema) | Database tables and field definitions for the three content entities. |
| [Service Layer](developer/Service-Layer) | Internal PHP services and how to use them in custom code. |

### Admin (Drupal Interface)

| Page | Description |
|------|-------------|
| [Getting Started](admin/Getting-Started) | How to log in and navigate to voting system administration. |
| [System Settings](admin/Settings) | How to enable or disable voting globally via the admin form. |

## Environment quick reference

```bash
lando start          # start the local environment
lando drush cr       # clear Drupal cache
lando test-contract  # run API contract tests
lando test-integration # run integration tests
```

Site URL: http://voting-system.lndo.site
