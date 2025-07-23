# `dw-config-split`

Split config.php into environment-specific configuration files.

## Description

Separates ProcessWire configuration into a base config file and environment-specific overrides. Creates `config-local.php` for development and `config-local-{env}.php` for deployment environments.

Why a separate config-local file? [this is why](https://processwire.com/talk/topic/18719-maintain-separate-configs-for-livedev-like-a-boss/).

## Usage

```bash
ddev dw-config-split [ENV] [--silent]
```

## Options

| Flag       | Description                                    |
| ---------- | ---------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)      |
| `--silent` | Suppress output messages                       |

## What It Does

1. **Salt Generation**: Generates missing userAuthSalt and tableSalt if needed.
2. **Backup Creation**: Creates backup of existing config files.
3. **Deploy Config**: Creates `config-local-{env}.php` for target environment.
3. **Local Config**: Creates `config-local.php` for development environment.
5. **Main Config Update**: Removes database settings from main config.php.
6. **Include Statement**: Adds require statement for config-local.php.
7. **Comment Cleanup**: Removes comments from configuration files.
8. **GitHub Upload**: Uploads generated salts to GitHub environment secrets.

## Requirements

* ProcessWire to be installed first
* GH cli
