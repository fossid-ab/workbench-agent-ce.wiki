# SCM Annotations

When run in a supported SCM CI Environment, [[evaluate-gates]] can show what each gate found via annotations. Adding `--annotate` reports each gate's result in the SCM's UI with a link to the Workbench page where it can be addressed.

Supported: **[[GitHub Actions]]**.and **[[GitLab CI]]** Other CIs can build their own integration on the [[Gate Results]] JSON.

> Annotations are new after release 0.14.1. Until the next release, install from `main` (`pip install git+https://github.com/fossid-ab/workbench-agent-ce`) or use the `:edge` container image.

## Quick start

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending --fail-on-vuln-severity high \
    --annotate
```

`--annotate` detects the CI from its environment. Name one to skip detection, for example `--annotate github`or `--annotate gitlab`.

Annotating never changes the result: the exit code depends only on the `--fail-on-*` gates. If no supported CI is detected, or annotating fails, the command prints a warning and carries on.

## Options

| Option | Description |
|---|---|
| `--annotate [TARGET]` | Annotate the CI's review UI. Bare or `auto`: detect the CI. Or name one: `github`,`gitlab`. |
| `--annotation-mode MODE` | What the annotations show: `summary` (default) or `detailed`. See [Modes](#modes). |
| `--annotate-path PATH` | Where to write the annotator's output file, if it writes one (on GitHub, the SARIF file in `detailed` mode; on GitLab, the Code Quality report. |
| `--gate-result-save-path PATH` | Where to write the gate results JSON. With `--annotate` it is always written, by default to `fossid-gate-results.json`. |

`--annotation-mode` and `--annotate-path` need `--annotate`.

## Modes

| Mode | Shows | Extra Workbench calls |
|---|---|---|
| `summary` (default) | One annotation per gate with findings, such as "5 files are pending identification.", with links to Workbench | None |
| `detailed` | The same, plus every finding with its file and lines. On GitHub: a SARIF file for code scanning On GitLab: a Code Quality entry per finding | The top knowledge base match of up to 100 pending files |

`summary` stays the same size whatever the scan's size: at most five annotations. They are, Files Pending ID, Policy Warnings for Files, Policy Warnings for Dependencies, Vulnerabilities, and Component Approvals.

`detailed` points each pending file at the lines its top snippet match covers, so run the command from the root of the checkout that was scanned: the line numbers come from reading those files. A full-file match, or a snippet whose lines are unknown, points at line 1. 

> Please Note: Blind scans have no snippet lines, since Workbench never receives the file content.

## Failing gates

A finding fails the job when its gate's `--fail-on-*` option is set; otherwise it is advisory and graded by risk.

| SCM | Fails the job | Advisory, by risk |
|---|---|---|
| GitHub Actions | Error | Warning |
| GitLab CI | `blocker` | critical → `critical`, high → `major`, medium → `minor`, low and info → `info` |

## Supported SCMs

| SCM | Guide | `--annotate` target | `detailed` output |
|---|---|---|---|
| GitHub Actions | [[GitHub Actions]] | `github` | SARIF for GitHub code scanning |
| GitLab CI | — | `gitlab` | Code Quality Report JSON |

## The gate results JSON

With `--annotate`, the command also writes the gate results JSON: every gate's result and every finding, with its risk, location and Workbench link. The annotations are rendered from it, and it is a record of the run worth keeping as a build artifact. To build an integration for another CI, see [[Gate Results]].

## Troubleshooting

| Symptom | Cause |
|---|---|
| Warning that no supported CI was detected | The command is not running in a supported CI, or, in a container, the CI's environment was not passed in. Name the CI with `--annotate <target>`, or see its guide. |
| Findings point at the wrong files or line 1 | Run the command from the root of the checkout that was scanned. |

For problems specific to an SCM, see its guide under [Supported SCMs](#supported-scms).
