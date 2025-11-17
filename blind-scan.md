# Command Guide: blind-scan

Hash-based scanning for analyzing code without uploading any source code to Workbench. 

Requires that `fossid-toolbox` is installed and executable for hash generation.

## Description

The `blind-scan` command works the same as the `scan` command with the key difference that it first uses `fossid-toolbox` to generate hashes of the scan target. Instead of uploading source code to Workbench, it uploads the hashes.  

While results are the same when using `scan` or `blind-scan`, the code review panel for comparing your code side by side with KB matches is not available for Blind Scans, making it ideal for sensitive codebases where only the matches should be visible and nothing else.

## Usage
To see the Help for the `blind-scan` command, execute the following:

```bash
workbench-agent blind-scan -h
```

### Usage Examples

```bash
# Example - perform blind scan of a directory
workbench-agent blind-scan \
    --project-name blind-project \
    --scan-name blind-scan \
    --path ./path/to/code

```

## Providing the Toolbox Executable
The Workbench Agent will automatically find Toolbox if it's in the PATH. Otherwise, you can specify where it can find Toolbox with the following parameter:

| Parameter | Description |
|---------|-------------|
| **--fossid-toolbox-path** PATH | Path to fossid-toolbox executable |

## Customizing the Scan Operation
To learn what other arguments are available, visit [[Customizing-Scan-Operations]].