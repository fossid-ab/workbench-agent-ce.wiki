# Container Image with Toolbox

The Workbench Agent CE image in GHCR (`ghcr.io/fossid-ab/workbench-agent-ce`) does **not** include FossID Toolbox. These instructions cover building a Container with the Toolbox, which can be downloaded from the **FossID Vault**. With Toolbox, you can run [[blind-scan]] or [[analyze]] using a Workbench Agent CE container.

## Prerequisites

- Docker or Podman
- Clone the [workbench-agent-ce](https://github.com/fossid-ab/workbench-agent-ce) repository
- A **Linux** FossID Toolbox binary from FossID Vault
- A Token and Host URL for the FossID KB - these are available in the Vault as well
- Workbench API credentials (`WORKBENCH_URL`, `WORKBENCH_USER`, `WORKBENCH_TOKEN`)

## Step 1: Place the binary

Download Toolbox from the Vault and save it as `toolbox/fossid-toolbox`:

```text
workbench-agent-ce/
  Dockerfile
  toolbox/
    fossid.conf.dist
    fossid-toolbox    ← place Toolbox here
  ...
```

The repo `.gitignore` ignores this file so it is not committed.

## Step 2: Add Toolbox credentials

Toolbox reads the KB credentials from a `fossid.conf` file. Duplicate the template:

```bash
cp toolbox/fossid.conf.dist toolbox/fossid.conf
```

Then edit `toolbox/fossid.conf` and set:

- `cli_server_host` — KB host (for example `https://us1.foss.id`)
- `cli_token` — KB token

`toolbox/fossid.conf` is gitignored. Do not commit a filled copy.

## Step 3: Uncomment the Dockerfile lines

In `Dockerfile`, uncomment the copy/chmod lines:

```dockerfile
COPY toolbox/fossid-toolbox /usr/local/bin/fossid-toolbox
COPY toolbox/fossid.conf /usr/local/bin/fossid.conf
RUN chmod +x /usr/local/bin/fossid-toolbox
```

The resulting image contains your KB token. Keep it local; do not push it to a public registry.

## Step 4: Build and verify

Build the image. If the Toolbox binary matches the host (for example both `linux/arm64`, or you are building on `linux/amd64`), omit `--platform`.

```bash
docker build --platform linux/amd64 -t wb-agent-ce-tb:latest .
```

Once it's built, use the ping command to test the connection to the KB.

```bash
docker run --rm --platform linux/amd64 --entrypoint fossid-toolbox \
    wb-agent-ce-tb:latest ping
```

## What this image does not include

Toolbox is the scanner / DA CLI. If you are planning to use [[analyze]], you'll also need the **build tool**. Add that in a derived Dockerfile, or run `analyze` on a CI image that has both Toolbox and the Build Tool.

## Related

- [[Container Getting Started]] — pull GHCR or build the Agent-only image
- [[blind-scan]] — hashing with Toolbox
- [[analyze]] — Toolbox DA pipeline mode
