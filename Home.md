# Welcome to the Workbench Agent CE Wiki

The **Workbench Agent** is a command-line tool for interacting with **FossID Workbench**. This Community Edition (CE) is maintained by FossID's Customer Success Team and provides a modern, command-based interface for scanning, importing, and managing open source compliance workflows.

> 💡 **New to Workbench Agent?** Start with the [[Getting Started]] guide to get up and running!

---

## 📖 Documentation

### Essential Guides
- **[[Getting Started]]** - Installation, configuration, and your first scan
- **[[Configuration]]** - Environment variables, API credentials, and CLI options
- **[[Core Concepts]]** - Understanding projects, scans, and identification workflows

### Command Reference
Each command has detailed documentation with examples and use cases:

| Command | Description |
|---------|-------------|
| **[[scan]]** | Upload and scan local files or directories |
| **[[blind-scan]]** | Hash-based scanning for secure code analysis |
| **[[scan-git]]** | Clone and scan Git repositories (branch/tag/commit) |
| **[[import-da]]** | Import dependency analysis from ORT or FossID-DA |
| **[[import-sbom]]** | Import SPDX or CycloneDX SBOMs |
| **[[show-results]]** | Display licenses, components, vulnerabilities, and metrics |
| **[[evaluate-gates]]** | Enforce quality gates for CI/CD pipelines |
| **[[download-reports]]** | Generate and download reports (Excel, SPDX, CycloneDX) |
| **[[quick-scan]]** | Quick analysis of individual files |

### Advanced Topics
- **[[Customizing Scan Operations]]** - Scan Types to Run, Identification Reuse, and more
- **[[Optimizing Recurring Scans]]** - Tips for Maximizing Delta Scan and Identification Reuse
- **[[CI/CD Integration]]** - Pipeline examples and best practices

### Additional Resources
- **[[Troubleshooting]]** - Common issues and solutions
- **[[Migration Guide]]** - Moving from legacy (0.7.x) to modern syntax
- **[[FAQ]]** - Frequently asked questions
- **[[Exit Codes Reference]]** - Understanding command exit codes

---

## 🔗 Important Links

- **[Official Workbench Agent](https://github.com/fossid-ab/workbench-agent)** - Enterprise-supported version
- **[Report Issues](https://github.com/fossid-ab/workbench-agent-ce/issues)** - Bug reports and feature requests
- **[FossID Support Portal](https://support.fossid.com)** - Professional support (recommended for production use)

---

## 🆚 Workbench Agent CE vs. Official Agent

This Community Edition is maintained on a best-effort basis by FossID's Customer Success Team. For environments requiring SLA-backed support, please use the [official Workbench Agent](https://github.com/fossid-ab/workbench-agent).

**Key Differences:**
- ✅ Community Edition: Active community support, regular updates
- ✅ Official Agent: Enterprise SLA, priority support, guaranteed response times

---

## 📝 Contributing

We welcome contributions! Whether it's bug reports, feature requests, documentation improvements, or code contributions, your help makes Workbench Agent better for everyone.

- **[[Contributing Guidelines]]** - How to contribute to the project
- **[[Development Setup]]** - Setting up your development environment
- **[Pull Requests](https://github.com/fossid-ab/workbench-agent-ce/pulls)** - Submit your improvements

---

## 📜 License

Workbench Agent CE is licensed under the [MIT License](https://github.com/fossid-ab/workbench-agent-ce/blob/main/LICENSE).