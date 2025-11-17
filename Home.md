# Welcome to the Workbench Agent CE Wiki

The **Workbench Agent** is a command-line tool for interacting with **FossID Workbench**. This Community Edition (CE) is maintained by FossID's Customer Success Team and provides a modern, command-based interface for scanning, importing, and managing open source compliance workflows.

> 💡 **New to Workbench Agent?** Start with the [[Getting Started]] guide to get up and running!

---

## 📖 Documentation

### Essential Guides
- **[[Getting Started]]** - Installation, configuration, and your first scan
- **[[Core Concepts]]** - Understanding projects, scans, and identification workflows

### Command Reference
Reference the Documentation for each command to learn its usage and use cases:

| Command | Description |
|---------|-------------|
| **[[scan]]** | Upload Local Files or Directories to Workbench for Scanning |
| **[[blind-scan]]** | Hash a Local Scan Target and only Upload Hashes to Workbench for Scanning |
| **[[scan-git]]** | Scan a Git Repository by cloning a branch, tag, or commit |
| **[[import-da]]** | Import dependency analysis results from ORT or FossID-DA |
| **[[import-sbom]]** | Import SPDX or CycloneDX SBOMs for viewing in Workbench |
| **[[show-results]]** | Show various kinds of results for a completed scan |
| **[[evaluate-gates]]** | Evaluate and enforce quality gates in your CI/CD pipelines |
| **[[download-reports]]** | Generate various reports from Workbench (Excel, SPDX, CycloneDX) |
| **[[quick-scan]]** | Quickly analyze a single file |

### Advanced Topics
- **[[Customizing Scan Operations]]** - Scan Types to Run, Identification Reuse, and more
- **[[Optimizing Recurring Scans]]** - Tips for Maximizing Delta Scan and Identification Reuse

### Additional Resources
- **[[FAQ]]** - Frequently asked questions

---

## 🔗 Important Links

- **[Official Workbench Agent](https://github.com/fossid-ab/workbench-agent)** - Enterprise-supported version
- **[Report Issues](https://github.com/fossid-ab/workbench-agent-ce/issues)** - Bug reports and feature requests
- **[FossID Support Portal](https://support.fossid.com)** - Professional support (recommended for production use)

---

## 🆚 Workbench Agent CE vs. Official Agent

This Community Edition is maintained on a best-effort basis by FossID's Customer Success Team. For environments requiring SLA-backed support, please use the [official Workbench Agent](https://github.com/fossid-ab/workbench-agent).

**Key Differences:**
- ✅ Community Edition: Upstream Edition, Support by CS Team, more frequent updates
- ✅ Official Agent: Downstream Edition, Support by Engineering, Enterprise SLA

---

## 📝 Contributing

We welcome contributions! Whether it's bug reports, feature requests, documentation improvements, or code contributions, your help makes Workbench Agent better for everyone.

---

## 📜 License

Workbench Agent CE is licensed under the [MIT License](https://github.com/fossid-ab/workbench-agent-ce/blob/main/LICENSE).