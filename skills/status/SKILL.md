---
name: status
description: Diagnostic status report — shows metaswarm installation state, project setup, and potential issues
---

# Status Skill

Generate a diagnostic report of the metaswarm installation, project configuration, and potential issues. Useful for troubleshooting and verifying setup.

---

## Checks

Run each check below and present results in a single formatted report.

### 1. Extension Version

- Read `gemini-extension.json` from the extension root -- report the `version` field
- Fallback: read `package.json` at extension root for `version`
- If neither found: `Extension version: UNKNOWN`

### 2. Project Setup State

- Check if `.metaswarm/project-profile.json` exists in the working directory
- If present, report key fields: `distribution`, `metaswarm_version`, `language`, `framework`, `test_runner`
- If absent: `Project setup: NOT CONFIGURED -- run /setup`

### 3. BEADS Plugin

- Check if `bd` CLI is available.
- If found: `installed (standalone)`
- If not found: `not separately installed`

### 4. `bd` CLI

```bash
command -v bd && bd --version 2>/dev/null
```

- If found: report path and version
- If not found: `not installed -- knowledge priming and self-reflect require bd. Core orchestration works without it.`

### 5. Coverage Thresholds

- Read `.coverage-thresholds.json` -- if absent: `not configured`
- If present, report threshold values (lines, branches, functions, statements) and enforcement command

### 6. Node.js

```bash
node --version 2>/dev/null
```

- If found: report version
- If not found: `not installed -- scripts/beads-*.ts require Node.js. Core orchestration works without it.`

---

## Output Format

```markdown
## Metaswarm Status Report

| Component | Status |
|---|---|
| Extension version | 0.12.0 |
| Project setup | Configured (distribution: extension) |
| BEADS plugin | Not separately installed |
| bd CLI | Available (v0.5.2) |
| Coverage thresholds | 100% (all categories) |
| Node.js | Available (v22.4.0) |

### Issues Found
- None

### Recommendations
- None
```

When issues are found:

```markdown
### Recommendations
1. Install `bd` CLI for knowledge priming and self-reflect
```

---

## Error Handling

This skill is diagnostic-only and never fails fatally. If any individual check errors, report the failure for that check (e.g., `Extension version: ERROR -- could not read gemini-extension.json`) and continue with remaining checks.
