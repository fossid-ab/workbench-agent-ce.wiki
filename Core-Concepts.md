# Core Concepts

This page explains fundamental concepts in FossID Workbench and the Workbench Agent.

## Projects and Scans
The hierarchy in Workbench consists of two levels: **Projects** and **Scans**. On the CLI, use `--project` and `--scan` (the longer `--project-name` and `--scan-name` still work). 

Projects can represent applications, repositories, or individual components - it depends on you! When deciding what should be a Project, consider the following:
* User Access, Component Approvals, and License Policies are set at the Project level. 
* Users with access to a Project can access all Scans inside that Project.
* Project reports aggregate reports from all Scans inside that Project.

> The [Support Wiki](https://support.fossid.com) has a Best Practice guide around [Structuring Scans and Projects](https://fossid.atlassian.net/servicedesk/customer/kb/view/372965437?source=shareable-url).

## Supported Methods for Analyzing Code
Workbench Agent supports the following methods for analyzing code:
* **Upload Code to Workbench** - provided by the [[scan]] command
* **Upload Hashes to Workbench** - provided by the [[blind-scan]] command
* **Clone a Git Repo from Workbench** - provided by the [[scan-git]] command
* **Analyze a build-tool project** - provided by the [[analyze]] command (Toolbox DA pipeline + optional first-party KB scan)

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

