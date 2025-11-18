# Workbench SDK - Quick Start Guide

## Overview

Inside the /api folder is a Python SDK for interacting with the FossID Workbench API. 

## Installation

### From Source (Current Setup)

Since the SDK is embedded in the workbench-agent package:

```bash
# Clone the repository
git clone https://github.com/fossid-ab/workbench-agent-ce
cd workbench-agent-ce

# Install the package (includes SDK)
pip install .
```

### Requirements

- Python 3.9 or higher
- Access to a FossID Workbench instance (version 24.3.0+)
- Workbench API credentials (URL, username, and API token)

### Version Compatibility

The SDK checks version compatibility when connecting to Workbench:

- **Minimum Required Version**: Workbench 24.3.0
- **SDK Version Strategy**: once the SDK is separated to its own repo, SDK versions will match Workbench versions
  - SDK 24.3.x → Workbench 24.3.x
  - SDK 25.2.x → Workbench 25.2.x (future)

If the Workbench server version is incompatible, a `CompatibilityError` is raised on initialization.

## Quick Start

### Basic Connection

```python
from workbench_agent.api import WorkbenchClient

# Initialize the client
client = WorkbenchClient(
    api_url="https://workbench.example.com/api.php",
    api_user="your_username",
    api_token="your_api_token"
)

# The client automatically checks version compatibility on initialization
print(f"Connected to Workbench {client.get_workbench_version()}")
```

### Your First API Call

```python
# List all projects
projects = client.projects.list()
for project in projects:
    print(f"Project: {project['project_name']} (Code: {project['project_code']})")

```

## SDK Architecture

The SDK is organized into two main categories and follows a clean architecture pattern:

```
WorkbenchClient (Main Entry Point)
    │
    ├── Clients (Direct API Operations)
    │   ├── projects → ProjectsClient
    │   ├── scans → ScansClient
    │   ├── uploads → UploadsClient
    │   ├── vulnerabilities → VulnerabilitiesClient
    │   ├── quick_scan → QuickScanClient
    │   └── internal → InternalClient
    │
    └── Services (High-Level Orchestration)
        ├── resolver → ResolverService
        ├── status_check → StatusCheckService
        ├── reports → ReportService
        ├── results → ResultsService
        ├── scan_operations → ScanOperationsService
        └── waiting → WaitingService
```

### Clients (Direct API Operations)

Clients provide direct access to Workbench API operations, organized by domain:

| Client | Purpose | Common Operations |
|--------|---------|-------------------|
| `client.projects` | Project management | List, create, update projects; generate reports |
| `client.scans` | Scan operations | List, create, run scans; check status |
| `client.uploads` | File uploads | Upload scan targets, SBOM files, dependency analysis results |
| `client.vulnerabilities` | Security queries | Query vulnerability data |
| `client.quick_scan` | Quick scanning | Perform quick file scans |
| `client.internal` | Internal operations | Get server config, check version |

### Services (High-Level Orchestration)

Services coordinate multiple API calls for complex workflows:

| Service | Purpose | Use Cases |
|---------|---------|-----------|
| `client.resolver` | Resolve/create resources | Find or create projects and scans by name |
| `client.status_check` | Check operation status | Monitor async operations |
| `client.reports` | Report generation | Generate and validate reports |
| `client.results` | Result aggregation | Fetch and aggregate scan results |
| `client.scan_operations` | Scan execution | Execute scans with standardized behavior |
| `client.waiting` | Wait for completion | Wait for scans, reports, etc. to complete |

### When to use Clients vs Services
- **Use Clients** when you want fine control over API operations
- **Use Services** when you want high-level workflows that handle multiple steps



## Error Handling

The SDK provides a exception hierarchy for error handling:

```python
from workbench_agent.api import (
    WorkbenchClient,
    WorkbenchApiError,      # Base exception
    ApiError,               # API-level errors
    NetworkError,           # Network/connectivity errors
    AuthenticationError,    # Authentication failures
    NotFoundError,          # Resource not found
    ScanNotFoundError,      # Specific scan not found
    ProjectNotFoundError,   # Specific project not found
    ResourceExistsError,    # Resource already exists
    ProcessError,           # Process execution errors
    ProcessTimeoutError,    # Process timeout
    CompatibilityError,     # Version incompatibility
)

try:
    client = WorkbenchClient(api_url, api_user, api_token)
    scan_info = client.scans.get_scan_information("NONEXISTENT")
    
except AuthenticationError as e:
    print(f"Authentication failed: {e}")
    print(f"Check your credentials")
    
except ScanNotFoundError as e:
    print(f"Scan not found: {e}")
    print(f"Available scans: {client.scans.list()}")
    
except NetworkError as e:
    print(f"Network error: {e}")
    print(f"Check your connection to: {client.api_url}")
    
except CompatibilityError as e:
    print(f"Version mismatch: {e}")
    print(f"This SDK requires Workbench 24.3.0+")
    
except ApiError as e:
    print(f"API error: {e}")
    if hasattr(e, 'details'):
        print(f"Details: {e.details}")
        
except WorkbenchApiError as e:
    # Catch-all for any SDK exception
    print(f"Workbench SDK error: {e}")
```

### Example Scripts

Check out the `workbench-agent` CLI source code for real-world examples:
- **Project/Scan Creation**: `src/workbench_agent/handlers/scan.py`
- **Report Generation**: `src/workbench_agent/handlers/download_reports.py`
- **Results Processing**: `src/workbench_agent/handlers/show_results.py`

### Getting Help

- **API Documentation**: Check the inline docstrings for detailed parameter descriptions
- **Source Code**: The SDK is well-documented in `src/workbench_agent/api/`

Happy coding! 🚀

