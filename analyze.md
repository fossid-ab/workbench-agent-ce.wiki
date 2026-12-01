# Command Guide: analyze

The `analyze` command uses FossID Toolbox to analyze dependencies then import the results to Workbench. The difference is that Dependency Analysis runs on the machine running the agent.

This differs from [[scan]], [[blind-scan]], and [[scan-git]] with `--run-dependency-analysis`, where Workbench runs Dependency Analysis on the Workbench server.

> Requires **FossID Toolbox 1.7.11 or later**. The [Initial Setup](https://fossid.atlassian.net/servicedesk/customer/kb/view/1407746089?source=shareable-url) guide has instructions for setting it up.

## Build vs Buildless Modes

The default behavior for `analyze` is for Toolbox to ask the build tool for the graph it resolves at build time. `--buildless` skips the build tool and resolves the manifests directly. 

## Supported Modes for Signature Scan

The `analyze` command also supports signature scanning, and will analyze source code at the provided target `--path` unless `--dependency-analysis-only` is provided.

Passing `--blind-scan` will hash the codebase for analysis instead of uploading code.

## Usage

To see the Help for the `analyze` command, execute the following:

```bash
workbench-agent analyze -h
```

# Supported Ecosystems for Build Analysis

| Ecosystem | Status | Guide |
|-----------|--------|-------|
| **bazel** | Available | [[analyze-bazel]] |
| **maven** | Available | [[analyze-maven]] |
| **gradle** | Coming later | — |

`--buildless` is not limited to this table. It accepts any ecosystem Toolbox DA supports. See [Buildless mode](#buildless-mode).

## Selecting a Ecosystem to Analyze

Pass `-e` / `--ecosystem` to choose what to analyze. When `-e` is omitted, the agent detects and runs a supported tool if only one is present (`pom.xml` for Maven, `MODULE.bazel` or `WORKSPACE` for Bazel). If several supported manifests are found, the agent requires `-e`.

## Prerequisites

- FossID Toolbox **1.7.11+** on `PATH`, or `--fossid-toolbox-path`
- A `fossid.conf` with the KB host and token. Override with `-c` / `--fossid-conf-path`
- For build analysis, the build tool for that ecosystem. `--buildless` does not need a build tool
- Workbench credentials (`WORKBENCH_URL`, `WORKBENCH_USER`, `WORKBENCH_TOKEN`, or the `--api-*` flags)

`analyze` requires a host or CI image that has Toolbox and the build tool. The container in GHCR does not have those; to build an image with Toolbox, see [[Container Image with Toolbox]].

## Dependency Analysis Settings

Dependency Analysis settings (dependency scopes, graph depth, package managers, and other `da_*` keys) come from three places. Each overrides the one before it:

1. **`fossid.conf`**, from Toolbox's default location.
2. **Project DA Settings** (Project Settings → Dependency Analysis). When the Workbench project has a DA configuration, `analyze` reads and applies it.
3. **A `fossid-settings.toml` at the root of `--path`.** is automatically applied. Only the root of `--path` is checked.

Things to know:

- Applying Workbench Project settings requires at least version 1.8.6 of Toolbox. With an older Toolbox, `analyze` warns and continues without them.
- Workbench never returns secrets (Git, Artifactory or Nexus credentials); put them in `fossid.conf` or FDA's environment variables instead.
- Settings fetch errors, project without DA settings, or unreadable settings files never stop the run; run with `--log DEBUG` to see what was applied.

## Common Parameters

`--project-name` and `--scan-name` are required, as with other scan commands.

The flags below apply to every ecosystem.

### Dependency Analysis Parameters

| Parameter | Description |
|-----------|-------------|
| **--path** PATH | Project / workspace directory to analyze (Default: current working directory) |
| **-e, --ecosystem** ECOSYSTEM | Specifies the ecosystem to analyze. When omitted, Workbench Agent auto-detects supported ecosystems. With `--buildless`, omit it to scan every manifest. |
| **--force-pipeline-build** | Build before extracting the graph. Rejected with `--buildless` |
| **--buildless** | Resolve dependencies from manifests without invoking the build tool |
| **-c, --fossid-conf-path** PATH | `fossid.conf` passed through to Toolbox (writable `da_logs_path`, KB host, …) |
| **--fossid-toolbox-path** PATH | Path to `fossid-toolbox` if it is not on `PATH` |
| **--da-timeout** SECONDS | Maximum seconds to wait for Toolbox DA (Default: 3600) |
| **--fossid-toolbox-timeout** SECONDS | Timeout for Toolbox version check and hash generation (Default: 300) |

### Signature Scanning Parameters

Signature Scans with `analyze` accept the same settings as [[scan]]. To learn what other arguments are available, visit [[Customizing Scan Operations]].

These are specific to `analyze`:

| Parameter | Description |
|-----------|-------------|
| **--blind-scan** | Hash source code instead of uploading content |
| **--skip-lac-extraction** | Disable License and Copyright extraction during `--blind-scan` hashing |
| **--exclude** NAMES | Comma-separated directory or file names to skip when the KB scan covers the project tree (Maven pipeline and `--buildless`). Bazel pipeline uses the Toolbox source list and ignores this flag |



## Usage Examples

See [[analyze-bazel]] and [[analyze-maven]] for language-specific walkthroughs. From the project directory, `--path` can be omitted.

### Pipeline

```bash
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project-name my-project \
    --scan-name myapp@1.0.0
```

```bash
workbench-agent analyze \
    --path ./services/payments \
    --project-name Payments \
    --scan-name payments@1.0.0
```

### Buildless

Every manifest under `--path`:

```bash
workbench-agent analyze \
    --buildless \
    --path . \
    --project-name my-project \
    --scan-name manifests@HEAD
```

One ecosystem:

```bash
workbench-agent analyze \
    --buildless \
    -e npm \
    --path . \
    --project-name my-project \
    --scan-name npm@HEAD
```

