# `dw-sshkeys-install`

Register personal and project SSH keys on a remote server and test authentication.

## Description

Installs SSH public keys on the target server and verifies authentication. Handles both personal and project keys, ensuring passwordless SSH access for deployment automation.

## Usage

```bash
ddev dw-sshkeys-install [ENV] [--silent]
```

## Options

| Flag       | Description                                    |
| ---------- | ---------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)      |
| `--silent` | Suppress output messages                       |

## What It Does

1. **Key Detection**: Identifies personal and project SSH keys
2. **Installation Check**: Verifies if keys are already installed
3. **Key Installation**: Copies public keys to remote server's authorized_keys
4. **Authentication Test**: Tests SSH authentication with each key

## SSH Keys Handled

### Personal Key (`~/.ssh/id_ed25519`)
- General purpose authentication
- Used for manual SSH access
- Backup authentication method

### Project Key (`~/.ssh/id_github`)
- Generic deployment key
- Primary authentication for GitHub Actions
