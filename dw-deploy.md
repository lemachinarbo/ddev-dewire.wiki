# `dw-deploy`

Orchestrates all setup and deployment steps for DeWired environments.

## Description

Guides you through the complete setup process for automated deployments (your [only job](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExNGo4bG5jNzVndnN6bHB0OGw2ZzV1Zmw0YzZ5MWFzNWo4eHl1dmk0ZCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l41lUJ1YoZB1lHVPG/giphy.gif) is to say yes or no). 

The script Handles the SSH keys, GitHub Actions, workflows, configuration, and initial deployment.

## Usage

```bash
ddev dw-deploy [ENV] [--lazy] [--silent]
```

## Options

| Flag       | Description                                 |
| ---------- | ------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)   |
| `--lazy`   | Skip confirmations and auto-accept prompts  |
| `--silent` | Suppress output messages                    |

## What It Does

### Requirements Check
1. **Tools**: Checks Bash version and GitHub CLI
2. **Environment**: Validates GitHub repo and SSH keys
3. **SSH Keys**: Creates SSH keys if missing

### Setup Steps
1. **Git Remote Setup**: Initializes repository and remote connections
2. **SSH Key Installation**: Installs keys on target server for passwordless access
3. **GitHub Actions Setup**: Configures repository secrets and variables
4. **Workflow Generation**: Creates GitHub Actions workflow files
5. **Config File Setup**: Splits configuration for environment-specific settings
6. **File Synchronization**: Deploys files to target server
7. **Database Import**: Imports local database to remote server
8. **Transform**: Updates folder structure and permissions on remote server

