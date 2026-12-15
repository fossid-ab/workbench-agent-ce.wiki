# Gate Results

[[evaluate-gates]] can write the gate evaluation result as JSON. The file is a record of the run and what [[SCM Annotations]] are rendered from. Use it to build an integration for a CI or tool that is not supported or as a build artifact.

## Writing the file

With `--annotate`, the file is always written, by default to `fossid-gate-results.json`. If you are not using annotations or want to change where the file is saved, adding `--gate-result-save-path PATH` writes the file:

```bash
workbench-agent evaluate-gates \
    --project-name my-project \
    --scan-name my-scan \
    --fail-on-pending \
    --gate-result-save-path fossid-gate-results.json
```

## What the file holds

| Field | Contents |
|---|---|
| `schema_version` | `"1"` |
| `generator`, `generated_at` | The workbench-agent version that wrote the file, and when |
| `project`, `scan`, `workbench` | What was checked, and where |
| `gates` | Per gate: whether it was read (`ok`, `failed`, `not_supported`), enforced, passed, its count, a one-line `summary` such as "3 files are pending identification.", and `links` to where to act on it in Workbench |
| `overall_passed` | The command's result |
| `findings` | One entry per pending file, policy warning source (identified files, dependencies), vulnerability severity, unapproved approval status, and gate that could not be read |
| `rules` | A description of each rule the findings refer to |

### Findings

Each finding has:

- a `kind`, the `gate` it belongs to and a `rule_id`;
- a `risk` (`critical` to `info`, from its content), and `blocking`: whether it fails its gate under the `--fail-on-*` options given;
- a `title`, a plain-text `summary`, and a Markdown `message`;
- a `location` when it belongs to a file;
- `links` to the Workbench page where it is resolved.

For example, a pending file:

```json
{
  "kind": "pending_identification",
  "gate": "pending_files",
  "rule_id": "pending-identification/file",
  "risk": "high",
  "blocking": true,
  "title": "Pending identification: src/gpl.c",
  "summary": "src/gpl.c needs identification; top match op6 1.0 (full match, GPL-2.0-only).",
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

With `--annotate` in `summary` mode, the lookups are skipped to keep the run fast, so pending files carry no match.

Paths are relative to the directory the command runs in, including for blind scans, which store paths as they were passed to `--path`. Snippet lines are not available for blind scans, since Workbench never receives the file content.

### Policy warnings

One finding per source, with no location: identified files (`policy-warning/files`) and dependencies (`policy-warning/dependencies`), each linking to its tab in Workbench, which shows the policy rule each one triggers. When Workbench does not split the count by source, a single `policy-warning` finding holds the total.

### Components

Components are reported in groups, since they do not belong to a file:

- **Vulnerabilities**: one entry per severity, such as "Components with Critical Severity Vulnerabilities". Each component is listed once, under its highest severity. Each entry also says how many CVEs of its severity VEX suppressed, for example "54 Critical CVEs are suppressed by VEX."
- **Approvals**: one entry for rejected components and one for components pending approval. Components without an approval request are included only when `--fail-on-approval-status` names `not_requested`.

## Building an integration

The format is specified by a [JSON Schema](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/gate-results.schema.json). The [field reference](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/schema.md) explains every field and how to render findings in an SCM, and there is a complete [example](https://github.com/fossid-ab/workbench-agent-ce/blob/main/src/workbench_agent/services/gate_results/gate-results.example.json).

`schema_version` changes when a field is removed or changes meaning. Within a version, new fields can appear, so ignore fields you don't know, or validate with the schema of the agent version that wrote the file.
