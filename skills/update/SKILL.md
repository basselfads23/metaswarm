---
name: update
description: Update metaswarm to the latest version while preserving customizations
---

# Update metaswarm Skill

Check for new versions, show the changelog, and update all component files while preserving your project-specific customizations.

## Workflow

### 1. Check for Current Version

Determine the currently installed version of metaswarm:

```bash
cat gemini-extension.json | jq -r .version
```

### 2. Check for Remote Updates

If installed via git, check for remote changes:

```bash
git fetch origin
git status -uno
```

### 3. Show Changelog

Display the latest entries from the `CHANGELOG.md` to inform the user of what's new.

### 4. Perform Update

Execute the appropriate update command:

#### Gemini CLI (Extension)
```bash
gemini extensions update metaswarm
```

### 5. Verify Installation

Run the status check to ensure everything is functional after the update:

```bash
/status
```

## Safety Rules

- **Preserve Customizations**: Never overwrite `GEMINI.md`, or `.coverage-thresholds.json` if they have user modifications, unless explicitly requested.
- **Backup**: If performing a major version jump, advise the user to commit their current state before updating.
- **Rollback**: If the update fails, help the user revert to the previous git commit.