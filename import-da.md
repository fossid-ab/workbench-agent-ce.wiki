# Command Guide: import-da

The `import-da` command imports results from ORT or FossID-DA into a Scan. This allows you to run ORT or FossID-DA in a build context and upload the results into Workbench - removing the need to run Dependency Analysis within Workbench.

To analyze Dependencies with FossID Toolbox and import the report in one step, use [[analyze]] instead.

## Usage

To see the Help for the `import-da` command, execute the following:

```bash
workbench-agent import-da -h
```

## Usage Examples

```bash
workbench-agent import-da \
    --project-name my-project \
    --scan-name my-scan \
    --path analyzer-result.json
```
