# Command Guide: show-results

The `show-results` command retrieves results from an existing Workbench scan. Use it to inspect a scan that was created earlier without uploading new content or starting a new scan.

Results are printed in a human-readable summary. You can also save the collected data as JSON for automation, reporting, or downstream tooling.

`show-results` is read-only: it resolves the target project and scan but does **not** create them. If the scan is still running (KB scan, Dependency Analysis, archive extraction, etc.), the command waits for idle processes before fetching data.

## Usage

To see the Help for the `show-results` command, execute the following:

```bash
workbench-agent show-results -h
```

At least one `--show-*` flag is required. Combine multiple flags to fetch several result types in one run.

## Usage Examples

### Example 1: Show identified licenses

```bash
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-licenses
```

### Example 2: Show all common result types

```bash
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-licenses \
    --show-components \
    --show-dependencies \
    --show-scan-metrics \
    --show-policy-warnings \
    --show-project-policy-warnings \
    --show-vulnerabilities
```

### Example 3: Show raw KB scan matches

Use `--show-matches` when you need the full list of match rows (file path, matched artifact, version, match type, etc.). This corresponds to the Workbench API action `scans.get_results`.

```bash
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-matches
```

> **Note:** `--show-matches` returns raw scanner matches. `--show-components` returns **identified** OSS components after the identification workflow — a different dataset. See **Result Display Options** below.

### Example 4: Show project-level policy warnings

Use `--show-project-policy-warnings` for policy warning aggregates across all scans in the project (`projects.get_policy_warnings_info`). This is separate from `--show-policy-warnings`, which returns counts for a single scan.

```bash
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-project-policy-warnings
```

### Example 5: Save results to JSON

```bash
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-licenses \
    --show-components \
    --result-save-path ./results.json
```

When `--result-save-path` points to a file, all successfully fetched sections are written as a single JSON object. Parent directories are created if needed.

### Example 6: Target by Workbench codes

For CI or integrations that store Workbench codes, use `--project-code` and/or `--scan-code`. See [[Core-Concepts]] for allowed combinations.

```bash
workbench-agent show-results \
    --project-code MY_PROJECT_CODE \
    --scan-code MY_SCAN_CODE \
    --show-licenses \
    --show-vulnerabilities
```

## Targeting a Scan

| Parameter | Description |
|-----------|-------------|
| **--project-name** NAME | Workbench project name. Alias: `--project` |
| **--scan-name** NAME | Workbench scan name. Alias: `--scan` |

The project and scan must already exist. The command fails if either cannot be found.

## Result Display Options

Each `--show-*` flag selects a result type to fetch and display. You can enable any combination.

| Parameter | What it returns |
|-----------|-----------------|
| **--show-licenses** | Unique licenses from identified components (KB), plus unique license identifiers from Dependency Analysis results when DA data is available |
| **--show-components** | Identified OSS components from signature scanning (`get_scan_identified_components`) — name, version, license, and related metadata after identification |
| **--show-matches** | Raw KB scan matches (`get_results`) — per-file match rows including local path, artifact, version, and match type |
| **--show-dependencies** | Components discovered by Dependency Analysis |
| **--show-scan-metrics** | File identification metrics: total files, pending identification, identified, and files without matches |
| **--show-policy-warnings** | Scan-level policy warning counts (identified files and dependencies in this scan) |
| **--show-project-policy-warnings** | Project-level policy warnings aggregated across scans (`projects.get_policy_warnings_info`) — includes affected scan list |
| **--show-vulnerabilities** | Vulnerability summary for components in the scan |

### Licenses vs components vs matches

These three flags are often confused:

| Flag | API | Typical use |
|------|-----|-------------|
| `--show-licenses` | `get_scan_identified_licenses` | License compliance summary |
| `--show-components` | `get_scan_identified_components` | Identified third-party components |
| `--show-matches` | `get_results` | Full raw match list from the KB scanner |

### Scan vs project policy warnings

| Flag | Scope | API | Typical use |
|------|-------|-----|-------------|
| `--show-policy-warnings` | Single scan | `scans.get_policy_warnings_counter` | Warning totals for one scan |
| `--show-project-policy-warnings` | Whole project | `projects.get_policy_warnings_info` | Which scans in the project have policy hits |

## Saving Results

| Parameter | Description |
|-----------|-------------|
| **--result-save-path** PATH | Write collected results to this JSON file |

When saving, the JSON object may contain any of the following keys (only for flags you requested and that fetched successfully):

| JSON key | Source flag |
|----------|-------------|
| `kb_licenses` | `--show-licenses` |
| `kb_components` | `--show-components` |
| `kb_matches` | `--show-matches` |
| `dependency_analysis` | `--show-licenses` or `--show-dependencies` |
| `scan_metrics` | `--show-scan-metrics` |
| `policy_warnings` | `--show-policy-warnings` |
| `project_policy_warnings` | `--show-project-policy-warnings` |
| `vulnerabilities` | `--show-vulnerabilities` |

If a section cannot be fetched (for example, Dependency Analysis was never run), the command prints a warning and continues with the remaining sections.

## Scan Monitoring

Before fetching results, `show-results` waits for in-progress scan operations to finish (KB scan, Dependency Analysis, archive extraction, etc.).

| Parameter | Description |
|-----------|-------------|
| **--scan-number-of-tries** N | Maximum number of status checks before timeout (Default: 960) |
| **--scan-wait-time** SECONDS | Seconds between status checks (Default: 30) |

With defaults, the command can wait up to roughly eight hours for long-running scans. Lower these values in CI if you prefer a faster timeout when a scan is still busy.

## Related Commands

* **[[scan]]**, **[[scan-git]]**, **[[blind-scan]]**, **[[analyze]]** — create or update scan content and run analysis
* **[[evaluate-gates]]** — pass/fail quality gates against scan state (for CI blocking)
* **[[download-reports]]** — download formal Workbench reports (SPDX, CycloneDX, Excel, etc.)
