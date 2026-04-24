# Command Guide: scan

The `scan` command uploads local files or directories to FossID Workbench for analysis. This is the most common way to provide code to Workbench for analysis. 

## Usage

To see the Help for the `scan` command, execute the following:

```bash
workbench-agent scan -h
```

## Usage Examples
> For best results, provide a `--path` to a ZIP file with the code to scan. If a path to a directory is provided, the contents will be zipped up prior to upload.

### Scan a Directory
```bash
workbench-agent scan \
    --project-name my-project \
    --scan-name my-scan \
    --path /path/to/code.zip
```

## Incremental Uploads

By default, the scan content is cleared before files are uploaded. To only upload changed files to a scan while keeping the existing files intact, use incremental uploads.

| Parameter | Description |
|---------|-------------|
| **--incremental-upload** | Does not clear scan content before upload (Default: false) |

## Controlling Archive Extraction

These parameters control how uploaded archive files are extracted and processed prior to scanning.

| Parameter | Description |
|---------|-------------|
| **--recursively-extract-archives** | Recursively extract nested archives (Default: true) |
| **--jar-file-extraction** | Control extraction of JAR files (Default: disabled) |

## Customizing the Scan Operation

To learn what other arguments are available, visit [[Customizing Scan Operations]].
