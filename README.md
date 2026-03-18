# AI-DLC Plugin

AI-Driven Development Life Cycle - Claude Code plugin for structured software development workflow.

## Overview

AI-DLC provides a complete software development lifecycle workflow with three phases:

- **INCEPTION** - Planning, requirements gathering, and architecture decisions (WHAT & WHY)
- **CONSTRUCTION** - Detailed design, implementation, and testing (HOW)
- **OPERATIONS** - Deployment and monitoring (placeholder for future)

## Installation

### Add marketplace and install

```bash
/plugin marketplace add <this-repo-url>
/plugin install ai-dlc@ai-dlc-marketplace
/reload-plugins
```

### Or install directly from git URL

```bash
/plugin marketplace add https://github.com/Y2w1015/ai-dlc-plugin.git
/plugin install ai-dlc@ai-dlc-marketplace
/reload-plugins
```

## Usage

### Slash Command

```
/ai-dlc:dlc <your requirement description>
```

### Skills

| Skill | Description |
|-------|-------------|
| `ai-dlc:ai-dlc` | Full workflow - all three phases |
| `ai-dlc:dlc-inception` | INCEPTION phase only |
| `ai-dlc:dlc-construction` | CONSTRUCTION phase only |
| `ai-dlc:dlc-operations` | OPERATIONS phase (placeholder) |

## What Each Phase Does

### INCEPTION

| Stage | Condition | Description |
|-------|-----------|-------------|
| Workspace Detection | Always | Detect project mode vs task mode |
| Reverse Engineering | Brownfield only | Analyze existing codebase |
| Requirements Analysis | Always | Gather and clarify requirements |
| User Stories | Conditional | Create user stories with acceptance criteria |
| Workflow Planning | Always | Create execution plan |
| Application Design | Conditional | High-level architecture design |
| Units Generation | Conditional | Break work into implementation units |

### CONSTRUCTION (per unit)

| Stage | Condition | Description |
|-------|-----------|-------------|
| Functional Design | Conditional | Detailed component design |
| NFR Requirements | Conditional | Non-functional requirements |
| NFR Design | Conditional | NFR solutions design |
| Infrastructure Design | Conditional | Infrastructure and deployment |
| Code Generation | Always | Generate code with AI standards |
| Build and Test | Always | Build and run all tests |

## Plugin Structure

```
ai-dlc-plugin/
├── .claude-plugin/
│   ├── plugin.json          # Plugin metadata
│   └── marketplace.json     # Marketplace config
├── skills/
│   ├── ai-dlc/SKILL.md              # Main entry - full workflow
│   ├── dlc-inception/SKILL.md       # INCEPTION phase
│   ├── dlc-construction/SKILL.md    # CONSTRUCTION phase
│   └── dlc-operations/SKILL.md      # OPERATIONS phase
├── commands/
│   └── dlc.md               # /dlc slash command
└── rules/
    ├── common/              # Shared rules (validation, standards, etc.)
    ├── inception/           # INCEPTION stage rules
    ├── construction/        # CONSTRUCTION stage rules
    └── operations/          # OPERATIONS stage rules
```

## Features

- Adaptive execution - only runs stages that add value
- Progress tracking via `aidlc-state.md`
- Full audit trail in `audit.md`
- Session continuity - resume from where you left off
- Structured question format (multiple choice)
- AI code standards with identifiers and timestamps
- Content validation (Mermaid, ASCII diagrams)

## License

MIT
