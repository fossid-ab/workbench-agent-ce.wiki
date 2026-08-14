# Command Guide: analyze (Bazel)

This page covers `analyze` with `-e bazel`. For the shared workflow, flags, and prerequisites, see [[analyze]].

Bazel is different from Maven and Gradle: a single target can pull dependencies from several ecosystems at once (`maven_install`, `crate_universe`, `http_archive`, Bazel Central Registry modules, and others). Toolbox queries `deps(<--bazel-target>)` and emits one dependency graph per source ecosystem, then lists the target's own source files for a KB scan.

## Usage

```bash
workbench-agent analyze -h
```

## What Gets Scanned

| Result | Source | Lands in Workbench as |
|--------|--------|------------------------|
| Managed / third-party packages | Toolbox DA pipeline (`analyzer-result.json`) | Dependency Analysis import |
| First-party / unmanaged sources | Toolbox `--emit-source-files` sidecar, then upload or `--blind-scan` | Signature (KB) scan |

Discovery of first-party files is done by Toolbox (`bazel query` of source files in `deps(<target>)`), not by the agent. The agent stages and scans exactly that list. External labels (`@repo//…`) are treated as third-party and stay in the DA report only.

## Bazel Parameters

| Parameter | Description |
|-----------|-------------|
| **--bazel-target** TARGET | Bazel build label whose `deps()` are analyzed, e.g. `//myapp:app` (Required for `-e bazel`) |
| **--bazel-path** PATH | Path to the `bazel` / `bazelisk` executable (Default: resolved from `PATH`) |
| **--bazel-mode** MODE | Force `BZLMOD` or `WORKSPACE` (Default: auto-detected from `MODULE.bazel` / `WORKSPACE`) |

`--path` must be the **workspace root** — the directory that contains `MODULE.bazel` or `WORKSPACE` / `WORKSPACE.bazel`. It defaults to the current working directory, so you can omit it when you run the Agent from that workspace. Each Bazel module is its own workspace; do not point `--path` at a parent repo that contains several modules unless that parent is the workspace.

`bazel` (or the binary given to `--bazel-path`) must be installed and able to query the workspace.

## First-party Source Scan

By default, listed first-party files are uploaded and signature-scanned (same as [[scan]]). Pass `--blind-scan` to hash them with Toolbox instead (same as [[blind-scan]]).

If Toolbox reports no first-party sources (empty sidecar, or only generated files that are not on disk), the KB scan is skipped and only the dependency graph is imported.

Archive extraction flags (`--recursively-extract-archives`, `--jar-file-extraction`) apply to the default upload path.

## Usage Examples

### Example 1: Managed deps + upload first-party sources (default)

```bash
# Run from the Bazel workspace root
workbench-agent analyze \
    -e bazel \
    --bazel-target //myapp:app \
    --project my-project \
    --scan myapp@1.0.0
```

### Example 2: Blind-scan first-party sources (hashes only)

```bash
workbench-agent analyze \
    --path /path/to/workspace \
    -e bazel \
    --bazel-target //myapp:app \
    --project my-project \
    --scan myapp@1.0.0 \
    --blind-scan
```

### Example 3: Custom Toolbox or Bazel binaries

```bash
workbench-agent analyze \
    --path . \
    -e bazel \
    --bazel-target //:bin \
    --fossid-toolbox-path /usr/local/bin/fossid-toolbox \
    --bazel-path /usr/local/bin/bazelisk \
    --project my-project \
    --scan bin@HEAD
```

The first pipeline run can take a while while Bazel fetches external repos. `--da-timeout` defaults to 3600 seconds.

## Customizing the Scan Operation

Identification reuse, AutoID, limit, and sensitivity apply to the first-party KB scan. Dependency results come from Toolbox. See [[Customizing Scan Operations]] and [[analyze]].
