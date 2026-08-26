# Local Environment Setup

This page guides developers through setting up the `voting_system` Drupal 11 module on their local machine using Lando. Follow these steps the first time you clone the repository, and refer to the day-to-day commands table for ongoing work.

## Prerequisites

- Docker (Docker Desktop on macOS/Windows, Docker Engine on Linux)
- Lando v3 — https://lando.dev/
- Git

## First-time setup

Clone the repository and run the setup script:

```bash
git clone <repo-url>
cd vote-system-drupal
bash scripts/setup.sh
```

The script does the following in order:

1. Creates `.env` from `.env.example` with a generated hash salt (skips if `.env` already exists).
2. Runs `lando start` to build and start all containers.
3. Runs `lando composer install` to install PHP dependencies.
4. Runs `lando db-import dump/voting_system.sql` to import the initial database.
5. Runs `lando drush deploy -y` to apply configuration and run pending updates.

At the end it prints the site URL and a one-time admin login link.

> **Why not `lando setup-project`?** Lando tooling commands require the Lando runtime to already be running. You cannot use them to start Lando itself. Always run `bash scripts/setup.sh` directly from your terminal for first-time setup.

## Load-test database (optional)

`dump/2000-users.sql` is an alternative snapshot that includes 2,000 pre-created users (`loadtest_user_1` through `loadtest_user_2000`, password `loadtest_pass`) for load testing. Import it instead of the default dump when needed:

```bash
lando db-import dump/2000-users.sql
```

## Day-to-day commands

| Command | What it does |
|---------|-------------|
| `lando start` | Start the environment |
| `lando stop` | Stop the environment |
| `lando drush cr` | Clear Drupal cache |
| `lando drush uli` | Generate one-time login link |
| `lando phpcs` | Check coding standards |
| `lando phpcbf` | Auto-fix style violations |
| `lando phpstan` | Static analysis (level 5) |
| `lando test-unit` | Run Unit test suite |
| `lando test-kernel` | Run Kernel test suite |
| `lando phpunit` | Run all test suites |
| `lando coverage` | Generate HTML coverage report |

## URLs

| Service | URL |
|---------|-----|
| Site | http://voting-system.lndo.site |
| Coverage report | http://coverage.voting-system.lndo.site |

## Resetting the environment

To start fresh (destroys containers and volumes):

```bash
lando destroy -y
bash scripts/setup.sh
```

## Next Steps

- [Authentication](Developer-Authentication) — how API tokens are issued and validated
- [Endpoints Reference](Developer-Endpoints) — full REST API reference
- [Running Tests](Running-Tests) — test suites and how to run them
