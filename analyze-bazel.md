# Command Guide: analyze (Bazel)

This page covers using the [[analyze]] command with `-e bazel`.

Bazel analysis is scoped per Bazel target. For a Bazel target, Toolbox queries `deps(<--bazel-target>)` and emits the dependency graph. Optionally, it also lists the target's source files for a KB scan.

A `bazel` binary must be installed and able to query the workspace.

## Usage

```bash
workbench-agent analyze -h
```

## What Gets Scanned

| Result | Source | Lands in Workbench as |
|--------|--------|------------------------|
| Managed / third-party packages | Toolbox DA (`analyzer-result.json`) | Dependencies |
| First-party / unmanaged sources | Code upload or Blind Scan | Identifications |

Toolbox discovers first-party files using a `bazel query` of source files in `deps(<target>)`. The WB-Agent then stages and those files. External labels (`@repo//…`) are treated as third-party and stay in the Dependencies report only.

## Bazel Parameters

| Parameter | Description |
|-----------|-------------|
| **--bazel-target** TARGET | Bazel build label whose `deps()` are analyzed, e.g. `//myapp:app` (Required for `-e bazel`) |
| **--bazel-path** PATH | Path to the `bazel` / `bazelisk` executable (Default: resolved from `PATH`) |
| **--bazel-mode** MODE | Force `BZLMOD` or `WORKSPACE` (Default: auto-detect `MODULE.bazel` / `WORKSPACE`) |

`--path` must point to the **workspace root** that contains `MODULE.bazel`, `WORKSPACE`, or `WORKSPACE.bazel`. It defaults to the current working directory, so you can omit it when running WB-Agent. 

Each Bazel module is its own workspace; do not point `--path` at a parent repo that contains several modules unless that parent is the workspace.

## First-party Source Scan

By default, listed first-party files are uploaded and signature-scanned (same as [[scan]]). Pass `--blind-scan` to hash them with Toolbox instead (same as [[blind-scan]]).

If Toolbox reports no first-party sources, the first-party KB scan is skipped. Pass `--dependency-analysis-only` to skip source discovery and the KB scan entirely.

Archive extraction flags (`--recursively-extract-archives`, `--jar-file-extraction`) apply to the default upload path.

## Usage Examples

### Example 1: Managed deps + upload first-party sources (default)

```bash
# Run from the Bazel workspace root
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project-name my-project \
    --scan-name myapp@1.0.0
```

### Example 2: Blind-scan first-party sources (hashes only)

```bash
workbench-agent analyze \
    --path /path/to/workspace \
    -e bazel \
    --bazel-target //myapp:app \
    --project-name my-project \
    --scan-name myapp@1.0.0 \
    --blind-scan
```

### Example 3: Dependency graph only (no first-party KB scan)

```bash
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project-name my-project \
    --scan-name myapp@1.0.0 \
    --dependency-analysis-only
```

### Example 4: Custom Toolbox or Bazel binaries

```bash
workbench-agent analyze \
    --path . \
    -e bazel \
    --bazel-target //:bin \
    --fossid-toolbox-path /usr/local/bin/fossid-toolbox \
    --bazel-path /usr/local/bin/bazelisk \
    --project-name my-project \
    --scan-name bin@HEAD
```

Bazel might take a while to fetch external repos. `--da-timeout` defaults to 3600 seconds.

## Customizing the Scan Operation

Identification Reuse, AutoID, limit, and sensitivity apply to the Source Scan. Dependency results come from Toolbox. See [[Customizing Scan Operations]] and [[analyze]].
