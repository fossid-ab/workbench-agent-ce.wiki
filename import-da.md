# Command Guide: import-da

Import dependency analysis results from ORT or FossID-DA.

## Description

The `import-da` command imports results from ORT or FossID-DA into a Scan. This allows you to run ORT or FossID-DA within a build context (such as a CI/CD pipeline) and then upload the results into Workbench - removing the need to run Dependency Analysis within Workbench.

## Usage

To see the Help for the `import-da` command, execute the following:

```bash
workbench-agent import-da -h
```

### Usage Examples

```bash
# Example - import ORT or FossID-DA analyzer result JSON
workbench-agent import-da \
    --project-name my-project \
    --scan-name my-scan \
    --path analyzer-result.json
```
