# Welcome to the Workbench Agent CE Wiki

The **Workbench Agent** is a CLI for interacting with **FossID Workbench**. 

This Community Edition (CE) maintained by FossID's Customer Success Team provides functionality for scanning, retrieving results, evaluating gates in CI/CD, and more.

> **New to FossID?** We recommend starting with [[Core Concepts]] to learn FossID concepts such as `Projects`, `Scans`, and others mentioned in this Wiki.

---

## 📖 Documentation

### Essential Reading
- **[[Core Concepts]]** - Understanding projects, scans, and workflows
- **[[Getting Started]]** - Installation, configuration, and running a scan

### Command Reference
Reference the Documentation for each command to learn its usage and use cases:

| Command | Description |
|---------|-------------|
| **[[scan]]** | Upload Files or Directories to Workbench for Scanning |
| **[[blind-scan]]** | Hash a Scan Target and Upload Hashes to Workbench for Scanning |
| **[[scan-git]]** | Scan a Git Repository by cloning a branch, tag, or commit |
| **[[import-da]]** | Import dependency analysis results from ORT or FossID-DA |
| **[[import-sbom]]** | Import SPDX or CycloneDX SBOMs into Workbench |
| **[[show-results]]** | Show scan results or save to JSON for processing |
| **[[evaluate-gates]]** | Evaluate and enforce gates in your CI/CD pipelines |
| **[[download-reports]]** | Generate Workbench reports (Excel, SPDX, CycloneDX) |
| **[[quick-scan]]** | Quickly analyze a single file |

### Which Scan Method should you use?
The difference between Scan, Blind-Scan, and Scan-Git is how a codebase is onboarded into Workbench for scanning. You can mix and match based on the use case.

### Can I change scanning behaviors?
Regardless of which scan method you use, all three have settings for which scans run, Identification Reuse, and more. Please reference **[[Customizing Scan Operations]]** for more information on the settings you can change.

### Additional Resources
- **[[FAQ]]** - Frequently asked questions

---

## 🔗 Important Links

- **[Official Workbench Agent](https://github.com/fossid-ab/workbench-agent)** - Engineering-supported version
- **[Report Issues](https://github.com/fossid-ab/workbench-agent-ce/issues)** - File Bug Reports and Improvement Ideas
- **[FossID Support Portal](https://support.fossid.com)** - Get help from CS and Support Teams

---

## 📜 License

Workbench Agent CE is licensed under the [MIT License](https://github.com/fossid-ab/workbench-agent-ce/blob/main/LICENSE).