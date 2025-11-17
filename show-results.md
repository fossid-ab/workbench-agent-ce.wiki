# Command Guide: show-results

The `show-results` command retrieves results from a completed scan in Workbench. This provides a quick overview of detected licenses, components, vulnerabilities, and more.

Results can be displayed in human-readable format or saved as JSON for automation and integration purposes.

## Usage

To see the Help for the `show-results` command, execute the following:

```bash
workbench-agent show-results -h
```

### Usage Examples

```bash
# Example - show licenses for a scan
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan
    --show-licenses

# Example - save results to JSON for automation
workbench-agent show-results \
    --project-name my-project \
    --scan-name my-scan \
    --show-licenses \
    --result-save-path ./results
```

