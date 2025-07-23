# `dw-sshkeys-gen`

Generate personal and project SSH keys if they do not exist.

## Description

Creates SSH key pairs for both personal use and project-specific deployment. Generates ed25519 keys with appropriate comments and stores them in the standard SSH directory.

## Usage

```bash
ddev dw-sshkeys-gen
```

## Options

This command has no additional options (coming soon… or not).

## What It Does

1. **Personal Key Generation**: Creates `~/.ssh/id_ed25519` for personal use
2. **Project Key Generation**: Creates `~/.ssh/id_github` for deployment
3. **Key Validation**: Checks for existing keys to avoid overwriting

## Generated Keys

### Personal Key (`~/.ssh/id_ed25519`)
- Used for general GitHub authentication
- Prompts for email address as comment
- Standard personal SSH key

### Project Key (`~/.ssh/id_github`)
- Used specifically for automated deployments
- Labeled as "Deployment Key"
- Project-specific authentication


## File Structure

After running, creates:
```
~/.ssh/id_ed25519      # Personal private key
~/.ssh/id_ed25519.pub  # Personal public key
~/.ssh/id_github       # Project private key
~/.ssh/id_github.pub   # Project public key
```