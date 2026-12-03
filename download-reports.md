# Command Guide: download-reports

The `download-reports` command generates reports in Workbench and downloads them. It can produce Excel, SPDX, CycloneDX, HTML and notice file reports, for a single scan or for a whole project.

`download-reports` is read-only: it resolves the target project and scan but does **not** create them. If the scan is still running, the command waits for it to finish before generating reports.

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

### Example 4: CycloneDX 1.7 in XML and SPDX without file-level information (Workbench 2026.3.0+)
```bash
workbench-agent download-reports \
    --project-name my-project \
    --scan-name my-scan \
    --report-type cyclone_dx,spdx \
    --cyclonedx-version 1.7 \
    --cyclonedx-format xml \
    --spdx-omit-file-info
```

### Example 5: Abbreviated Excel report with dependency details
```bash
workbench-agent download-reports \
    --project-name my-project \
    --scan-name my-scan \
    --report-type xlsx \
    --xlsx-abbreviated \
    --xlsx-include-dependency-details
```

## Report Configuration

| Parameter | Description |
|---------|-------------|
| **--report-scope** SCOPE | Scope of the report (Options: scan, project; Default: scan) |
| **--report-type** TYPE | Report types to generate and download. Multiple types can be comma-separated. If not specified, all available report types for the chosen scope will be downloaded (Default: ALL) |
| **--report-save-path** PATH | Output directory for reports (Default: current directory) |

Reports are saved as `<scope>-<name>-<report type>.<extension>`, where `<name>` is the scan name for scan reports and the project name for project reports. For example: `scan-my-scan-cyclone_dx.json`.

## Report Types

| Report type | Scan | Project | Saved as | Notes |
|---|:---:|:---:|---|---|
| `xlsx` | ✓ | ✓ | `.xlsx` | Excel report |
| `spdx` | ✓ | ✓ | `.rdf` | SPDX (RDF) |
| `spdx_lite` | ✓ | ✓ | `.xlsx` | SPDX Lite (Excel) |
| `cyclone_dx` | ✓ | ✓ | `.json` or `.xml` | CycloneDX SBOM |
| `html` | ✓ | | `.html` | HTML report |
| `dynamic_top_matched_components` | ✓ | | `.html` | Top matched components |
| `string_match` | ✓ | | `.xlsx` | String match report |
| `component-notices` | ✓ | | `.txt` | Component-level notice file |
| `aggregated-notices` | ✓ | | `.xlsx` | Aggregated notice file (Workbench 2025.1.0+) |
| `file-notices` | ✓ | | `.txt` | File-level notice file. **Not available from Workbench 2026.3.0** (see [Notice Files](#notice-files)) |

## Report Options

Each report option only applies to some report types. When you download several report types at once, each report gets only the options that apply to it, and the others are ignored. For example, `--spdx-omit-file-info` has no effect on the `xlsx` report downloaded in the same run.

### Which options apply to which reports

| Option | `xlsx` | `spdx` | `spdx_lite` | `cyclone_dx` | `html` | `string_match` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `--selection-type` | ✓ | ✓ | ✓ | | ✓ | |
| `--selection-view` | ✓ | ✓ | ✓ | | ✓ | ✓ |
| `--include-vex` / `--no-include-vex` | ✓ | | | ✓ | ✓ | |
| `--disclaimer` | | | | | ✓ | |
| `--xlsx-abbreviated` | ✓ | | | | | |
| `--xlsx-include-dependency-details` | ✓ | | | | | |
| `--spdx-omit-file-info` | | ✓ | | | | |
| `--cyclonedx-version` | | | | ✓ | | |
| `--cyclonedx-format` | | | | ✓ | | |
| `--cyclonedx-add-file-info` | | | | ✓ | | |
| `--html-abbreviated` | | | | | ✓ | |

`dynamic_top_matched_components` and the notice file reports take no options.

### Options for several report types

| Parameter | Description |
|---------|-------------|
| **--selection-type** TYPE | Filter licenses included in the report (Options: include_foss, include_marked_licenses, include_copyleft, include_all_licenses) |
| **--selection-view** VIEW | Filter report content by identification view (Options: pending_identification, marked_as_identified, all) |
| **--include-vex**, **--no-include-vex** | Include VEX data in the report (Default: enabled) |

### Excel (`xlsx`)

| Parameter | Description |
|---------|-------------|
| **--xlsx-abbreviated** | Generate an abbreviated report, without file paths. Useful for sharing a report without revealing your source tree |
| **--xlsx-include-dependency-details** | Add a dependency path column to the Dependency Analysis sheet, showing how each dependency is pulled in (Workbench 2025.1.0+) |

Also accepts `--selection-type`, `--selection-view` and `--include-vex`.

### SPDX (`spdx`)

| Parameter | Description |
|---------|-------------|
| **--spdx-omit-file-info** | Leave file-level information out of the report and keep only packages. Produces a much smaller SBOM for large scans (Workbench 2026.3.0+) |

Also accepts `--selection-type` and `--selection-view`.

### SPDX Lite (`spdx_lite`)

Accepts `--selection-type` and `--selection-view`.

### CycloneDX (`cyclone_dx`)

| Parameter | Description |
|---------|-------------|
| **--cyclonedx-version** VERSION | CycloneDX specification version (Options: 1.5, 1.6, 1.7; Default: 1.5). 1.6 and 1.7 need Workbench 2026.3.0+ |
| **--cyclonedx-format** FORMAT | Output format (Options: json, xml; Default: json). XML reports are saved with the `.xml` extension |
| **--cyclonedx-add-file-info** | Add file-level identifications to the report (Default: components only). The report can get large for big scans |

Also accepts `--include-vex`.

### HTML (`html`)

| Parameter | Description |
|---------|-------------|
| **--html-abbreviated** | Generate an abbreviated report, without file paths |
| **--disclaimer** TEXT | Include custom text as a disclaimer in the report |

Also accepts `--selection-type`, `--selection-view` and `--include-vex`.

### String Match (`string_match`)

Accepts `--selection-view`.

### Notice Files

`component-notices`, `aggregated-notices` and `file-notices` take no options.

From Workbench 2026.3.0, the File-Level Notice File (`file-notices`) is no longer available. On these servers:

- `--report-type file-notices` is skipped with a warning instead of failing. If it was the only report type requested, the nothing downloads.
- Downloading all scan reports (no `--report-type`) leaves `file-notices` out.

Use `component-notices` or `aggregated-notices` instead.

## Workbench Version Requirements

Some options need a recent Workbench version. What happens on an older server depends on the option:

| Option | Minimum Workbench version | On an older server |
|---|---|---|
| `--spdx-omit-file-info` | 2026.3.0 | The report fails with an error |
| `--cyclonedx-version 1.6`, `--cyclonedx-version 1.7` | 2026.3.0 | The report fails with an error |
| `--xlsx-include-dependency-details` | 2025.1.0 | Ignored with a warning; the report is generated without it |
| `--include-vex` | 2024.3.0 | Ignored with a warning; the report is generated without it |

The 2026.3.0 options fail rather than being ignored, because otherwise you would get a report with file-level information or in the wrong CycloneDX version without noticing. `--cyclonedx-version 1.5` works on any version, since 1.5 is what Workbench produces by default.

When several report types are requested, a failed report does not stop the others. The command exits with an error only if no report could be downloaded.
