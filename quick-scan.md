# Command Guide: quick-scan

The `quick-scan` command takes in a single file and runs a signature scan against it without creating a project or scan in Workbench. 

This is ideal for quick checks during development when using Generative AI assistants to operate on files.

## Usage

To see the Help for the `quick-scan` command, execute the following:
```bash
workbench-agent quick-scan -h
```

## Usage Examples

### Quick scan a single file
```bash
workbench-agent quick-scan ./path/to/file.js
```

### Quick scan a file, save raw JSON results to a file
```bash
workbench-agent quick-scan ./path/to/file --raw > scan.json
```

## Customizing the Quick Scan Operation

To learn what other arguments are available, visit [[Customizing Scan Operations]].
