---
name: dlc-inception
description: "Use for the INCEPTION phase of AI-DLC workflow. Handles workspace detection, reverse engineering, requirements analysis, user stories, workflow planning, application design, and units generation."
---

# AI-DLC: INCEPTION Phase

**Purpose:** Planning, requirements gathering, and architecture decisions
**Focus:** Determine WHAT to build and WHY

**Announce at start:** "I'm using the dlc-inception skill to execute the INCEPTION phase."

## Stage Execution

Execute stages in order. For each stage, read its rule file from `.claude/aicoding-dlc-rules/inception/` before executing.

### 1. Workspace Detection (Always)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/workspace-detection.md`
- Detect project mode (existing project) vs task mode (standalone task)
- Determine `aidlc-docs/` location
- Create directory structure if needed

### 2. Reverse Engineering (Conditional - brownfield only)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/reverse-engineering.md`
- **Skip if:** greenfield project with no existing code
- Analyze existing codebase structure, patterns, and conventions
- Document findings in `aidlc-docs/inception/reverse-engineering/`

### 3. Requirements Analysis (Always - adaptive depth)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/requirements-analysis.md`
- Gather and clarify requirements through structured questions
- Use multiple choice format per `common/question-format-guide.md`
- Scale depth to complexity (simple change = light analysis, complex feature = full analysis)
- Document in `aidlc-docs/inception/requirements/`

### 4. User Stories (Conditional)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/user-stories.md`
- **Skip if:** simple change or bug fix
- Create user stories with acceptance criteria
- Document in `aidlc-docs/inception/user-stories/`

### 5. Workflow Planning (Always)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/workflow-planning.md`
- Create execution plan for CONSTRUCTION phase
- Determine which construction stages each unit needs
- Document in `aidlc-docs/inception/plans/`

### 6. Application Design (Conditional)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/application-design.md`
- **Skip if:** simple change that doesn't affect architecture
- High-level architecture and component design
- Document in `aidlc-docs/inception/application-design/`

### 7. Units Generation (Conditional)
- **Rule file:** `.claude/aicoding-dlc-rules/inception/units-generation.md`
- **Skip if:** single-unit change
- Break work into implementation units
- Define unit boundaries and dependencies

## After Completion

1. Update `aidlc-state.md` - mark INCEPTION as complete
2. Append audit entry to `audit.md`
3. Transition to CONSTRUCTION phase - invoke `ai-dlc:dlc-construction` skill

## Key Rules

- **Read rule files before executing each stage** - Do not rely on memory
- **Validate content** per `common/content-validation.md` before writing files
- **Follow question format** per `common/question-format-guide.md`
- **Update checkboxes immediately** after completing each stage
