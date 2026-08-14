# Command Guide: analyze

The `analyze` command runs FossID Toolbox dependency analysis in pipeline mode and imports the result into a Workbench Project/Scan. Pipeline mode asks the build tool (Bazel today; Gradle and Maven later) for the graph it already resolved, then enriches those coordinates from the FossID Knowledge Base.

For Bazel, first-party sources that feed `--bazel-target` are also signature-scanned into the **same** Scan. Managed packages (Toolbox DA) and unmanaged / snippet matches (KB) land together.

This is different from [[scan]] with `--run-dependency-analysis` (Workbench runs DA on uploaded manifests) and from [[import-da]] (you already have an `analyzer-result.json`). `analyze` produces that report locally via Toolbox, then imports it.

> Requires **FossID Toolbox 1.7.11 or later**. Don't have it? The [Initial Setup](https://fossid.atlassian.net/servicedesk/customer/kb/view/1407746089?source=shareable-url) guide has instructions for setting it up on your system.

## Usage

To see the Help for the `analyze` command, execute the following:

```bash
workbench-agent analyze -h
```

## Supported Ecosystems

| Ecosystem | Status | Guide |
|-----------|--------|-------|
| **bazel** | Available | [[analyze (Bazel)\|analyze-bazel]] |
| **gradle** | Coming later | — |
| **maven** | Coming later | — |

Pass the ecosystem with `-e` / `--ecosystem`. First pass supports `-e bazel` only.

## How it Works

1. The agent runs `fossid-toolbox da --pipeline` against `--path`.
2. Toolbox writes `analyzer-result.json` (managed dependencies) and, for Bazel, `first-party-sources.json` (the target's own source files).
3. The agent stages those first-party files and either uploads them (default) or hashes them with `--blind-scan`.
4. The DA report is imported into the same Scan (`import-only` DA). Workbench's `--run-dependency-analysis` is not used.

If Toolbox lists no first-party sources, the KB scan is skipped and only the dependency graph is imported.

## Prerequisites

- FossID Toolbox **1.7.11+** on `PATH`, or `--fossid-toolbox-path`
- A `fossid.conf` that Toolbox can find (KB host and token). Override with `-c` / `--fossid-conf-path`
- The build tool for the chosen ecosystem (see the ecosystem page)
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
| **--skip-lac-extraction** | Disable License and Copyright extraction during `--blind-scan` hashing |
| **--no-wait** | Exit after starting scans / imports instead of waiting |

`--project` and `--scan` are required, as with other scan commands.

## Usage Examples

See the ecosystem page for a full walkthrough. From the workspace root, `--path` can be omitted:

```bash
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project my-project \
    --scan myapp@1.0.0
```

## Customizing the Scan Operation

The first-party KB scan accepts the same identification, reuse, and signature-scan settings as [[scan]]. Dependency results always come from the Toolbox report — do not pass `--run-dependency-analysis`.

To learn what other arguments are available, visit [[Customizing Scan Operations]].
