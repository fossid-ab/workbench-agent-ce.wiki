# Getting Started - Python

Welcome to the Workbench Agent CE! This guide will help you get up and running using Python.

## Prerequisites
Before you continue, ensure you have access to:
- A live FossID Workbench 24.3 or later instance
- Python 3.10 or greater (if running with python)
- A sample codebase to analyze

Once all prerequisites are met, continue!

## Step 1: Download & Build the Workbench Agent
These steps guide you through installing the Workbench Agent.

### First, Clone the Repo
```bash
git clone https://github.com/fossid-ab/workbench-agent-ce
cd workbench-agent-ce
```

### Next, Install Dependencies
```bash
python -m venv .env
pip install .
```

## Finally, Verify the Install
```bash
workbench-agent --help
```

Seeing the Help message lets you know the Workbench Agent is ready!

## Step 2: Configure Credentials
The Workbench Agent needs credentials to Workbench for most operations. These can be provided with `--api-url`, `--api-user`, and `--api-token`. Workbench Agent can also read these from environment variables:

*   `WORKBENCH_URL`: API Endpoint URL (e.g., `https://workbench.example.com/api.php`)
*   `WORKBENCH_USER`: Workbench Username
*   `WORKBENCH_TOKEN`: Workbench User's API Token

As a best practice, we recommend not exposing sensitive data in commands; pass secrets using Environment Variables when running in CI/CD. 

## Step 3. Run your first Scan!
Now you're ready to run some scans! Below are minimal examples you can use. 

### Example 1: Scan a File
The [[quick-scan]] command quickly analyzes a single file to let you know if it originates from or contains snippets of an open source project.

```bash
workbench-agent \
    quick-scan \
    --path ./path/to/file
```

Note: Quick Scan is stateless and does not create a Scan in Workbench.

### Example 2: Upload code to Workbench for analysis
The [[scan]] command analyzes files or directories by uploading them to a Project and Scan in Workbench.

```bash
workbench-agent scan \
    --project-name my-project \
    --scan-name my-scan \
    --path ./src
```

### Example 3: Scan code in Git Repos
Instead of uploading code to Workbench, the [[scan-git]] tells Workbench to clone from a Git repo branch, tag, or commit.

```bash
workbench-agent scan-git \
    --project-name git-project \
    --scan-name git-scan \
    --git-url https://github.com/fossid-ab/workbench-agent-ce \
    --git-branch main
```

## What's Next?

Become familiar with each command by visiting its respective Wiki page! We also recommend reading [[Customizing Scan Operations]] to learn additional parameters beyond these minimal examples.