---
name: dlc-construction
description: "Use for the CONSTRUCTION phase of AI-DLC workflow. Handles functional design, NFR requirements/design, infrastructure design, code generation, and build/test for each unit."
---

# AI-DLC: CONSTRUCTION Phase

**Purpose:** Detailed design, NFR implementation, and code generation
**Focus:** Determine HOW to build it

**Announce at start:** "I'm using the dlc-construction skill to execute the CONSTRUCTION phase."

## Per-Unit Loop

For each implementation unit defined in INCEPTION, execute applicable stages. Read the corresponding rule file from `.claude/aicoding-dlc-rules/construction/` before each stage.

### 1. Functional Design (Conditional - per unit)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/functional-design.md`
- **Skip if:** simple implementation with obvious design
- Detailed component design, interfaces, data flow
- Document in `aidlc-docs/construction/{unit-name}/functional-design/`

### 2. NFR Requirements (Conditional - per unit)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/nfr-requirements.md`
- **Skip if:** no significant non-functional requirements
- Identify performance, security, scalability requirements
- Document in `aidlc-docs/construction/{unit-name}/nfr-requirements/`

### 3. NFR Design (Conditional - per unit)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/nfr-design.md`
- **Skip if:** NFR Requirements was skipped
- Design solutions for non-functional requirements
- Document in `aidlc-docs/construction/{unit-name}/nfr-design/`

### 4. Infrastructure Design (Conditional - per unit)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/infrastructure-design.md`
- **Skip if:** no infrastructure changes needed
- Infrastructure, deployment, and environment design
- Document in `aidlc-docs/construction/{unit-name}/infrastructure-design/`

### 5. Code Generation (Always - per unit)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/code-generation.md`
- Generate code following AI code standards from `common/ai-code-standards.md`
- Apply AI identifier: `@AI_COMMIT[ts=YYYY-MM-DD HH:MM:SS]` (Shanghai UTC+8)
- Application code goes in project/task root, NOT in `aidlc-docs/`
- Document code decisions in `aidlc-docs/construction/{unit-name}/code/`

### Build and Test (Always - after all units)
- **Rule file:** `.claude/aicoding-dlc-rules/construction/build-and-test.md`
- Build the project and run all tests
- Document results in `aidlc-docs/construction/build-and-test/`

## Completion Messages

Use standardized 2-option completion messages as defined in each stage's rule file. Do NOT create 3-option menus or other navigation patterns.

## After Completion

1. Update `aidlc-state.md` - mark CONSTRUCTION as complete
2. Append audit entry to `audit.md`
3. Present completion summary to user

## Key Rules

- **Read rule files before executing each stage** - Do not rely on memory
- **Follow AI code standards** - Include AI identifiers in all generated code
- **Validate content** before writing files
- **Update checkboxes immediately** after completing each stage
- **Application code in project root** - Never put source code in `aidlc-docs/`
