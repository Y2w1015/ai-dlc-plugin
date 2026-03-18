# Workspace Detection

**Purpose**: Determine workspace state, identify target project directory, and check for existing AI-DLC projects

## Step 0: Identify Target Directory

**关键**: 用户启动 DLC 工作流时，必须先确认目标目录。支持两种模式：

### 模式 A：项目模式（用户指定了项目路径或在项目目录中）
- 使用该项目路径作为 `<PROJECT-ROOT>`
- `aidlc-docs/` 创建在 `<PROJECT-ROOT>/aidlc-docs/`
- 适用于：对已有项目进行开发、优化、重构等

### 模式 B：独立任务模式（用户未指定项目，仅描述了一个需求）
- 从需求描述中提取任务名称，生成 `<task-name>`
- 自动创建任务目录：`<WORKSPACE-ROOT>/tasks/<task-name>/`
- `aidlc-docs/` 创建在 `<WORKSPACE-ROOT>/tasks/<task-name>/aidlc-docs/`
- 生成的代码也放在 `<WORKSPACE-ROOT>/tasks/<task-name>/` 下
- 适用于：独立的小需求、脚本开发、工具开发等
- 任务完成后可整个删除 `tasks/<task-name>/` 目录

#### `<task-name>` 命名规则
- **格式**: 英文、kebab-case（小写字母 + 短横线分隔）
- **长度**: 2-5 个单词，总长度不超过 30 个字符
- **结构**: `[动作]-[对象]` 或 `[对象]-[特征]`，突出核心意图
- **示例**:
  - `parse-csv-data`（解析CSV数据）
  - `optimize-flink-job`（优化Flink任务）
  - `gen-api-client`（生成API客户端）
  - `fix-memory-leak`（修复内存泄漏）
- **禁止**: 中文、空格、下划线、大写字母、特殊字符、超长描述性名称
- 生成名称后向用户确认，用户可修改

### 判断逻辑（按优先级顺序）
1. 用户指定了项目路径 → 模式 A
2. 当前目录下存在项目文件（pom.xml、package.json 等） → 模式 A，当前目录为 `<PROJECT-ROOT>`
3. 从用户描述或给定的代码/文件路径中识别出所属项目（如提到的类名、模块名、文件路径能匹配到 workspace 下某个项目） → 模式 A，该项目目录为 `<PROJECT-ROOT>`
4. 以上都不满足 → 模式 B，询问用户确认任务名称后创建任务目录

确保多个项目/任务各自拥有独立的 `aidlc-docs/`，互不干扰。

## Step 1: Check for Existing AI-DLC Project

Check if `<PROJECT-ROOT>/aidlc-docs/aidlc-state.md` exists:
- **If exists**: Resume from last phase (load context from previous phases)
- **If not exists**: Continue with new project assessment

## Step 2: Scan Project for Existing Code

**Determine if project has existing code:**
- Scan project directory for source code files (.java, .py, .js, .ts, .jsx, .tsx, .kt, .kts, .scala, .groovy, .go, .rs, .rb, .php, .c, .h, .cpp, .hpp, .cc, .cs, .fs, etc.)
- Check for build files (pom.xml, package.json, build.gradle, etc.)
- Look for project structure indicators
- Identify project root directory (NOT aidlc-docs/)

**Record findings:**
```markdown
## Workspace State
- **Existing Code**: [Yes/No]
- **Programming Languages**: [List if found]
- **Build System**: [Maven/Gradle/npm/etc. if found]
- **Project Structure**: [Monolith/Microservices/Library/Empty]
- **Project Root**: [Absolute path]
```

## Step 3: Determine Next Phase

**IF project is empty (no existing code)**:
- Set flag: `brownfield = false`
- Next phase: Requirements Analysis

**IF project has existing code**:
- Set flag: `brownfield = true`
- Check for existing reverse engineering artifacts in `<PROJECT-ROOT>/aidlc-docs/inception/reverse-engineering/`
- **IF reverse engineering artifacts exist**: Load them, skip to Requirements Analysis
- **IF no reverse engineering artifacts**: Next phase is Reverse Engineering

## Step 4: Create Initial State File

Create `<PROJECT-ROOT>/aidlc-docs/aidlc-state.md`:

```markdown
# AI-DLC State Tracking

## Project Information
- **Project Type**: [Greenfield/Brownfield]
- **Start Date**: [ISO timestamp]
- **Current Stage**: INCEPTION - Workspace Detection

## Workspace State
- **Existing Code**: [Yes/No]
- **Reverse Engineering Needed**: [Yes/No]
- **Project Root**: [Absolute path]

## Code Location Rules
- **Application Code**: Project root (NEVER in aidlc-docs/)
- **Documentation**: <PROJECT-ROOT>/aidlc-docs/ only
- **Structure patterns**: See code-generation.md Critical Rules

## Stage Progress
[Will be populated as workflow progresses]
```

## Step 5: Present Completion Message

**For Brownfield Projects:**
```markdown
# 🔍 Workspace Detection Complete

Workspace analysis findings:
• **Project Type**: Brownfield project
• [AI-generated summary of workspace findings in bullet points]
• **Next Step**: Proceeding to **Reverse Engineering** to analyze existing codebase...
```

**For Greenfield Projects:**
```markdown
# 🔍 Workspace Detection Complete

Workspace analysis findings:
• **Project Type**: Greenfield project
• **Next Step**: Proceeding to **Requirements Analysis**...
```

## Step 6: Automatically Proceed

- **No user approval required** - this is informational only
- Automatically proceed to next phase:
  - **Brownfield**: Reverse Engineering (if no existing artifacts) or Requirements Analysis (if artifacts exist)
  - **Greenfield**: Requirements Analysis
