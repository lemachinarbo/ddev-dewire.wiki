# `dw-install`

Install and bootstrap a ProcessWire project inside your DDEV environment.

## Description

Installs ProcessWire using settings from your `.env` file or installer defaults if no `.env` file exists. Handles initial setup, including configuration, dependencies, and optional DDEV restart.

## Usage

```bash
ddev dw-install [--silent] [--debug] [--no-restart]
```

## Options

| Flag           | Description                   |
| -------------- | ----------------------------- |
| `--silent`     | Suppress output               |
| `--debug`      | Enable detailed debug logging |
| `--no-restart` | Skip automatic DDEV restart   |

## What It Does

1. **Variables loading**: Reads configuration values from `.env` or uses installer defaults.
2. **DDEV Configuration**: Updates DDEV config to use `public` docroot and `apache-fpm`.
3.  **DDEV Restart**: Restarts DDEV (unless `--no-restart` is passed).
4. **File Initialization**: Copies template files (`.gitignore`, `.env.example`, `composer.json`).
5. **Git Initialization**: Sets up git repository if not already initialized.
6. **Composer**: Installs Composer dependencies.
7. **RockShell**: Adds RockShell submodule.
8. **ProcessWire**: Installs ProcessWire via RockShell installer.
9. **Rockmigrations**: Installs and configures RockMigrations module.
10. **Database Backup**: Creates initial database backup.
11. **Cleanup**: Removes unnecessary (to me…) ProcessWire files.

## Environment Variables

The installer can run without an `.env` file, using sensible defaults. If `.env` exists, it will use those settings.
