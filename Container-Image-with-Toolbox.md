# Container Image with Toolbox

The published Workbench Agent CE image (`ghcr.io/fossid-ab/workbench-agent-ce`) does **not** include FossID Toolbox. Toolbox is distributed separately and can be downloaded from **FossID Vault**.

To run [[blind-scan]] or [[analyze]] from a container, build an image with the Toolbox binary.

## Prerequisites

- Docker or Podman
- A clone of [workbench-agent-ce](https://github.com/fossid-ab/workbench-agent-ce)
- A **Linux** FossID Toolbox binary from FossID Vault
  - **1.7.5+** for [[blind-scan]]
  - **1.7.11+** for [[analyze]] (use this if you want both)

The default image is `python:3.13-slim` (Linux). A macOS or Windows Toolbox binary will not run in the container. Download the architecture you will build for (typically `linux/amd64`).

## Step 1: Place the binary in the repo

From the FossID Vault, download Toolbox and save it at the repository root as `fossid-toolbox`:

```text
workbench-agent-ce/
  Dockerfile
  fossid-toolbox    ← your Vault download
  ...
```

The repo `.gitignore` ignores this file so it is not committed.

## Step 2: Uncomment the Dockerfile lines

In `Dockerfile`, uncomment the two copy/chmod lines:

```dockerfile
COPY fossid-toolbox /usr/local/bin/fossid-toolbox
RUN chmod +x /usr/local/bin/fossid-toolbox
```

Leave the rest of the file as-is. `/usr/local/bin` is already on `PATH`, so `workbench-agent` will find `fossid-toolbox` without `--fossid-toolbox-path`.

## Step 3: Build and verify

```bash
docker build -t workbench-agent-ce:latest .
docker run --rm workbench-agent-ce:latest --help
```

To confirm Toolbox is on the image `PATH`:

```bash
docker run --rm --entrypoint fossid-toolbox workbench-agent-ce:latest --version
```

## What this image still does not include

Toolbox is the scanner / DA CLI. [[analyze]] also needs the **build tool** for the ecosystem. Add that in a derived Dockerfile, or run `analyze` on a CI image that already has both Toolbox and Bazel.

## Related

- [[Container Getting Started]] — pull GHCR or build the Agent-only image
- [[blind-scan]] — hashing with Toolbox
- [[analyze]] — Toolbox DA pipeline mode
