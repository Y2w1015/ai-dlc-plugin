---
name: dlc-operations
description: "Use for the OPERATIONS phase of AI-DLC workflow. Currently a placeholder for future deployment and monitoring capabilities."
---

# AI-DLC: OPERATIONS Phase

**Purpose:** Deployment and monitoring (future expansion)
**Status:** Placeholder - all build and test activities are handled in CONSTRUCTION phase

**Announce at start:** "I'm using the dlc-operations skill. Note: this phase is currently a placeholder."

## Current Behavior

- **Rule file:** `.claude/aicoding-dlc-rules/operations/operations.md`
- Read the rule file for any future instructions
- Inform the user that OPERATIONS is a placeholder phase
- All build/test activities are completed in CONSTRUCTION

## After Completion

1. Update `aidlc-state.md` - mark OPERATIONS as complete (or skipped)
2. Append audit entry to `audit.md`
3. Present final workflow summary to user
