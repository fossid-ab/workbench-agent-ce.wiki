# Command Guide: evaluate-gates

The `evaluate-gates` command checks scan results against defined quality gates. 

This is helpful for enforcing compliance requirements in CI/CD pipelines and blocking builds that don't meet your organization's policies.

## Usage

To see the Help for the `evaluate-gates` command, execute the following:

```bash
workbench-agent evaluate-gates -h
```

## Usage Examples

### Example 1: - No Failure conditions
```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan
```

### Example 2: Fail if any files are Pending Identification
```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending
```

## Customizing Failing Gates

By default, all gates are evaluated in a non-failing mode. To fail a pipeline in case any gates fail, add the corresponding parameters:

| Parameter | Description |
|---------|-------------|
| **--fail-on-vuln-severity** SEVERITY | Fail if vulnerabilities of this severity OR HIGHER are found (Options: critical, high, medium, low) |
| **--fail-on-pending** | Fail the gate if any files are found in the 'Pending Identification' state |
| **--fail-on-policy** | Fail the gate if any policy violations are found |

The command returns a non-zero exit code if any gates fail, making it perfect for automated quality checks.
