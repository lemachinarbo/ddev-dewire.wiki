# `dw-transform`

Update environment folder structure on the remote server.

## Description

Executes post-deployment transformations on the remote server using RockShell to create this structure:

```bash
/path/to/your/site/
  ├── current -> release-1      # Symlink to current release
  ├── release-1                 # Current release
      └── public
          ├── wire
          └── site
  └── shared/                   # Shared files (uploads, logs, etc)
      ├── site/assets/files/
      └── site/config-local.php
```
[Credits: baumrock.com](https://www.baumrock.com/en/processwire/modules/rockmigrations/docs/deploy/#prepare-the-server)

## Usage

```bash
ddev dw-transform [ENV] [--silent] [--lazy]
```

## Options

| Flag       | Description                                 |
| ---------- | ------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)   |
| `--silent` | Suppress output messages                    |
| `--lazy`   | Skip confirmations and use lazy mode        |

## What It Does

1. **Remote Transform**: Executes RockShell transform command on remote server
2. **Permission Setting**: Updates file and directory permissions