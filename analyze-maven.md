# Command Guide: analyze (Maven)

This page covers using the [[analyze]] command with a Maven project. 

## How Maven Analysis works

Maven analysis uses the build tool to run `mvn dependency:tree` then imports that graph for analysis. The project tree under `--path` is signature scanned scanned into the same Workbench Scan. A `mvn` binary or a Maven wrapper (`mvnw` / `mvnw.cmd`) must be able to run in that directory.

If `mvn` is missing or `dependency:tree` fails, the command stops. To resolve manifests without Maven, use `--buildless` on [[analyze]] to infer the graph without running a build.

# Usage

```bash
workbench-agent analyze -h
```

## What Gets Scanned

| Result | Source | Lands in Workbench as |
|--------|--------|------------------------|
| Managed / third-party packages | Toolbox DA | Dependencies |
| First-party / unmanaged sources | Signature Scan of `--path` | Identifications |

Point `--path` at the directory with the `pom.xml` and source code to analyze. It defaults to the current working directory.

A multi-module build generates one graph. Point `--path` at the reactor root to include the modules in that build, or at a single module to limit the graph and source scan to that module. There is no module-selector flag.

## Maven Parameters

| Parameter | Description |
|-----------|-------------|
| **--maven-path** PATH | Path to `mvn` or a project wrapper, for example `./mvnw` or `./mvnw.cmd`. When omitted, the agent uses the wrapper in `--path` if one exists, otherwise `mvn` on `PATH` |
| **--force-pipeline-build** | Run `mvn clean install` before `dependency:tree`. Use this when a later module depends on an earlier module that is not installed yet |
| **--exclude** NAMES | Comma-separated directory or file names to skip in the KB scan. Merged with the defaults (`.git`, `target`, `build`, `out`, `dist`, …). Names only, not globs or relative paths |

Dependency scopes (test, provided, runtime, …) are Dependency Analysis settings, not `analyze` flags. Set them in the Workbench project's Dependency Analysis settings, in a `fossid-settings.toml` at the root of `--path`, or in `fossid.conf`; see [[analyze#dependency-analysis-settings|Dependency Analysis Settings]]. `compile` and `system` dependencies are always included.

Maven profiles (`da_maven_profiles`) apply only with `--buildless`. In pipeline mode, `mvn dependency:tree` runs with the project's default profiles.

## Source Code Signature Scan

The Signature Scan covers the code tree under `--path`, minus the default excludes and `--exclude`. This is the same idea as [[scan]]: the whole tree, not a list of Maven source sets.

By default files on the provided path are uploaded to Workbench for signature scanning. Pass `--blind-scan` to hash them with Toolbox instead (same as [[blind-scan]]).

Pass `--dependency-analysis-only` to skip the signature scan and import the dependency graph only.

Archive extraction flags (`--recursively-extract-archives`, `--jar-file-extraction`) apply to the default upload path.

## Usage Examples

### Example 1: Managed deps + upload first-party sources (default)

`-e` is optional when the directory contains `pom.xml` and no other supported build tool.

```bash
workbench-agent analyze \
    --path /path/to/service \
    --project-name my-project \
    --scan-name payments@1.0.0
```

### Example 2: Reactor root, with the Maven wrapper

```bash
# Run from the directory that contains pom.xml and mvnw
workbench-agent analyze \
    -e maven \
    --project-name my-project \
    --scan-name main@HEAD
```

### Example 3: Install reactor modules before reading the tree

```bash
workbench-agent analyze \
    -e maven \
    --force-pipeline-build \
    --project-name my-project \
    --scan-name main@HEAD
```

### Example 4: Extra directories left out of the KB scan

```bash
workbench-agent analyze \
    -e maven \
    --exclude docs,examples \
    --project-name my-project \
    --scan-name main@HEAD
```

### Example 5: Blind-scan first-party sources (hashes only)

```bash
workbench-agent analyze \
    --path /path/to/service \
    -e maven \
    --project-name my-project \
    --scan-name payments@1.0.0 \
    --blind-scan
```

### Example 6: Dependency graph only (no first-party KB scan)

```bash
workbench-agent analyze \
    -e maven \
    --dependency-analysis-only \
    --project-name my-project \
    --scan-name payments@1.0.0
```

## Customizing the Scan Operation

Identification Reuse, AutoID, limit, and sensitivity apply to the Source Scan. Dependency results come from Toolbox. See [[Customizing Scan Operations]] and [[analyze]].
