# Core Concepts

This page explains fundamental concepts in FossID Workbench and the Workbench Agent.

## Projects and Scans
The hierarchy in Workbench consists of two levels: **Projects** and **Scans**. On the CLI, identify the target project and scan with `--project-name` and `--scan-name`.

Projects can represent applications, repositories, or individual components - it depends on you! When deciding what should be a Project, consider the following:
* User Access, Component Approvals, and License Policies are set at the Project level. 
* Users with access to a Project can access all Scans inside that Project.
* Project reports aggregate reports from all Scans inside that Project.

> The [Support Wiki](https://support.fossid.com) has a Best Practice guide around [Structuring Scans and Projects](https://fossid.atlassian.net/servicedesk/customer/kb/view/372965437?source=shareable-url).

### Project and Scan Codes (Advanced)
Workbench also assigns each project and scan an internal **code** — a stable identifier separate from the display name. Most workflows can rely on names alone; the agent finds or creates projects and scans by name automatically.

Use `--project-code` and `--scan-code` when you need to target Workbench by code instead of name — for example, when integrating with systems that store Workbench codes, or when you must pin a specific scan identifier in CI. Allowed combinations:

| Project flag | Scan flag | Typical use |
|---|---|---|
| `--project-name` | `--scan-name` | Default — names for both |
| `--project-code` | `--scan-name` | Project by code, scan by name |
| `--project-code` | `--scan-code` | Both by code |

To protect against accidental overwrites, you cannot combine `--project-name` with `--scan-code`. If you use `--scan-code`, you must also provide `--project-code`.

Command guides in this wiki use names in examples. Run any command with `-h` to see code options on commands that support them.

## Supported Methods for Analyzing Code
Workbench Agent supports the following methods for analyzing code:
* **Upload Code to Workbench** - provided by the [[scan]] command
* **Upload Hashes to Workbench** - provided by the [[blind-scan]] command
* **Clone a Git Repo from Workbench** - provided by the [[scan-git]] command
* **Analyze a Project at Build Time** - provided by the [[analyze]] command

More information around each method can be found in each command's documentation.

## Available Scan Operations
Regardless of how you provide the code to scan, you can run various scan operations:
* **Signature Scanning** - finds unmanaged open source components and code snippets
* **License and Copyright Extraction** - finds file-level licenses and copyrights
* **Dependency Analysis** - processes package manager manifests to calculate dependencies

## Ways to Identify OSS
When using Signature Scanning, you will confirm the presence of Unmanaged Open Source by Performing Identifications. You can either manually or automatically apply Identifications, depending on your desired workflow.
* **Automatic Identification**: Workbench creates Identifications using the top scored match, which you then review and correct as needed
* **Manual Identification**: Audit your code as an Auditor would, reviewing matches and ultimately choosing the correct one

Visit [[Customizing Scan Operations]] for more information on each of these.

## What's Next?
With this base understanding, you're now ready to get started! 
- **[[Container Getting Started]]** - Run WB-Agent as a Container
- **[[Python Getting Started]]** - Run WB-Agent with Python

