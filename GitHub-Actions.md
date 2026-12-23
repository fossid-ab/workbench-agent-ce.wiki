# GitHub Actions

How [[SCM Annotations]] work in GitHub Actions: what developers see, example workflows, code scanning, and troubleshooting. For the options and modes, see [[SCM Annotations]].

`--annotate` detects GitHub Actions from `GITHUB_ACTIONS=true`, which the runner sets. Use `--annotate github` to name it explicitly.

## What developers see

**Annotations.** Each gate that found something gets one annotation: an error when the gate fails the job, otherwise a warning. It says what the gate found, what to do, and where:

```text
FossID: Pending files gate failed
5 files have matches to review. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/pending

FossID: Identified files with policy warnings
51 files have policy warnings. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/identified

FossID: Dependencies with policy warnings
522 dependencies have policy warnings. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/dependencies
```

Annotations show on the run's summary page and in the commit's checks, on pull requests and on manual (`workflow_dispatch`), push and scheduled runs alike. A gate that could not be read from Workbench gets one annotation saying so.

**Job summary.** The run's summary page gets a "FossID gate results" section: the overall result, and a table with what each gate found and links to Workbench. In `detailed` mode, a second table lists what fails the job, with its risk, location and what to do.

**Code scanning** (`detailed` mode). See [Code scanning](#code-scanning-detailed) below.

No token or extra permission is needed for annotations or the job summary: they come from the job log.

## Example workflow

Run the command from the root of the checkout, so file paths match the repository:

```yaml
jobs:
  fossid:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # ... scan the checkout with workbench-agent ...
      - name: Check FossID gates
        env:
          WORKBENCH_URL: ${{ secrets.WORKBENCH_URL }}
          WORKBENCH_USER: ${{ secrets.WORKBENCH_USER }}
          WORKBENCH_TOKEN: ${{ secrets.WORKBENCH_TOKEN }}
        run: |
          workbench-agent evaluate-gates \
            --project-name my-project \
            --scan-name "PR-${{ github.event.pull_request.number }}" \
            --fail-on-pending --fail-on-vuln-severity high \
            --annotate
```

## With the container image

Pass GitHub's environment in and mount the checkout, so the CI is detected, the job summary is written and the output files land in the workspace:

```yaml
      - name: Check FossID gates
        env:
          WORKBENCH_URL: ${{ secrets.WORKBENCH_URL }}
          WORKBENCH_USER: ${{ secrets.WORKBENCH_USER }}
          WORKBENCH_TOKEN: ${{ secrets.WORKBENCH_TOKEN }}
        run: |
          docker run --rm \
            -e WORKBENCH_URL -e WORKBENCH_USER -e WORKBENCH_TOKEN \
            -e GITHUB_ACTIONS -e GITHUB_STEP_SUMMARY \
            -v "$RUNNER_TEMP:$RUNNER_TEMP" \
            -v "$GITHUB_WORKSPACE:/work" -w /work \
            ghcr.io/fossid-ab/workbench-agent-ce:edge \
            evaluate-gates --project-name my-project --scan-name main \
            --fail-on-pending --annotate
```

`GITHUB_STEP_SUMMARY` is a file under `$RUNNER_TEMP`, hence that mount. Switch `:edge` to `:latest` once a release includes annotations.

## Code scanning (`detailed`)

With `--annotation-mode detailed`, the command also writes `fossid-gate-results.sarif` (or the `--annotation-file-path`) with what fails the job and has a file:

| Finding | Where |
|---|---|
| Pending files | The snippet's lines, or line 1 for a full-file match |
| Identified files with policy warnings | Line 1 of the file |
| Vulnerable dependencies, and dependencies with policy warnings | The line of the manifest that brings them in, such as `package.json` or `requirements.txt` |

Upload it to GitHub code scanning, which lists the findings in the Security tab, tracks them across runs, and shows new ones on the pull request's changed lines. Vulnerabilities also get GitHub's severity label (Critical, High, Medium or Low).

Component approvals, vulnerable components that are not dependencies, and dependencies whose manifest is unknown have no file, so they are only in the job summary.

Code scanning needs GitHub Advanced Security on private repositories, and the `security-events: write` permission. Pull requests from forks cannot upload.

```yaml
jobs:
  fossid:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      # ... scan the checkout with workbench-agent ...
      - name: Check FossID gates
        env:
          WORKBENCH_URL: ${{ secrets.WORKBENCH_URL }}
          WORKBENCH_USER: ${{ secrets.WORKBENCH_USER }}
          WORKBENCH_TOKEN: ${{ secrets.WORKBENCH_TOKEN }}
        run: |
          workbench-agent evaluate-gates \
            --project-name my-project --scan-name main \
            --fail-on-pending --fail-on-policy --fail-on-vuln-severity high \
            --annotate --annotation-mode detailed
      - uses: github/codeql-action/upload-sarif@v4
        if: always() && hashFiles('fossid-gate-results.sarif') != ''
        with:
          sarif_file: fossid-gate-results.sarif
          category: fossid
```

`if: always()` uploads the findings even when a gate fails the job; the `hashFiles` check skips the upload if the command stopped before writing the file.

Run it on pull requests and on your default branch, with the same `--fail-on-*` options. Code scanning compares the two, so a pull request shows only what it adds.

Give each kind of scan its own `category`, and use the same one on pull requests and the default branch. If a pull request has two scans, for example one of its changed files and one of the whole branch, give them different categories so that one upload does not replace the other.

## Complete workflows

This repository scans itself with these, using the container image:

- [Scan the files a pull request changes](https://github.com/fossid-ab/workbench-agent-ce/blob/main/.github/workflows/dogfood-pr-diffscan.yml)
- [Scan a pull request's branch, with its dependencies](https://github.com/fossid-ab/workbench-agent-ce/blob/main/.github/workflows/dogfood-pr-scangit.yml)
- [Delete a pull request's scans when it closes](https://github.com/fossid-ab/workbench-agent-ce/blob/main/.github/workflows/dogfood-pr-scan-cleanup.yml)
- [Scan the default branch](https://github.com/fossid-ab/workbench-agent-ce/blob/main/.github/workflows/dogfood-scan-git.yml), which pull requests are compared with

## Troubleshooting

| Symptom | Cause |
|---|---|
| Warning that no supported CI was detected | In a container, `GITHUB_ACTIONS` was not passed in. Add `-e GITHUB_ACTIONS`, or use `--annotate github`. |
| No job summary | `GITHUB_STEP_SUMMARY` was not passed into the container, or its directory (`$RUNNER_TEMP`) was not mounted. |
| No `fossid-gate-results.sarif` in the workspace | It is written only in `detailed` mode. |
| The same, in `detailed` mode | In a container, the checkout was not mounted as the working directory (`-v "$GITHUB_WORKSPACE:/work" -w /work`). |
| SARIF upload fails with a permission error | The job needs `security-events: write`, and private repositories need GitHub Advanced Security. |
| SARIF upload skipped on a fork's pull request | GitHub does not let pull requests from forks upload to code scanning. |
| Dependencies are missing from code scanning | Scan with `--run-dependency-analysis`, and run `evaluate-gates` from the checkout: the manifests are read there. In a container, mount it. |
| Warning "No log file" | The working directory is read-only, for example a checkout mounted with `:ro`. The command carries on without its log. |
| Findings point at the wrong files or line 1 | Run the command from the root of the checkout that was scanned. |
