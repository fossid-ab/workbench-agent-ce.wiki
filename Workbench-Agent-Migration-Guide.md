# Workbench Agent Migration Guide

This guide explains how invocations of the **Workbench Agent** ([`workbench-agent`](https://github.com/fossid-ab/workbench-agent)) map to **Workbench Agent CE** ([`workbench-agent-ce`](https://github.com/fossid-ab/workbench-agent-ce)).

## Two ways to migrate

### Option A — Runtime compatibility (recommended for CI)

Point your existing script at the CE **without changing flags**. CE detects agent underscore syntax (no subcommand) and:

1. Runs `scan` or `blind-scan` with translated flags
2. Runs `show-results` afterward (agent always fetched results at the end)

### Option B — Explicit CE commands (recommended long-term)

Update scripts to use CE subcommands and kebab-case flags. Easier to maintain and matches current documentation.

---

## Command routing

| Agent | CE |
|--------|-----|
| Flat invocation (no subcommand) + upload scan | `scan` |
| `--blind_scan` | `blind-scan` |

---

## Flag mapping

### Required / connection

| Agent | CE |
|--------|-----|
| `--api_url` | `--api-url` |
| `--api_user` | `--api-user` |
| `--api_token` | `--api-token` |
| `--project_code` | `--project-code` |
| `--scan_code` | `--scan-code` |
| `--path` | `--path` |

Workbench Agent's `--project_code` and `--scan_code` are Workbench **codes** (not display names). CE maps them to `--project-code` and `--scan-code`.

### Scan options

| Agent | CE |
|--------|-----|
| `--limit` | `--limit` |
| `--sensitivity` | `--sensitivity` |
| `--recursively_extract_archives` | `--recursively-extract-archives` |
| `--jar_file_extraction` | `--jar-file-extraction` |
| `--run_dependency_analysis` | `--run-dependency-analysis` |
| `--run_only_dependency_analysis` | `--dependency-analysis-only` |
| `--auto_identification_detect_declaration` | `--autoid-file-licenses` |
| `--auto_identification_detect_copyright` | `--autoid-file-copyrights` |
| `--auto_identification_resolve_pending_ids` | `--autoid-pending-ids` |
| `--delta_only` | `--delta-scan` |
| `--no_advanced_match_scoring` | `--no-advanced-match-scoring` |
| `--match_filtering_threshold` | `--match-filtering-threshold` |
| `--use_projectscan` | `--use-projectscan` |
| `--scan_number_of_tries` | `--scan-number-of-tries` |
| `--scan_wait_time` | `--scan-wait-time` |
| `--log` | `--log` |

### Identification reuse

Workbench Agent uses a master flag plus type. CE uses explicit flags.

| Agent | CE |
|--------|-----|
| `--reuse_identifications` + `identification_reuse_type=any` | `--reuse-any-identification` |
| `--reuse_identifications` + `identification_reuse_type=only_me` | `--reuse-my-identifications` |
| `--reuse_identifications` + `identification_reuse_type=specific_project` + `--specific_code` | `--reuse-project-ids CODE` |
| `--reuse_identifications` + `identification_reuse_type=specific_scan` + `--specific_code` | `--reuse-scan-ids CODE` |

### End-of-run results (uses [[show-results]])

Agent ran one result fetch after the scan. Modes are **mutually exclusive**:

| Agent flag | CE equivalent |
|-------------|---------------|
| *(none — default)* | `show-results ... --show-licenses` |
| `--get_scan_identified_components` | `show-results ... --show-components` |
| `--scans_get_policy_warnings_counter` | `show-results ... --show-policy-warnings` |
| `--projects_get_policy_warnings_info` | `show-results ... --show-project-policy-warnings` |
| `--scans_get_results` | `show-results ... --show-matches` |

Save results:

| Agent | CE |
|--------|-----|
| `--path-result PATH` | `show-results ... --result-save-path PATH` (see below) |

---

## Default differences

When using **runtime compatibility**, CE normalizes these defaults to match Agent behavior:

| Setting | Agent default | CE default (modern) |
|---------|----------------|---------------------|
| Recursive archive extraction | **off** | on |
| Log level | `ERROR` | `WARNING` |
| Match filtering threshold | `-1` | server config |

When migrating manually, add `--no-recursively-extract-archives` if you relied on legacy defaults.

---

## Dropped / unsupported

| Agent | CE behavior |
|--------|-------------|
| `--chunked_upload` | Ignored (CE handles uploads internally) |
| `--target_path` | **Not supported.** Use `scan` / `scan-git` with upload, or keep the agent for server-side path scans. |

---

## Output format change

Agent printed **raw API JSON** to stdout and optionally saved the same shape via `--path-result`.

CE [[show-results]] prints **human-readable summaries** and saves **structured JSON**:

| CE JSON key | Content |
|-------------|---------|
| `kb_licenses` | Identified licenses |
| `kb_components` | Identified components |
| `kb_matches` | Raw KB matches |
| `policy_warnings` | Scan-level policy counter |
| `project_policy_warnings` | Project-level policy info |
| `dependency_analysis` | DA results |
| `scan_metrics` | File metrics |
| `vulnerabilities` | CVE summary |

Update downstream parsers accordingly.

---

## Worked examples

### Example 1 — Basic upload scan + licenses (manual CE)

**Agent:**
```bash
workbench-agent \
  --api_url https://workbench.example/api.php \
  --api_user ci --api_token "$TOKEN" \
  --project_code MY_PROJECT --scan_code BUILD_42 \
  --path ./source.zip
```

**CE (two commands):**
```bash
workbench-agent scan \
  --api-url https://workbench.example/api.php \
  --api-user ci --api-token "$TOKEN" \
  --project-code MY_PROJECT --scan-code BUILD_42 \
  --path ./source.zip \
  --no-recursively-extract-archives

workbench-agent show-results \
  --api-url https://workbench.example/api.php \
  --api-user ci --api-token "$TOKEN" \
  --project-code MY_PROJECT --scan-code BUILD_42 \
  --show-licenses
```

### Example 2 — Blind scan + raw matches + save

**Agent:**
```bash
workbench-agent \
  --api_url ... --api_user ... --api_token ... \
  --project_code PRJ --scan_code SCN \
  --path ./hashes.fossid --blind_scan \
  --scans_get_results --path-result ./reports/
```

**CE:**
```bash
workbench-agent blind-scan \
  --api-url ... --project-code PRJ --scan-code SCN \
  --path ./hashes.fossid

workbench-agent show-results \
  --api-url ... --project-code PRJ --scan-code SCN \
  --show-matches --result-save-path ./reports/wb_results.json
```

### Example 3 — Dependency analysis only

**Agent:**
```bash
workbench-agent ... --run_only_dependency_analysis --path ./manifests/
```

**CE:**
```bash
workbench-agent scan ... --dependency-analysis-only --path ./manifests/

workbench-agent show-results ... --show-licenses
```

### Example 4 — Project policy warnings

**Agent:**
```bash
workbench-agent ... --projects_get_policy_warnings_info
```

**CE:**
```bash
workbench-agent scan ...

workbench-agent show-results \
  ... --show-project-policy-warnings
```

---

## Related pages

* [[Core-Concepts]] — projects, scans, and codes
* [[show-results]] — all `--show-*` flags
* [[Customizing Scan Operations]] — identification and scan tuning
