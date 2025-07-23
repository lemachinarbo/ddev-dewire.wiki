# `dw-gh-env`

Automates setup of GitHub Actions repository variables and secrets for deployment.

## Description

Configures GitHub repository by creating the environments variables and secrets required for automated deployments.

## Usage

```bash
ddev dw-gh-env [ENV] [--silent] [--debug]
```

## Options

| Flag       | Description                               |
| ---------- | ----------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`) |
| `--silent` | Suppress output messages                  |
| `--debug`  | Enable detailed debug output              |

## What It Does

1. **Authentication Check**: Verifies GitHub CLI authentication
2. **Repository Access**: Confirms access to target repository
3. **Known Hosts Setup**: Generates SSH known_hosts for server connection
4. **Environment Creation**: Creates GitHub environments if they don't exist
5. **Variable Upload**: Uploads repository and environment variables
6. **Secret Upload**: Uploads sensitive data as GitHub secrets

## Requirements

* Repo access
* GitHub CLI to be installed and authenticated
* Your `.env` file with the required variables/secrets

