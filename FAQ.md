# FAQ

Frequently asked questions about Workbench Agent CE.

## General Questions

### What is Workbench Agent CE?

Workbench Agent CE is a command-line tool for interacting with FossID Workbench. It's maintained by FossID's Customer Success Team on a best-effort basis. The "CE" stands for Community Edition.

### Do I need a FossID Workbench instance?

Yes. Workbench Agent CE is a client tool that connects to a FossID Workbench server. You need:
- A FossID Workbench instance (cloud or on-premise)
- API credentials (username and token)

### Is Workbench Agent CE free?

Yes, Workbench Agent CE is free and open source (MIT License). However, you still need a FossID Workbench license for the backend service.

### Which Python versions are supported?

Python 3.9 or higher is required. Python 3.10 or 3.11 is recommended.

### Where do I get API credentials?

1. Log into your FossID Workbench instance
2. Navigate to user settings
3. Generate an API token
4. Use your username and the generated token

## Git Integration

### Does it work with private Git Repos in GitLab, Bitbucket, etc.?

Yes! As long as a SSH Key is set in the Workbench instance, and the Git repository is accessible via HTTPS, Workbench can clone private repos.

## Security and Privacy

### Is my source code secure?

Yes. Source code is:
- Transmitted over HTTPS
- Stored on your FossID Workbench instance
- Not uploaded to the FossID KB

For maximum security, use [[blind-scan]] which only uploads file hashes.

### Can I scan without uploading source code to Workbench?

Yes! Use blind scanning:

```bash
workbench-agent blind-scan /path/to/code
```

Only file hashes are uploaded, not actual source code.

See [[blind-scan]] for details.


