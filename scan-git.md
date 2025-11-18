# Command Guide: scan-git

The `scan-git` command clones a Git repository branch, tag, or commit for scanning. It uses Git to clone repositories, making it ideal for continually scanning a codebase with minimal file transfer overhead.

> While public repositories can be cloned and analyzed without additional configuration, you'll need to follow the steps in [Git SCM Integration](https://fossid.atlassian.net/servicedesk/customer/kb/view/372703234?source=shareable-url) to analyze Private repositories.

## Usage

To see the Help for the `scan-git` command, execute the following:

```bash
workbench-agent scan-git -h
```

## Usage Examples

### Example 1: Scanning a Branch
```bash
workbench-agent scan-git \
    --project-name my-git-project \
    --scan-name branch-develop \
    --repo-url https://github.com/user/repo.git \
    --git-branch develop
```

### Example 2: Scanning a Tag
```bash
workbench-agent scan-git \
    --project-name my-git-project \
    --scan-name tag-v1.2.3 \
    --repo-url https://github.com/user/repo.git \
    --git-tag v1.2.3
```

### Example 3: Scanning a Commit
```bash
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

To learn what other arguments are available, visit [[Customizing Scan Operations]].
