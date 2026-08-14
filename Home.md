# Welcome to the Workbench Agent CE Wiki

The **Workbench Agent** is a CLI for interacting with **FossID Workbench** and provides functionality for scanning, retrieving results, evaluating gates in CI/CD, and more.

> **New to FossID?** We recommend starting with [[Core Concepts]] to learn FossID concepts such as `Projects`, `Scans`, and others mentioned in this Wiki.

---

## 📖 Documentation

### Getting Started
- **[[Container Getting Started]]** - Running WB-Agent as a Container
- **[[Container Image with Toolbox]]** - Bake FossID Toolbox into a local image
- **[[Python Getting Started]]** - Running WB-Agent with Python

### Command Reference
Reference the Documentation for each command to learn its usage and use cases:

| Command | Description |
|---------|-------------|
| **[[scan]]** | Upload Files or Directories to Workbench for Scanning |
| **[[blind-scan]]** | Hash a Scan Target and Upload Hashes to Workbench for Scanning |
| **[[scan-git]]** | Scan a Git Repository by cloning a branch, tag, or commit |
| **[[analyze]]** | Run FossID Toolbox DA pipeline mode and import results (Bazel: also KB-scans first-party sources) |
| **[[import-da]]** | Import dependency analysis results from ORT or FossID-DA |
| **[[import-sbom]]** | Import SPDX or CycloneDX SBOMs into Workbench |
| **[[show-results]]** | Show scan results or save to JSON for processing |
| **[[evaluate-gates]]** | Evaluate and enforce gates in your CI/CD pipelines |
| **[[download-reports]]** | Generate Workbench reports (Excel, SPDX, CycloneDX) |
| **[[quick-scan]]** | Quickly analyze a single file |

### Which Scan Method should you use?
The difference between Scan, Blind-Scan, and Scan-Git is how a codebase is onboarded into Workbench for scanning. You can mix and match based on the use case.

Use **[[analyze]]** when you want the build tool's own resolved dependency graph (via FossID Toolbox pipeline mode) imported into the same Scan as a first-party KB scan. First pass supports Bazel; see [[analyze (Bazel)|analyze-bazel]].

### Can I change scanning behaviors?
Regardless of which scan method you use, all three have settings for which scans run, Identification Reuse, and more. Please reference **[[Customizing Scan Operations]]** for more information on the settings you can change.

### Additional Resources
- **[[FAQ]]** - Frequently asked questions

---

## 🔗 Important Links

- **[Report Issues](https://github.com/fossid-ab/workbench-agent-ce/issues)** - File Bug Reports and Improvement Ideas
- **[FossID Support Portal](https://support.fossid.com)** - Get help from CS and Support Teams

---

## 📜 License

Workbench Agent CE is licensed under the [MIT License](https://github.com/fossid-ab/workbench-agent-ce/blob/main/LICENSE).