DDEV DeWired is basically a collection of commands for automated ProcessWire deployment and development workflows.

# Command Overview

## Main Commands

| Command | Description |
| ------- | ----------- |
| [`dewired`](dewired) | Main command that installs ProcessWire and sets up GitHub deployment workflows |
| [`dw-install`](dw-install) | Install and bootstrap ProcessWire project |
| [`dw-deploy`](dw-deploy) | Orchestrate all setup and deployment steps |

## Configuration Commands

| Command | Description |
| ------- | ----------- |
| [`dw-config-split`](dw-config-split) | Split config.php into environment-specific files |

## GitHub Integration Commands

| Command | Description |
| ------- | ----------- |
| [`dw-gh-env`](dw-gh-env) | Set up GitHub Actions variables and secrets |
| [`dw-gh-workflow`](dw-gh-workflow) | Generate GitHub Actions workflow files |
| [`dw-git-remote`](dw-git-remote) | Initialize git remote and branch setup |

## SSH Key Management Commands

| Command | Description |
| ------- | ----------- |
| [`dw-sshkeys-gen`](dw-sshkeys-gen) | Generate SSH keys for deployment |
| [`dw-sshkeys-install`](dw-sshkeys-install) | Install SSH keys on remote server |

## Deployment Commands

| Command | Description |
| ------- | ----------- |
| [`dw-sync`](dw-sync.md) | Sync files to remote server |
| [`dw-db-import`](dw-db-import) | Import database to remote server |
| [`dw-transform`](dw-transform) | Update folder structure on remote server |

## Utility Commands

| Command | Description |
| ------- | ----------- |
| [`rs`](rs) | Shorcut to Run RockShell commands in web container |


**Coming soon (WIP)**

- Environment template
- How-to guides
