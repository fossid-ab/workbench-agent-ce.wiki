# Getting Started

Welcome to Workbench Agent CE! This guide will help you get up and running quickly.

New to FossID? We recommend first reading [[Core Concepts]] to learn about projects, scans, and other terms.

## Prerequisites

- FossID Workbench instance with API access
- Python 3.9 or greater
- A sample codebase to analyze

# Step 1. Install the Workbench Agent

```bash
# Clone the Repository:
git clone https://github.com/fossid-ab/workbench-agent-ce
cd workbench-agent-ce

#Install Dependencies:
pip install .

# Verify it works with the main help message
workbench-agent --help
```

## Step 2. Set up Credentials
You can provide credentials to Workbench with the dash-separated `--api-url`, `--api-user`, and `--api-token` arguments or by setting these environment variables:

*   `WORKBENCH_URL`: API Endpoint URL (e.g., `https://workbench.example.com/api.php`)
*   `WORKBENCH_USER`: Workbench Username
*   `WORKBENCH_TOKEN`: Workbench User's API Token

The Workbench Agent will automatically read these environment variables if set.

# Step 3. Run a Scan

To scan a single file with [[quick-scan]]
```bash
# Scan a Single File with Quick Scan
workbench-agent quick-scan \
    --path ./path/to/file
```

Upload code to Workbench for analysis with [[scan]]
```bash
# Upload a Directory to a Workbench Project/Scan for analysis
workbench-agent scan \
    --project-name project \
    --scan-name scan \
    --path ./path-to-file
```

Scan code in Git Repos with [[scan-git]]
```bash
# Clone a Git Repo Branch to a Workbench Project/Scan for analysis
workbench-agent scan-git \
    --project-name git-project \
    --scan-name git-scan \
    --git-url https://github.com/fossid-ab/workbench-agent-ce \
    --git-branch main
```