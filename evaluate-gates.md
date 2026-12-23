# Command Guide: evaluate-gates

The `evaluate-gates` command checks scan results against defined quality gates to help enforce compliance requirements in CI/CD pipelines. 

All Gates are checked on every run. Gates can be set to fail with `--fail-on-*` parameters; when set, if a gate fails, the command exits with code 1. 

The command also fails when the scan's latest signature scan or dependency analysis failed or was cancelled, since the results would be incomplete.

Adding `--annotate` shows the gate results in the UI of a supported SCM, or writes them to a file. See [[SCM Annotations]] for details.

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

## Reading the output

The command prints three parts:

- **Gate Evaluation Summary**: each gate, whether it fails the job, and what it found.
- **What fails the job**: the files, components and dependencies behind it, up to 10. Listed when a gate with a `--fail-on-*` option fails.
- **Next Steps**: links to the Workbench pages where to act on it.

```text
Gate Evaluation Summary:
==================================================
Pending files: ❌ fails the job
   7 files have matches to review.
Policy warnings: ❌ fails the job
   1 file and 4 dependencies have policy warnings.
Vulnerabilities: ⚠️ found, not set to fail the job
   3 components have vulnerabilities: 2 high, 1 medium.
Component approvals: ✅ nothing found

What fails the job (9):
 - src/option.js: This file matches commander.js 14.0.1, licensed as MIT.
 - ...

Next Steps:
 🔗 Review Pending IDs in Workbench: https://workbench.example.com/nui/scans/42/audit/pending
 🔗 Review policy warnings in identified files: https://workbench.example.com/nui/scans/42/audit/identified
 🔗 Review policy warnings in dependencies: https://workbench.example.com/nui/scans/42/audit/dependencies
 🔗 Review Vulnerable Components in Workbench: https://workbench.example.com/nui/scans/42/risk-review/security-review
==================================================
Overall Gate Status: ❌ FAILED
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

Workbench checks policies on **identified files** and **dependencies**. A file that is not identified yet has no policy warning, even when `--autoid-file-licenses` found a license in it. Use `--fail-on-pending` as well, so that files with matches are identified first.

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

## Showing or saving what the gates found

`--annotate` shows what the gates found in the CI's review UI, with links to where to act on it in Workbench. It can also write it to a file for other tools. It never changes the gate result.

```bash
# In GitHub Actions or GitLab CI: detected automatically
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --annotate

# Anywhere: write the gate results as JSON
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --annotate json
```

| Parameter | Description |
|---------|-------------|
| **--annotate** [TARGET] | Bare or `auto`: detect the CI. Or name a target: `github`, `gitlab`, `json` or `sarif` |
| **--annotation-mode** MODE | `summary` (default): what each gate found. `detailed`: also each thing that fails the job, with its file and lines |
| **--annotation-file-path** PATH | Where to write the target's file, if it writes one |

> See [[SCM Annotations]] for what each target shows, and [[Gate Results]] for the JSON.
