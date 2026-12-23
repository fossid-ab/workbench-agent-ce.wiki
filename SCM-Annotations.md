# SCM Annotations

With `--annotate`, [[evaluate-gates]] shows what each gate found in your SCM's UI, with a link to the Workbench page where to act on it.

Supported: **[[GitHub Actions]]** and **[[GitLab CI]]**. Other CIs can use the JSON or SARIF file: see [Targets](#targets).

> Annotations are new after release 0.14.1. Until the next release, install from `main` (`pip install git+https://github.com/fossid-ab/workbench-agent-ce`) or use the `:edge` container image.

## Quick start

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending --fail-on-vuln-severity high \
    --annotate
```

`--annotate` detects the CI from its environment. Name one to skip detection, for example `--annotate github` or `--annotate gitlab`.

Annotating never changes the result: the exit code depends only on the `--fail-on-*` gates. If no supported CI is detected, or annotating fails, the command prints a warning and carries on.

## Options

| Option | Description |
|---|---|
| `--annotate [TARGET]` | Where to show the results. Bare or `auto`: detect the CI. Or name one of the [targets](#targets). |
| `--annotation-mode MODE` | What to show: `summary` (default) or `detailed`. See [Modes](#modes). |
| `--annotation-file-path PATH` | Where the target writes its file, if it writes one. |

`--annotation-mode` and `--annotation-file-path` need `--annotate`.

## Modes

| Mode | Shows |
|---|---|
| `summary` (default) | What is there: what every gate found, whether or not it fails the job |
| `detailed` | The summary, plus what must be fixed: each thing that fails the job, with its file and lines when it has them |

### Summary

One entry per gate that found something, with policy warnings split into files and dependencies. That is five at most, whatever the scan's size. For example:

- 5 files have matches to review. Review them in Workbench.
- 51 files have policy warnings. Review them in Workbench.
- 5 components have vulnerabilities: 2 critical, 3 high. Review them in Workbench.
- 4 components are pending approval. Review them in Workbench.

It makes no Workbench calls beyond the gates' own.

### Details

Details list only what fails the job, so they depend on your `--fail-on-*` options. Without any, there are none.

| Option | Details | Example |
|---|---|---|
| `--fail-on-pending` | One per file | This file matches pylint 4.1.3, licensed as GPL-2.0-only. Review it in Workbench. |
| `--fail-on-policy` | One per identified file, and one that lists the dependencies | This file carries the GPL-3.0-only license, which triggers the Strong Copyleft policy rule. Review it in Workbench. |
| `--fail-on-vuln-severity` | One per severity that fails the job, listing its components | 2 components have critical vulnerabilities: foo 2.3 and lib 1.0. Review them in Workbench. |
| `--fail-on-approval-status` | One per rejected component, and one per other status | openssl 1.1.1 is rejected for use in this project: "GPL not allowed". Remove or replace it. |

Good to know:

- **Use the same `--fail-on-*` options on your default branch as on pull or merge requests.** SCMs compare the two to tell which findings are new. If only the pull request has an option, everything it finds there looks new.
- **Run the command from the root of the checkout that was scanned.** Snippets point at the lines they match, and those lines come from reading your files. Full-file matches, and snippets whose lines are unknown, point at line 1. Blind scans never have lines, since Workbench does not receive the file content.
- **Dependencies are placed at the manifest that brings them in**, such as `package.json`, in SARIF and the JSON. This also needs the checkout. See [[Gate Results]].
- Matches are looked up for up to 100 pending files. Any others say "This file has matches."
- Licenses are looked up for up to 100 files with policy warnings. Any others name only the policy rule.
- If the files or dependencies with policy warnings cannot be listed, or do not add up to Workbench's own count, the job prints a warning and the details give the count instead.

## Targets

| Target | `summary` | `detailed` adds | Default file |
|---|---|---|---|
| `github` | An annotation per entry, and a table of the gates in the job summary | A table of what fails the job in the job summary, and a SARIF file for code scanning | `fossid-gate-results.sarif`, in `detailed` only |
| `gitlab` | A Code Quality entry each | A Code Quality entry each | `fossid-code-quality.json` |
| `json` | The [[Gate Results]] without findings | The findings | `fossid-gate-results.json` |
| `sarif` | Not available: it is always `detailed` | What fails the job and has a file, and dependencies at their manifest | `fossid-gate-results.sarif` |

`json` and `sarif` work anywhere, and are never detected automatically. Use them to keep a record of the run, or to bring the results to a tool that is not supported. To use two targets in one job, run the command once for each.

### How each SCM grades them

| SCM | Fails the job | Does not fail the job |
|---|---|---|
| GitHub Actions | Error | Warning |
| GitLab CI | `blocker` | By risk: critical → `critical`, high → `major`, medium → `minor`, low and info → `info` |

See [[GitHub Actions]] and [[GitLab CI]] for each SCM's guide.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Warning that no supported CI was detected | The command is not running in a supported CI, or, in a container, the CI's environment was not passed in. Name the CI with `--annotate <target>`, or see its guide. |
| No details in `detailed` mode | No gate with a `--fail-on-*` option failed. Details list only what fails the job. |
| Findings point at the wrong files or line 1 | Run the command from the root of the checkout that was scanned. |

For problems specific to an SCM, see [[GitHub Actions]] or [[GitLab CI]].
