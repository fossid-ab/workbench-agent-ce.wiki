# Customizing Scan Operations

This page covers parameters that customize the scan operations including what scan types run, how identifications are handled and reused, and other adjustments.

> For more information, reference the [How to Tune Scan Settings](https://fossid.atlassian.net/servicedesk/customer/kb/view/736886785?source=shareable-url) Best Practice Guide.

## Scan Types to Run
Applies to: `scan`, `scan-git`, and `blind-scan`

`analyze` runs Dependency Analysis via FossID Toolbox (pipeline mode) and imports the report. Do not combine it with `--run-dependency-analysis`. The first-party KB scan that `analyze` may run still uses the signature-scan and identification settings below. See [[analyze]].

Regardless of how you provide the code to scan, the following scan operations are available:
* Signature Scanning - finds unmanaged open source components and code snippets
* License and Copyright Extraction - find file-level licenses and copyrights
* Dependency Analysis - processes package manager manifests to calculate dependencies

Note that Signature Scanning always runs by default. These parameters control which scan operations run:

| Parameter | Description |
|---------|-------------|
| **--autoid-file-licenses** | Runs the License Extractor to identify File-Level Licenses |
| **--autoid-file-copyrights** | Runs the License Extractor to identify File-Level Copyrights |
| **--run-dependency-analysis** | Runs Dependency Analysis on Manifest Files present in the File Tree |
| **--dependency-analysis-only** | Only runs Dependency Analysis, skipping Signature Scans |
| **--full-file-only** | Remove partial matches (snippets) from Scan results | 
| **--no-wait** | Exits after the Scan process starts, does not wait for completion |

## Adjusting Signature Scan Behavior
Applies to: `scan`, `scan-git`, `blind-scan`, and `quick-scan`

When running the Signature Scanner, these settings control what and how many matches are returned by the scan server.

| Parameter | Description |
|---------|-------------|
| **--limit** | Set the Maximum number of match candidates to return (default 10) |
| **--sensitivity** | Set how large or small snippets must be to be surfaced as partial matches (default 10) |

## Adjusting ID Assist Behavior
Applies to: `scan`, `scan-git`, and `blind-scan`

For Signature Scanning, these settings control the match scoring and noise filtering applied by the scan server.

| Parameter | Description |
|---------|-------------|
| **--no-advanced-match-scoring** | Disable advanced match scoring (enabled by default). |
| **--match-filtering-threshold** | Character threshold for match filtering. Set to 0 to disable (Default: server config). |

## Controlling Identifications
Applies to: `scan`, `scan-git`, and `blind-scan`

These parameters control how identifications are created and reused during scanning.

### Auto-Identification (AutoID)

Adding this parameter tells Workbench to apply the first likely match to any file with a Pending Identification.

| Parameter | Description |
|---------|-------------|
| **--autoid-pending-ids** | Auto-Identify pending files using the Top Match |

### Identification Reuse

These options allow you to Reuse previous Identifications. These are mutually exclusive; only one can be used at a time:

| Parameter | Description |
|---------|-------------|
| **--reuse-any-identification** | Reuse any existing identification from the system |
| **--reuse-my-identifications** | Only reuse identifications made by the user running the scan |
| **--reuse-scan-ids** SCAN_NAME | Reuse identifications from a specific scan |
| **--reuse-project-ids** PROJECT_NAME | Reuse identifications from a specific project |

### Replace Identifications

**Danger Zone**: Adding this option removes all existing identifications from the scan before applying Reuse and AutoID.

| Parameter | Description |
|---------|-------------|
| **--replace-existing-identifications** | Replace existing identifications during scan |



