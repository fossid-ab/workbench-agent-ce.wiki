# GitLab CI

How [[SCM Annotations]] work in GitLab CI: what developers see, an example pipeline, the two modes, and troubleshooting. For the options and modes, see [[SCM Annotations]].

`--annotate` detects GitLab CI from `GITLAB_CI=true`, which the runner sets. Use `--annotate gitlab` to name it explicitly, for example to write the report outside CI.

> Annotations are new after release 0.14.1. Until the next release, use the `:edge` container image or install from `main`.

## What developers see

**Code Quality widget.** The command writes a [Code Quality report](https://docs.gitlab.com/ci/testing/code_quality/), `fossid-code-quality.json`. Uploaded as `artifacts:reports:codequality`, its entries show in the merge request's Code Quality widget, which is available on every GitLab tier. Each entry says what was found and links to where to act on it in Workbench:

```text
Blocker   3 files have matches to review. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/pending   in .:1
Minor     51 files have policy warnings. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/identified   in .:1
Minor     522 dependencies have policy warnings. Review them in Workbench. https://workbench.example.com/nui/scans/42/audit/dependencies   in .:1
```

Severity is `blocker` when the finding fails the job (its gate's `--fail-on-*` option is set), and otherwise follows its risk:

| Finding | GitLab severity |
|---|---|
| Fails the job | Blocker |
| Critical risk, such as a critical vulnerability | Critical |
| High risk, such as a high vulnerability or a rejected component | Major |
| Medium risk, such as policy warnings | Minor |
| Low or informational, such as pending files | Info |

**Only what changed.** The widget compares the merge request's report with the latest one on the target branch and lists the entries that are new or resolved. Run the job on the target branch too (see the example below), or every entry shows as new.

**In the diff** (`detailed` mode, GitLab Ultimate). Entries with a file show next to its lines in the merge request's Changes tab. GitLab Premium and Ultimate also list every entry in the pipeline's Code Quality tab.

No token or extra permission is needed: GitLab reads the report from the job's artifacts.

## Example pipeline

Run the command from the root of the checkout, so file paths match the repository. Set `WORKBENCH_URL`, `WORKBENCH_USER` and `WORKBENCH_TOKEN` as CI/CD variables, with the token masked.

```yaml
fossid-gates:
  stage: test
  script:
    # ... scan the checkout with workbench-agent ...
    - workbench-agent evaluate-gates
        --project-name my-project
        --scan-name "$FOSSID_SCAN"
        --fail-on-pending --fail-on-vuln-severity high
        --annotate
  artifacts:
    when: always            # keep the report when a gate fails the job
    reports:
      codequality: fossid-code-quality.json
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      variables:
        FOSSID_SCAN: "MR-$CI_MERGE_REQUEST_IID"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH   # the widget's baseline
      variables:
        FOSSID_SCAN: "$CI_DEFAULT_BRANCH"
```

`artifacts: when: always` uploads the report even when a gate fails the job, which is when it matters most.

## With the container image

The image's entrypoint is `workbench-agent`; GitLab needs it cleared to run the job's script. GitLab runs the script in the checkout and passes its environment in, so the CI is detected and the files land where the artifacts expect them:

```yaml
fossid-gates:
  image:
    name: ghcr.io/fossid-ab/workbench-agent-ce:edge
    entrypoint: [""]
  script:
    - workbench-agent evaluate-gates --project-name my-project --scan-name main
        --fail-on-pending --annotate
  artifacts:
    when: always
    reports:
      codequality: fossid-code-quality.json
```

Switch `:edge` to `:latest` once a release includes annotations.

## Modes

| Mode | Report entries | Where |
|---|---|---|
| `summary` (default) | One per gate with findings, and policy warnings per source: at most five | The repository root (`.`) |
| `detailed` | The same, plus what fails the job: each pending file, each identified file with policy warnings, the dependencies with policy warnings, each vulnerability severity, each rejected component and each other approval status | Files at their path, and at the snippet's lines when known; the rest at the repository root |

Both write `fossid-code-quality.json`, or the `--annotation-file-path`. Details list only what fails the job, so they depend on the `--fail-on-*` options.

In `summary` mode, each gate keeps the same entry from run to run, so a gate that already fails on the target branch shows as unchanged in the widget even when its count moves: the entry's text, and the pipeline's report, have the current count. `detailed` tracks each finding too, so the widget shows which files the merge request adds or resolves. Vulnerabilities, approvals and dependencies are tracked as lists: when a list changes, its entry shows as new.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Warning that no supported CI was detected | `GITLAB_CI` is not set: the command is not running in a GitLab job. Use `--annotate gitlab`. |
| No Code Quality widget in the merge request | The report was not uploaded: check `artifacts: reports: codequality` names the file, and `when: always` is set if the job failed. |
| Every entry shows as new | The target branch has no Code Quality report yet: run the job on it too. |
| A failing gate shows as unchanged | In `summary` mode a gate keeps its entry while it keeps failing. Use `detailed` to see each finding. |
| Workbench links do not open | The links are built from `WORKBENCH_URL`. If the runner reaches Workbench at an internal address, that is the address in the links. |
| Findings point at the wrong files or line 1 | Run the command from the root of the checkout that was scanned. |

