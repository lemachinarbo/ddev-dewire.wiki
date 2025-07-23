# `dw-sync`

Sync files to the selected environment's server using rsync.

## Description

Deploys local files to remote server using rsync with environment-specific configuration. Handles configuration file management, safety checks, and deployment optimization.

## Usage

```bash
ddev dw-sync [ENV] [--silent] [--lazy]
```

## Options

| Flag       | Description                                 |
| ---------- | ------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)   |
| `--silent` | Suppress output messages                    |
| `--lazy`   | Skip confirmations and auto-accept prompts |

## What It Does

1. **Safety Verification**: Performs deployment path safety checks
2. **Directory Validation**: Checks source directories exist
3. **Htaccess Update**: Updates .htaccess for environment-specific rules
4. **Config Management**: Backs up and prepares configuration files
5. **Rsync Deployment**: Synchronizes files to remote server
6. **Config Restoration**: Restores original configuration files


### Exclusions
- `.env` file (sensitive environment variables)
- `tmp_config_backup/` directory
- Files listed in `.deployignore`


## .deployignore

The `.deployignore` file lets you specify files and directories to exclude from deployment when using `dw-sync`. It uses rsync's pattern matching rules:

- Patterns are relative to the project root.
- A pattern starting with `/` matches only at the root (e.g. `/vendor`).
- A pattern without `/` matches at any depth (e.g. `vendor` matches anywhere).
- A pattern ending with `/` matches directories only.
- Common exclusions include development files, git metadata, and configuration folders.

Example:
```
.vscode
.ddev
.git/
.gitignore
.github/
```


## Htaccess Management

Updates the `.htaccess` file to set the correct `Options` directive for symlink handling, based on your environment configuration:

- Sets `Options +FollowSymLinks` or `Options +SymLinksIfOwnerMatch` as required
- Comments out the unused symlink option

This helps prevent annoying 500 Internal Server Error caused by incorrect symlink settings.

