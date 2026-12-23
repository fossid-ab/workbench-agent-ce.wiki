# Gate Results

[[evaluate-gates]] can write what the gates found as JSON.

## Writing the file

Use `--annotate json`:

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --annotate json --annotation-mode detailed
```

It is written to `fossid-gate-results.json`, or to the `--annotation-file-path`. Without `--annotation-mode detailed`, the file says what each gate found, but `findings` is empty.

## What the file holds

| Field | Contents |
|---|---|
| `schema_version` | `"1"` |
| `generator`, `generated_at` | The workbench-agent version that wrote the file, and when |
| `project`, `scan`, `workbench` | What was checked, and where |
| `gates` | Per gate: whether it was read (`ok`, `failed`, `not_supported`), enforced, passed, its count, a `summary` such as "3 files have matches to review.", the `action` to take, and `links` to where to take it in Workbench |
| `overall_passed` | The command's result |
| `findings` | In `detailed` mode, what fails the job under the `--fail-on-*` options given. Otherwise empty |
| `rules` | A description of each rule the findings refer to |

### Findings

Each finding has:

- a `kind`, the `gate` it belongs to and a `rule_id`;
- a `risk` (`critical` to `info`), from its content;
- a `title`, a plain-text `summary` of what was found and `action` to take, and a Markdown `message` with more detail;
- a `location` when it belongs to a file;
- `links` to the Workbench page where it is resolved;
- `parts` when it groups dependencies: see [Dependencies](#dependencies).

For example, a pending file:

```json
{
  "kind": "pending_identification",
  "gate": "pending_files",
  "rule_id": "pending-identification/file",
  "risk": "high",
  "blocking": true,
  "title": "Matches to review: src/gpl.c",
  "summary": "This file matches op6 1.0, licensed as GPL-2.0-only.",
  "action": "Review it in Workbench.",
  "location": { "path": "src/gpl.c", "begin_line": 1, "end_line": null },
  "component": { "name": "op6", "version": "1.0" },
  "license": { "identifier": "GPL-2.0-only", "category": "STRONG_COPYLEFT" },
  "links": [
    {
      "url": "https://workbench.example.com/nui/scans/42/audit/all?path=...",
      "label": "Identify this file in Workbench"
    }
  ]
}
```

### Pending files

Pending files are graded by the license of their top knowledge base match, looked up for up to 100 files. When that match is a snippet, the finding points at the lines it covers, so run the command from the checkout that was scanned: the line numbers come from reading those files. A full-file match, or a snippet whose lines are unknown, points at line 1.

Paths are relative to the directory the command runs in, including for blind scans, which store paths as they were passed to `--path`. Snippet lines are not available for blind scans, since Workbench never receives the file content.

### Policy warnings

One finding per identified file, located at that file (`policy-warning/files`), and one that lists the dependencies (`policy-warning/dependencies`). Each names the license and the policy rule it triggers. File licenses are looked up for up to 100 files; any others name only the rule. If the files or dependencies cannot be listed, or do not add up to Workbench's own count, one finding gives the count instead.

### Dependencies

A finding about dependencies covers the whole scan, so it has no location. Its `parts` place each dependency at the manifest that brings it in, such as `package.json` or `requirements.txt`: at the line that names it or the direct dependency behind it, or at line 1 when no line does.

The manifest is the one Workbench reports, or the one in the checkout that declares the project's name (npm, Yarn, pnpm, Composer, PyPI, Poetry, Cargo and Go). Run the command from the checkout that was scanned to get them. A dependency whose manifest is unknown has no part, but the finding still lists it.

Show a finding or its parts, not both.

### Components

These findings cover the whole scan, so they have no location. Vulnerable dependencies are also in `parts`:

- **Vulnerabilities**: one finding per severity that fails the job, such as "Components with critical vulnerabilities". Each component is listed once, under its highest severity. It also says how many CVEs of that severity VEX suppressed, for example "54 Critical CVEs are suppressed by VEX."
- **Approvals**: one finding per rejected component, with the reason given in Workbench, and one for each other status in `--fail-on-approval-status`, listing its components.

## Building an integration

The format is specified by a [JSON Schema](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/gate-results.schema.json). The [field reference](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/schema.md) explains every field and how to render findings in an SCM, and there is a complete [example](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/gate-results.example.json).

`schema_version` changes when a field is removed or changes meaning. Within a version, new fields can appear, so ignore fields you don't know, or validate with the schema of the agent version that wrote the file.
