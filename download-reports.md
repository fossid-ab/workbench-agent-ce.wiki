# Command Guide: download-reports

The `download-reports` command downloads reports from Workbench. Reports can be generated in various formats including Excel, SPDX, and CycloneDX.

This command is useful for accessing reports interactively or saving Workbench reports as build artifacts in CI/CD.

## Usage

To see the Help for the `download-reports` command, execute the following:

```bash
workbench-agent download-reports -h
```

## Usage Examples

### Example 1: Download all Project reports
```bash
workbench-agent download-reports \
    --project-name my-project \
    --scan-name my-scan \
    --report-scope project
```

### Example 2: Download all Scan reports
```bash
workbench-agent download-reports \
    --project-name my-project \
    --scan-name my-scan \
    --report-scope scan
```

### Example 3: Download scan SPDX and Excel reports to a custom path
```bash
workbench-agent download-reports \
    --project-name my-project \
    --scan-name my-scan \
    --report-scope scan \
    --report-type spdx,xlsx \
    --report-save-path ./reports
```

## Report Configuration

| Parameter | Description |
|---------|-------------|
| **--report-scope** SCOPE | Scope of the report (Options: scan, project; Default: scan) |
| **--report-type** TYPE | Report types to generate and download. Multiple types can be comma-separated. If not specified, all available report types for the chosen scope will be downloaded (Default: ALL) |
| **--report-save-path** PATH | Output directory for reports (Default: current directory) |

## Report Generation Options

These options control what content is included in the generated reports.

### Content Filtering

| Parameter | Description |
|---------|-------------|
| **--selection-type** TYPE | Filter licenses included in the report (Options: include_foss, include_marked_licenses, include_copyleft, include_all_licenses) |
| **--selection-view** VIEW | Filter report content by identification view (Options: pending_identification, marked_as_identified, all) |

### Report Customization

| Parameter | Description |
|---------|-------------|
| **--disclaimer** TEXT | Include custom text as a disclaimer in the report |
| **--include-vex** | Include VEX data in CycloneDX/Excel reports (Default: enabled) |

