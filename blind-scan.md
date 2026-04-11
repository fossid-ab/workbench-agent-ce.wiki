# Command Guide: blind-scan

The `blind-scan` command works the same as the `scan` command with the key difference that it first uses `fossid-toolbox` to generate hashes of the scan target. Instead of uploading source code to Workbench, it uploads the hashes.  

While results are the same when running a Blind Scan, the panel for comparing your code side by side with KB matches will not be available, making it ideal for sensitive codebases where only the matches should be visible and nothing else.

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

Blind Scanning uses FossID Toolbox for hash generation. Don't have it? The [Initial Setup](https://fossid.atlassian.net/servicedesk/customer/kb/view/1407746089?source=shareable-url) guide has instructions for setting it up on your system. 

The Workbench Agent automatically finds Toolbox if it's in the PATH. Otherwise, you can specify the location of the Toolbox executable with the following parameter: 

| Parameter | Description |
|---------|-------------|
| **--fossid-toolbox-path** PATH | Path to fossid-toolbox executable |

## Customizing the Scan Operation
To learn what other arguments are available, visit [[Customizing Scan Operations]].