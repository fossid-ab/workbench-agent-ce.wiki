# Getting Started

Welcome to the Workbench Agent CE! This guide will help you get up and running quickly.

## Prerequisites
Before you continue, ensure you have access to:
- A live FossID Workbench 24.3 or later instance
- Python 3.9 or greater (if running with python)
- Docker (if running a container)
- A sample codebase to analyze

Once all prerequisites are met, continue!

## Step 1: Easy Install - Pull the Container from GHCR
This repo publishes a public container image you can pull and verify with:
```bash
docker run ghcr.io/fossid-ab/workbench-agent-ce:latest --help
```

Running with `--help` shows the Help message and lets you know the container is ready!

## Step 1: Manual Install - Download & Build the Workbench Agent
If you want to run with Python or build your own image, follow these steps:

### First, Clone the Repo
First, clone the repository.
```bash
git clone https://github.com/fossid-ab/workbench-agent-ce
cd workbench-agent-ce
```

### Next, Prepare the Workbench Agent
To run the Workbench Agent as a container, build the image!
```bash
docker build -t workbench-agent-ce:latest .
```

Otherwise, create a virtual environment and install dependencies.
```bash
python -m venv .env
pip install .
```

## Verify Install: Check the main help message
```bash
# If you built your own image:
docker run workbench-agent-ce:latest --help

# If running the module directly
workbench-agent --help
```

## Step 2: Configure Credentials
The Workbench Agent needs credentials to Workbench for most operations. These can be provided with `--api-url`, `--api-user`, and `--api-token`. Workbench Agent can also read these from environment variables:

*   `WORKBENCH_URL`: API Endpoint URL (e.g., `https://workbench.example.com/api.php`)
*   `WORKBENCH_USER`: Workbench Username
*   `WORKBENCH_TOKEN`: Workbench User's API Token

If running a container, you have a few options:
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

Be sure to specify `-e` or `--env-file` before the image name. We recommend not exposing sensitive data in commands; use a `.env` file locally or pass secrets using Environment Variables when running in CI/CD. 

## Step 3. Run your first Scan!
Now you're ready to run some scans! Below are minimal examples you can use. For more information, visit the Wiki page for each command.

### Example 1: Scan a File
The [[quick-scan]] command quickly analyzes a single file to let you know if it originates from or contains snippets of an open source project.

```bash
workbench-agent \
    quick-scan \
    --path ./path/to/file
```

When running in a container, mount a volume with the scan target.
```bash
docker run \
    --env-file "*.env" \
    -v "*./src:/src" \
    workbench-agent-ce:latest \
    quick-scan \
    --path /src/file.java
```

### Example 2: Upload code to Workbench for analysis
The [[scan]] command analyzes archive files or directories by uploading them to a Project and Scan in Workbench for scanning, review, and reporting.

```bash
# Upload a Directory to a Workbench Project/Scan for analysis
workbench-agent scan \
    --project-name my-project \
    --scan-name my-scan \
    --path ./src
```
When running in a container, mount a volume with the scan target.
```bash
docker run \
    --env-file ".env" \
    -v ./src:/src \
    workbench-agent-ce:latest \
    scan \
    --project-name my-project \
    --scan-name my-scan \
    --path /src
```

### Example 3: Scan code in Git Repos
Instead of uploading code to Workbench, the [[scan-git]] tells Workbench to clone from a Git repo by referencing a branch, tag, or commit.

```bash
# Clone a Git Repo Branch to a Workbench Project/Scan for analysis
workbench-agent scan-git \
    --project-name git-project \
    --scan-name git-scan \
    --git-url https://github.com/fossid-ab/workbench-agent-ce \
    --git-branch main
```

When running in a container, no need to mount a volume.

```bash
# Clone a Git Repo Branch to a Workbench Project/Scan for analysis
docker run \
    --env-file ".env" \
    workbench-agent-ce:latest \
    scan-git \
    --project-name git-project \
    --scan-name git-scan \
    --git-url https://github.com/fossid-ab/workbench-agent-ce \
    --git-branch main
```

## What's Next?

Become familiar with each command by visiting its respective Wiki page! We also recommend reading [[Customizing Scan Operations]] to learn additional parameters beyond these minimal examples.