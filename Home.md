DDEV DeWire is basically a collection of commands for automated ProcessWire deployment and development workflows.

# How-to Guides

- How to [install Processwire](How-to-‐-Install-Processwire#installing-from-zero) from zero
- How to [customize](How-to-‐-Install-Processwire#customizing-your-installation) the Processwire Installer

# Command Overview

## Main

| Command | Description |
| ------- | ----------- |
| [`dewired`](dewired) | Main command that installs ProcessWire and sets up GitHub deployment workflows |
| [`dw-install`](dw-install) | Install and bootstrap ProcessWire project |
| [`dw-deploy`](dw-deploy) | Orchestrate all setup and deployment steps |

## Config

| Command | Description |
| ------- | ----------- |
| [`dw-config-split`](dw-config-split) | Split config.php into environment-specific files |

## GitHub Integration

| Command | Description |
| ------- | ----------- |
| [`dw-gh-env`](dw-gh-env) | Set up GitHub Actions variables and secrets |
| [`dw-gh-workflow`](dw-gh-workflow) | Generate GitHub Actions workflow files |
| [`dw-git-remote`](dw-git-remote) | Initialize git remote and branch setup |

## SSH Key Management

| Command | Description |
| ------- | ----------- |
| [`dw-sshkeys-gen`](dw-sshkeys-gen) | Generate SSH keys for deployment |
| [`dw-sshkeys-install`](dw-sshkeys-install) | Install SSH keys on remote server |

## Deployment

| Command | Description |
| ------- | ----------- |
| [`dw-sync`](dw-sync.md) | Sync files to remote server |
| [`dw-db-import`](dw-db-import) | Import database to remote server |
| [`dw-transform`](dw-transform) | Update folder structure on remote server |

## Utility

| Command | Description |
| ------- | ----------- |
| [`rs`](rs) | Shorcut to Run RockShell commands in web container |


**Coming soon (WIP)**

- Environment template detailed
- Understanding the schema
- .deployignore explained
