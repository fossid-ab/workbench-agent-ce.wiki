# Command Guide: scan

Upload and scan local files or directories.

## Description

The `scan` command uploads local files or directories to FossID Workbench for analysis. This is the most common way to provide code to Workbench for analysis. 

For best results, provide a `--path` to a ZIP file with the code to scan. If a path to a directory is provided, the contents will be zipped up for upload to Workbench.

## Usage

To see the Help for the `scan` command, execute the following:

```bash
workbench-agent scan -h
```

### Usage Examples

```bash
# Example - scan a directory with project and scan names
workbench-agent scan \
    --project-name my-project \
    --scan-name my-scan \
    --path ./path/to/code

# Example - re-scan the same codebase with Delta Scan (only scan changed files)
workbench-agent scan \
    --project-name my-project \
    --scan-name my-scan \
    --path ./path/to/code \
    --delta-only

```

## Controlling Archive Extraction

These parameters control how uploaded archive files are extracted and processed prior to scanning.

| Parameter | Description |
|---------|-------------|
| **--recursively-extract-archives** | Recursively extract nested archives (Default: enabled) |
| **--jar-file-extraction** | Control extraction of JAR files (Default: disabled) |

## Customizing the Scan Operation

To learn what other arguments are available, visit [[Customizing-Scan-Operations]].
