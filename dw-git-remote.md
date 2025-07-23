# `dw-git-remote`

Initialize git remote and branch setup for GitHub repository.

## Description

Sets up git remote configuration and initializes repository structure for GitHub integration. Handles remote URL configuration, branch setup, and SSH authentication.

## Usage

```bash
ddev dw-git-remote [ENV] [--lazy] [--silent]
```

## Options

| Flag       | Description                                 |
| ---------- | ------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)   |
| `--lazy`   | Skip confirmations and auto-accept prompts  |
| `--silent` | Suppress output messages                    |

## What It Does

1. **Remote Setup**: Configures git remote origin with SSH URL
3. **Branch Initialization**: Sets up main branch if missing
4. **SSH Authentication**: Tests and configures SSH key authentication
5. **Upstream Tracking**: Configures branch tracking relationships
