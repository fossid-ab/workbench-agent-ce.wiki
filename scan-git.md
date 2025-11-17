# Command Guide: scan-git

Clone and scan Git repositories directly from source control.

## Description

The `scan-git` command clones a Git repository and scans it in FossID Workbench. This command supports scanning specific branches, tags, or commits, making it ideal for CI/CD integration and automated compliance workflows.

Instead of manually cloning a repository and using the `scan` command, `scan-git` handles the entire process in a single step.

## Usage

To see the Help for the `scan-git` command, execute the following:

```bash
workbench-agent scan-git -h
```

### Usage Examples

```bash
# Example - scan a branch
workbench-agent scan-git \
    --project-name my-git-project \
    --scan-name branch-develop \
    --repo-url https://github.com/user/repo.git \
    --git-branch develop

# Example - scan a tag
workbench-agent scan-git \
    --project-name my-git-project \
    --scan-name tag-v1.2.3 \
    --repo-url https://github.com/user/repo.git \
    --git-tag v1.2.3

# Example - scan a commit
workbench-agent scan-git \
    --project-name my-project \
    --scan-name commit-abc123def456 \
    --repo-url https://github.com/user/repo.git \
    --commit abc123def456

```

## Adjusting Git Clone Settings

These parameters control how the Git repository is cloned and which reference to scan.

### Repository and Reference

| Parameter | Description |
|---------|-------------|
| **--git-url** URL | URL of the Git repository to scan (Required) |
| **--git-depth** DEPTH | Specify clone depth for shallow clones (Optional) |

### Git Reference Selection

**Note:** Exactly one of these options must be specified:

| Parameter | Description |
|---------|-------------|
| **--git-branch** BRANCH | The git branch to scan |
| **--git-tag** TAG | The git tag to scan |
| **--git-commit** COMMIT | The git commit to scan |

## Customizing the Scan Operation

To learn what other arguments are available, visit [[Customizing-Scan-Operations]].
