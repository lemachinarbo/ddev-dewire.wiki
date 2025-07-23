# `dw-gh-workflow`

Generates GitHub Actions workflow YAML files for automated deployments.

## Description

Links branches to environments for deployment automation and creates a workflow file that triggers the deployment when your code is pushed to that branch. 

## Usage

```bash
ddev dw-gh-workflow [ENV] [--silent]
```

## Options

| Flag       | Description                                    |
| ---------- | ---------------------------------------------- |
| `ENV`      | Environment name (e.g. `PROD`, `STAGING`)      |
| `--silent` | Suppress output messages                       |

## What It Does

1. **Repository Access**: Verifies access to GitHub repository
2. **Branch Discovery**: Fetches available branches from remote repository
3. **Branch Selection**: Allows selection of existing branch or creation of new branch
4. **Workflow Generation**: Creates GitHub Actions workflow file from template
5. **Branch Linking**: Links selected branch to target environment

## Generated Files

Creates workflow file at:
```
.github/workflows/{env}.yaml
```

Where `{env}` is the lowercase environment name.


## Requirements

* GitHub CLI authenticated
* Your `.env` file with the required variables/secrets
