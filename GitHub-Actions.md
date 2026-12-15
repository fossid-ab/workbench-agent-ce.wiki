# GitHub Actions

How [[SCM Annotations]] work in GitHub Actions: what developers see, example workflows, code scanning, and troubleshooting. For the options and modes, see [[SCM Annotations]].

`--annotate` detects GitHub Actions from `GITHUB_ACTIONS=true`, which the runner sets. Use `--annotate github` to name it explicitly.

## What developers see

**Annotations.** Each gate with findings gets one annotation: an error when the gate fails the job, otherwise a warning. It says what the gate found and links to where to act on it in Workbench:

```text
FossID: Pending files gate failed
5 files are pending identification.
Review Pending IDs in Workbench: https://workbench.example.com/nui/scans/42/audit/pending

FossID: Identified files with policy warnings
51 identified files have policy warnings.
Review policy warnings in identified files: https://workbench.example.com/nui/scans/42/audit/identified

FossID: Dependencies with policy warnings
522 dependencies have policy warnings.
Review policy warnings in dependencies: https://workbench.example.com/nui/scans/42/audit/dependencies
```

Annotations show on the run's summary page and in the commit's checks, on pull requests and on manual (`workflow_dispatch`), push and scheduled runs alike. A gate that could not be read from Workbench gets one annotation saying so.

**Job summary.** The run's summary page gets a "FossID gate results" section: the overall result, a table with each gate's result and links to Workbench, and a table of every finding with its risk, location and link.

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
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: fossid-gate-results
          path: fossid-gate-results.json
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

With `--annotation-mode detailed`, the command also writes `fossid-gate-results.sarif` (or `--annotate-path`) with every finding that has a file, such as pending files with their snippet lines. Upload it to GitHub code scanning, which lists the findings in the Security tab, tracks them across runs, and shows new ones on the pull request's changed lines. Findings about the whole scan, such as vulnerable components and policy warnings, stay in the annotations and job summary.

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
            --fail-on-vuln-severity high \
            --annotate --annotation-mode detailed
      - uses: github/codeql-action/upload-sarif@v4
        if: always() && hashFiles('fossid-gate-results.sarif') != ''
        with:
          sarif_file: fossid-gate-results.sarif
          category: fossid
```

`if: always()` uploads the findings even when a gate fails the job; the `hashFiles` check skips the upload if the command stopped before writing the file.

`detailed` is a good fit for scans of a branch, such as `main`, where code scanning tracks findings over time. For pull request scans, `summary` is usually enough.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Warning that no supported CI was detected | In a container, `GITHUB_ACTIONS` was not passed in. Add `-e GITHUB_ACTIONS`, or use `--annotate github`. |
| No job summary | `GITHUB_STEP_SUMMARY` was not passed into the container, or its directory (`$RUNNER_TEMP`) was not mounted. |
| No `fossid-gate-results.json` or SARIF in the workspace | In a container, the checkout was not mounted as the working directory (`-v "$GITHUB_WORKSPACE:/work" -w /work`). |
| SARIF upload fails with a permission error | The job needs `security-events: write`, and private repositories need GitHub Advanced Security. |
| SARIF upload skipped on a fork's pull request | GitHub does not let pull requests from forks upload to code scanning. |
| Findings point at the wrong files or line 1 | Run the command from the root of the checkout that was scanned. |
