# Container Getting Started

This guide will help you get up and running with the Workbench Agent CE as a container.

## Prerequisites
Before you continue, ensure you have:
- A live FossID Workbench 24.3 or later instance
- Docker or Podman
- A sample codebase to analyze

Once all prerequisites are met, continue!

## Step 1: Easy Install - Pull the Container from GHCR
This repo publishes a container image you can pull and verify with:
```bash
docker run ghcr.io/fossid-ab/workbench-agent-ce:latest --help
```

Seeing the Help message lets you know the container is ready!

## Step 1: Manual Install - Build the Workbench Agent
If you want to build your own image, follow these steps:

### First, Clone the Repo
```bash
git clone https://github.com/fossid-ab/workbench-agent-ce
cd workbench-agent-ce
```

### Next, Build the Image
```bash
docker build -t workbench-agent-ce:latest .
```

### Finally, Verify the main help message
```bash
docker run workbench-agent-ce:latest --help
```

Seeing the Help message lets you know the container is ready!

The published image does not include FossID Toolbox. To bake Toolbox in for [[blind-scan]] or [[analyze]], see [[Container Image with Toolbox]].

## Step 2: Configure Credentials
The Workbench Agent needs credentials to Workbench. These can be provided with `--api-url`, `--api-user`, and `--api-token`. Workbench Agent can also read these from environment variables:

*   `WORKBENCH_URL`: API Endpoint URL (e.g., `https://workbench.example.com/api.php`)
*   `WORKBENCH_USER`: Workbench Username
*   `WORKBENCH_TOKEN`: Workbench User's API Token

When using a container, you have a few options:
```bash
# Directly pass the values
docker run workbench-agent-ce:latest \
    --api-url <url> \
    --api-user <user> \
    --api-token <token> \
    --help

# Pass Environment Variables with the -e flag
docker run \
    -e WORKBENCH_URL <url> \
    -e WORKBENCH_USER <user> \
    -e WORKBENCH_TOKEN <token> \
    workbench-agent-ce:latest --help

# Pass Environment Variables Using a .env file
docker run \
    --env-file /path/to/.env \
    workbench-agent-ce:latest --help
```

When using Environment Variables, be sure to specify `-e` or `--env-file` before the image name. As a best practice, use a `.env` file or pass secrets using Environment Variables when running in CI/CD. 

## Step 3. Run your first Scan!
Now you're ready to run some scans! Below are minimal examples. For commands that scan code from the local filesystem, we mount a volume with the scan target to the container.

### Example 1: Scan a File
The [[quick-scan]] command analyzes a single file to let you know if it originates from or contains snippets of an open source project.

```bash
docker run \
    --env-file "wb.env" \
    -v "*./src:/src" \
    workbench-agent-ce:latest \
    quick-scan \
    --path /src/file.java
```

Note: Quick Scan is stateless and does not create a Scan in Workbench.

### Example 2: Upload code to Workbench for analysis
The [[scan]] command analyzes files or directories by uploading them to a Project and Scan in Workbench.

```bash
docker run \
    --env-file "wb.env" \
    -v ./src:/src \
    workbench-agent-ce:latest \
    scan \
    --project-name my-project \
    --scan-name my-scan \
    --path /src
```

### Example 3: Scan code in Git Repos
Instead of uploading code to Workbench, the [[scan-git]] command tells Workbench to clone from a Git repo branch, tag, or commit.

```bash
docker run \
    --env-file "wb.env" \
    workbench-agent-ce:latest \
    scan-git \
    --project-name git-project \
    --scan-name git-scan \
    --git-url https://github.com/fossid-ab/workbench-agent-ce \
    --git-branch main
```

## What's Next?

Become familiar with each command by visiting its respective page! We also recommend reading [[Customizing Scan Operations]] to learn additional parameters beyond these minimal examples.