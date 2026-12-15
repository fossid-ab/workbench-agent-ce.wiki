# Command Guide: evaluate-gates

The `evaluate-gates` command checks scan results against defined quality gates to help enforce compliance requirements in CI/CD pipelines. 

All Gates are checked on every run. Gates can be set to fail with `--fail-on-*` parameters; when set, if a gate fails, the command exits with code 1. 

When running on supported SCMs, adding `--annotate` shows the gate results within the SCM's UI. See [[SCM Annotations]] for details.

## Usage

To see the Help for the `evaluate-gates` command, execute the following:

```bash
workbench-agent evaluate-gates -h
```

## Usage Examples

### Example 1: No failure conditions

In its simplest form, all gates are evaluated in a non-failing mode.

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

### Example 3: Request approvals, then fail on pending or rejected components
```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --request-approvals \
    --fail-on-approval-status pending,rejected
```

## Supported Gates

This section describes each gate in detail and operations that each supports.

### Pending ID Gate

Files in Pending ID point to unidentified open source, either the entire file or its contents. The Pending ID gate checks for files in the Pending ID status.

| Parameter | Description |
|---------|-------------|
| **--fail-on-pending** | Fail the gate if files are 'Pending Identification' |

### License Policy Gate

Project license policies can warn if a component in that project has a concerning license or licenses within a license category. This gate checks for those warnings.

| Parameter | Description |
|---------|-------------|
| **--fail-on-policy** | Fail the gate if the scan has Project Policy warnings |

### Security Vulnerability Gate

Scans might contain vulnerable components, and this gate checks for vulnerabilities.

Vulnerabilities can be suppressed in Workbench by authoring VEX and marking them `not_affected`, `false_positive`, `resolved`, `resolved_with_pedigree` or `fixed`. A vulnerability marked `exploitable` is not suppressed.

| Parameter | Description |
|---------|-------------|
| **--fail-on-vuln-severity** SEVERITY | Fail if vulnerabilities of this severity OR HIGHER are found (Options: critical, high, medium, low) |
| **--ignore-vex** | Count every vulnerability, whatever its VEX state |

### Component Approval Gate

Workbench has a Component Approval workflow whereby Project components are approved or rejected. This gate checks the approval status of the scan's components: its identified components and its dependencies included in reports. 

Requires Workbench 2026.3.0 or later; on older versions the gate is skipped, or fails if `--fail-on-approval-status` is set.

| Parameter | Description |
|---------|-------------|
| **--fail-on-approval-status** STATUSES | Fail if any of the scan's components has one of these approval statuses (comma-separated: pending, rejected, not_requested) |
| **--request-approvals** | Before checking, request approval for the scan's components that have no approval request yet. This can notify approvers. |

A component is `not_requested` until approval is requested for it. If failing on approvals not_requested, users are directed to the project's scan list in Workbench. Alternatively, re-run with `--request-approvals`.

## Saving the gate results

Adding `--gate-result-save-path PATH` writes a JSON with the gate results. With `--annotate`, it is always written, by default to `fossid-gate-results.json.

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --gate-result-save-path fossid-gate-results.json
```

| Parameter | Description |
|---------|-------------|
| **--gate-result-save-path** PATH | Write the gate results JSON to PATH. |

> See [[Gate Results]] for the result file schema.

## Annotations

In Supported SCMs, adding `--annotate` writes the gate results to the SCM's review UI, with links to where each finding is fixed in Workbench. Supported: GitHub Actions and GitLab CI.

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --annotate
```

| Parameter | Description |
|---------|-------------|
| **--annotate** [TARGET] | Annotate the CI's review UI. Bare or `auto`: detect the CI. Or name one: `github` 'gitlab'|
| **--annotation-mode** MODE | `summary` (default): one annotation per gate with findings. `detailed`: add to findings the relevant files and lines (on GitHub, writes a SARIF file for code scanning, on GitLab, a Code Quality entry per finding) |
| **--annotate-path** PATH | Where to write the annotator's output file, such as the SARIF file or the GitLab Code Quality report (default `fossid-code-quality.json`)|

> See [[SCM Annotations]] for more information.
