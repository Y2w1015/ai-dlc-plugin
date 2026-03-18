---
name: ai-dlc
description: "Use when the user explicitly requests the AI-DLC workflow (e.g., 'use DLC', 'start AI-DLC', 'follow DLC process'). Launches the full AI-Driven Development Life Cycle with three phases: Inception, Construction, and Operations."
---

# AI-Driven Development Life Cycle (AI-DLC)

Launch the complete AI-DLC workflow for structured software development.

**Announce at start:** "I'm using the ai-dlc skill to launch the AI-Driven Development Life Cycle."

## Startup Checklist

You MUST complete these steps in order:

1. **Load welcome message** - Read and display `.claude/aicoding-dlc-rules/common/welcome-message.md`
2. **Load common rules** - Read the following files for reference throughout the workflow:
   - `.claude/aicoding-dlc-rules/common/process-overview.md`
   - `.claude/aicoding-dlc-rules/common/session-continuity.md`
   - `.claude/aicoding-dlc-rules/common/content-validation.md`
   - `.claude/aicoding-dlc-rules/common/question-format-guide.md`
   - `.claude/aicoding-dlc-rules/common/ai-code-standards.md`
3. **Assess the request** - Evaluate user intent, codebase state, complexity, and risk
4. **Show execution plan** - Present which phases and stages will be executed vs skipped
5. **Get user confirmation** - Wait for user approval before proceeding

## Three-Phase Lifecycle

### Phase 1: INCEPTION (Planning & Design)
**Focus:** WHAT to build and WHY

Invoke the `ai-dlc:dlc-inception` skill. Stages include:
- Workspace Detection (always)
- Reverse Engineering (brownfield only)
- Requirements Analysis (always, adaptive depth)
- User Stories (conditional)
- Workflow Planning (always)
- Application Design (conditional)
- Units Generation (conditional)

### Phase 2: CONSTRUCTION (Design, Implement & Test)
**Focus:** HOW to build it

Invoke the `ai-dlc:dlc-construction` skill. Stages include:
- Per-unit loop: Functional Design, NFR Requirements, NFR Design, Infrastructure Design, Code Generation
- Build and Test (always)

### Phase 3: OPERATIONS (Placeholder)
**Focus:** Deployment & monitoring (future)

Invoke the `ai-dlc:dlc-operations` skill.

## Core Principles

- **Adaptive execution** - Only execute stages that add value
- **Transparent planning** - Always show execution plan before starting
- **Progress tracking** - Update `aidlc-state.md` checkboxes immediately after completing each step
- **Audit logging** - Log every interaction in `audit.md` with ISO 8601 timestamps
- **Content validation** - Validate Mermaid diagrams, ASCII art, special characters before creating files
- **Question format** - Use multiple choice (A, B, C, D, E) with [Answer]: labels when asking questions

## Checkpoint Tracking

After completing any stage:
1. Mark the stage checkbox `[x]` in the plan file immediately
2. Update `aidlc-state.md` with phase-level progress
3. Append audit entry to `audit.md`

## Directory Structure

All DLC documentation goes in `aidlc-docs/` within the project or task directory:
```
<project-or-task>/
├── [source code]
└── aidlc-docs/
    ├── inception/
    ├── construction/
    ├── operations/
    ├── aidlc-state.md
    └── audit.md
```

## Session Continuity

If resuming a previous session, read `.claude/aicoding-dlc-rules/common/session-continuity.md` and check `aidlc-state.md` to determine where to continue.
