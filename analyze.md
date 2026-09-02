# Command Guide: analyze

The `analyze` command uses FossID Toolbox to resolve dependencies with a Package Manager and import the result into Workbench. The process uses the build tool to create the graph it resolves at build time.

This is different from [[scan]] with `--run-dependency-analysis`, where Workbench runs Dependency Analysis on uploaded manifests; `analyze` performs the analysis locally via Toolbox, then imports it.

> Requires **FossID Toolbox 1.7.11 or later**. The [Initial Setup](https://fossid.atlassian.net/servicedesk/customer/kb/view/1407746089?source=shareable-url) guide has instructions for setting it up.

## Usage

To see the Help for the `analyze` command, execute the following:

```bash
workbench-agent analyze -h
```

## Supported Ecosystems

| Ecosystem | Status | Guide |
|-----------|--------|-------|
| **bazel** | Available | [[analyze-bazel]] |
| **gradle** | Coming later | — |
| **maven** | Coming later | — |

Pass the ecosystem with `-e` / `--ecosystem`. First pass supports `-e bazel` only.

## How it Works

1. The agent runs `fossid-toolbox da --pipeline` against `--path`.
2. Toolbox writes `analyzer-result.json` (managed dependencies) and, when enabled, `first-party-sources.json` (source files).
3. The agent stages first-party files to either upload them or hash them with `--blind-scan`.
4. Both sets of results are uploaded to Workbench for analysis. 

If Toolbox lists no first-party sources, the KB scan is skipped and only dependencies are imported. Pass `--dependency-analysis-only` to skip source discovery entirely (Toolbox is not given `--emit-source-files`).

## Prerequisites

- FossID Toolbox **1.7.11+** on `PATH`, or `--fossid-toolbox-path`
- A `fossid.conf` that Toolbox can find (KB host and token). Override with `-c` / `--fossid-conf-path`
- The build tool for the ecosystem to analyze
- Workbench credentials (`WORKBENCH_URL`, `WORKBENCH_USER`, `WORKBENCH_TOKEN`, or the `--api-*` flags)

`analyze` runs best on a host or CI image that has Toolbox and the build tool. The container in GHCR does not have those; to build an image with Toolbox, see [[Container Image with Toolbox]].

## Common Parameters

These flags apply to every ecosystem.

### Input and Toolbox

| Parameter | Description |
|-----------|-------------|
| **--path** PATH | Project / workspace directory to analyze (Default: current working directory) |
| **-e, --ecosystem** ECOSYSTEM | Build-tool ecosystem. First pass: `bazel` only (Required) |
| **-c, --fossid-conf-path** PATH | `fossid.conf` passed through to Toolbox (writable `da_logs_path`, KB host, …) |
| **--fossid-toolbox-path** PATH | Path to `fossid-toolbox` if it is not on `PATH` |
| **--da-timeout** SECONDS | Maximum seconds to wait for `fossid-toolbox da --pipeline` (Default: 3600) |
| **--fossid-toolbox-timeout** SECONDS | Timeout for Toolbox version check and hash generation (Default: 300) |

### First-party source scan

| Parameter | Description |
|-----------|-------------|
| **--blind-scan** | Hash first-party sources with Toolbox instead of uploading source content (Default: upload) |
| **--dependency-analysis-only** | Skip `--emit-source-files` and the first-party KB scan; import the Toolbox DA graph only |
| **--skip-lac-extraction** | Disable License and Copyright extraction during `--blind-scan` hashing |
| **--no-wait** | Exit after starting scans / imports instead of waiting |

`--project-name` and `--scan-name` are required, as with other scan commands.

## Usage Examples

See the ecosystem page for a full walkthrough. From the workspace root, `--path` can be omitted:

```bash
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project-name my-project \
    --scan-name myapp@1.0.0
```

## Customizing the Scan Operation

The first-party KB scan accepts the same identification reuse and signature scan settings as [[scan]]. Dependency results always come from the Toolbox report.

To learn what other arguments are available, visit [[Customizing Scan Operations]].
