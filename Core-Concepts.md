# Core Concepts

This page explains the fundamental concepts of FossID Workbench and Workbench Agent.

## Projects and Scans
The hierarchy in Workbench consists of two levels: Projects and Scans. 

Projects can represent applications, repositories, or individual components - it depends on you! When deciding what should be a Project, consider the following:
* User Access, Component Approvals, and License Policies are set at the Project level. 
* Users with access to a Project can access all Scans inside that Project.
* Project reports aggregate reports from all Scans inside that Project.

A Best Practice guide for Structuring Scans and Projects lives in the [Support Wiki](https://support.fossid.com).

## Supported Methods for Analyzing Code
You will analyze code in Scans - and the code to analyze can be provided the following ways:
* Upload Code to Workbench - provided by the [[scan]] command
* Upload Hashes to Workbench - provided by the [[blind-scan]] command
* Clone a Git Repo to Workbench - provided by the [[scan-git]] command

More information around each method can be found in each command's documentation.

## Available Scan Operations
Regardless of how you provide the code to scan, you can run various scan operations:
* Signature Scanning - finds unmanaged open source components and code snippets
* License and Copyright Extraction - finds file-level licenses and copyrights
* Dependency Analysis - processes package manager manifests to calculate dependencies

Visit [[Customizing-Scan-Operations]] for more information on each of these.

## Ways to Identify OSS
When using Signature Scanning, you will confirm the presence of Unmanaged Open Source by Performing Identifications. You can either manually or automatically apply Identifications, depending on your desired workflow.
* Automatic Identification: Workbench identify any OSS using the most likely match, which you then review and correct as needed
* Manual Identification: Audit your code as an Auditor would, reviewing matches and ultimately choosing the correct one

Visit [[Optimizing-Recurring-Scans]] to learn how to reduce Identification work over time.

## What's Next?
With this base understanding, you're now ready for the [[Getting-Started]] guide!

