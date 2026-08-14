# Command Guide: blind-scan

The `blind-scan` command works the same as the `scan` command. The key difference that it uses `fossid-toolbox` to hash the scan target. Instead of uploading source code to Workbench, it uploads these hashes.  

While results are the same with a Blind Scan, the panel for comparing your code side by side with KB matches is not available, making it ideal for sensitive codebases where only matches should be visible and nothing else.

## Usage
To see the Help for the `blind-scan` command, execute the following:

```bash
workbench-agent blind-scan -h
```

### Usage Examples

```bash
# Example - perform blind scan of a directory
workbench-agent blind-scan \
    --project blind-project \
    --scan blind-scan \
    --path ./path/to/code

```

## Providing the Toolbox Executable

Blind Scanning uses FossID Toolbox for hash generation. Don't have it? The [Initial Setup](https://fossid.atlassian.net/servicedesk/customer/kb/view/1407746089?source=shareable-url) guide has instructions for setting it up on your system. To include Toolbox in a container image, see [[Container Image with Toolbox]]. 

The Workbench Agent automatically finds Toolbox if it's in the PATH. Otherwise, you can specify the location of the Toolbox executable with the following parameter: 

| Parameter | Description |
|---------|-------------|
| **--fossid-toolbox-path** PATH | Path to fossid-toolbox executable |

## Customizing the Scan Operation
To learn what other arguments are available, visit [[Customizing Scan Operations]].