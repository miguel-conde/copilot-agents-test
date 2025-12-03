# Multi-Agent System Architecture

This document explains how the multi-agent collaboration system is structured using VSCode's customization capabilities.

## Architecture Overview

The system uses **four layers of instructions** that work together to enable specialized AI agents to collaborate effectively:

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: System Overview                                     │
│ .github/copilot-instructions.md                              │
│ → Applied to ALL chat requests automatically                 │
│ → Purpose: High-level system context & agent roles           │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 2: Behavioral Protocols                                │
│ AGENTS.md (root)                                             │
│ → Applied to ALL agents automatically                        │
│ → Purpose: Collaboration rules & workflows                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 3: Format Specifications                               │
│ .github/instructions/*.instructions.md                       │
│ → Applied conditionally via applyTo patterns                 │
│ → Purpose: File format specifications & examples             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 4: Agent Specialization                                │
│ .github/agents/*.agent.md                                    │
│ → Applied to specific agent only                             │
│ → Purpose: Agent-specific tools, handoffs, responsibilities  │
└─────────────────────────────────────────────────────────────┘
```

## Layer Details

### Layer 1: System Overview (`copilot-instructions.md`)

**File**: `.github/copilot-instructions.md`  
**VSCode Behavior**: Automatically applies to all chat requests in workspace  
**Scope**: System-wide

**Content**:
- Overview of multi-agent collaboration system
- Agent roles and responsibilities (high-level)
- File locations and directory structure
- Typical collaboration flows
- Links to additional documentation

**Why This Layer**:
Provides context about what the workspace is and how it works. Helps all agents understand they're part of a multi-agent system.

**Example Content**:
```markdown
# Multi-Agent Collaboration System

Three specialized agents collaborate:
- @research: Investigates technical solutions
- @writing: Creates documentation and code
- @review: Validates quality and provides feedback
```

### Layer 2: Behavioral Protocols (`AGENTS.md`)

**File**: `AGENTS.md` (workspace root)  
**VSCode Behavior**: Automatically applies to all chat requests when `chat.useAgentsMdFile` enabled  
**Scope**: All agents

**Content**:
- Session initialization requirements (MUST check INBOX/HANDOFF)
- Communication rules (how to use INBOX, HANDOFF, KB files)
- Required workflows (Research → Writing → Review)
- Mandatory behaviors (MUST/MUST NOT rules)
- Quality standards per agent type
- File maintenance schedules

**Why This Layer**:
Enforces consistent collaboration behavior across all agents. Acts as "operating procedures" that every agent must follow.

**Example Content**:
```markdown
## Core Collaboration Protocol

At the start of EVERY session:
1. Check your INBOX file for new messages
2. Check your HANDOFF file for assigned work
3. Review your KB file for relevant learnings
```

### Layer 3: Format Specifications (`.instructions.md`)

**Files**:
- `.github/instructions/inbox-format.instructions.md`
- `.github/instructions/handoff-format.instructions.md`
- `.github/instructions/kb-format.instructions.md`

**VSCode Behavior**: Conditionally applied based on `applyTo` glob patterns  
**Scope**: Context-specific (when editing matching files)

**Content**:
- Exact file format specifications
- Required sections and structure
- Detailed examples with code blocks
- Best practices for that file type
- DO/DON'T guidelines

**Why This Layer**:
Provides just-in-time format guidance. When an agent opens an INBOX file, they automatically get INBOX format specs. Prevents format documentation from cluttering other instruction layers.

**Example Content**:
```markdown
---
applyTo: "**/*-INBOX.md"
---

# INBOX File Format Guidelines

## Required Structure
### [YYYY-MM-DD HH:MM] From @<sender>
**Subject**: <Clear subject>
...
```

### Layer 4: Agent Specialization (`.agent.md`)

**Files**:
- `.github/agents/research.agent.md`
- `.github/agents/writing.agent.md`
- `.github/agents/review.agent.md`

**VSCode Behavior**: Defines custom agents with specific tools and handoffs  
**Scope**: Agent-specific

**Content**:
- Agent description and role
- Available tools (fetch, search, runTests, etc.)
- Handoff configurations (who to hand off to, with what prompt)
- Agent-specific workflows
- Specialized responsibilities

**Why This Layer**:
Differentiates agents by giving them specialized capabilities. Research agent gets `fetch` and `o1` model, review agent gets `runTests`, etc.

**Example Content**:
```yaml
---
description: 'Research specialist'
tools: ['fetch', 'githubRepo', 'semanticSearch']
handoffs:
  - label: Hand off to Writing
    agent: writing
    prompt: Research complete. Check research-HANDOFF.md for details.
model: o1
---
```

## How Layers Work Together

### Example: Research Agent Starting Work

**When @research starts a session, VSCode combines**:

1. **Layer 1** (copilot-instructions.md): "You're in a multi-agent system with @writing and @review"
2. **Layer 2** (AGENTS.md): "Check your INBOX and HANDOFF files at session start"
3. **Layer 4** (research.agent.md): "You're the research agent with fetch, search tools"

**When @research opens research-INBOX.md**:

4. **Layer 3** (inbox-format.instructions.md): "INBOX files use this exact format with timestamps..."

**Result**: Agent has complete context without overwhelming information.

### Example: Writing Agent Creating a Handoff

**When @writing prepares to hand off to @review**:

1. **Layer 2** (AGENTS.md): "Update target agent's HANDOFF before using handoff button"
2. Opens `review-HANDOFF.md`
3. **Layer 3** (handoff-format.instructions.md): Auto-provides format with acceptance criteria checkboxes
4. **Layer 4** (writing.agent.md): "Use 'Hand off to Review' button with prompt"

**Result**: Handoff follows correct format and triggers properly.

## Separation of Concerns

### What Goes Where

| Layer | Purpose | Contains | Doesn't Contain |
|-------|---------|----------|----------------|
| **copilot-instructions.md** | System context | Overview, agent roles, file locations | Detailed protocols, formats, agent-specific info |
| **AGENTS.md** | Behavioral rules | Workflows, MUST/MUST NOT rules, collaboration protocols | Format examples, agent-specific tools |
| **.instructions.md** | Format specs | File structures, examples, DO/DON'T for formats | Behavioral rules, agent responsibilities |
| **.agent.md** | Specialization | Tools, handoffs, agent-specific workflows | General protocols, file formats |

### Why This Separation Works

✅ **No Duplication**: Format examples only in `.instructions.md`  
✅ **Context on Demand**: Format specs auto-apply when editing relevant files  
✅ **Clear Boundaries**: Each layer has distinct purpose  
✅ **Maintainable**: Update formats in one place (`.instructions.md`)  
✅ **Scalable**: Add new file types by adding new `.instructions.md`  

## VSCode Settings Required

Enable these settings for full functionality:

```json
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.useAgentsMdFile": true
}
```

**Optional** (experimental):
```json
{
  "chat.useNestedAgentsMdFiles": true  // For subfolder-specific AGENTS.md
}
```

## File Organization

```
/workspace/
├── AGENTS.md                              # Layer 2: Behavioral protocols
├── .github/
│   ├── copilot-instructions.md            # Layer 1: System overview
│   ├── instructions/                      # Layer 3: Format specifications
│   │   ├── inbox-format.instructions.md
│   │   ├── handoff-format.instructions.md
│   │   └── kb-format.instructions.md
│   ├── agents/                            # Layer 4: Agent specialization
│   │   ├── research.agent.md
│   │   ├── writing.agent.md
│   │   └── review.agent.md
│   └── agent-state/                       # Runtime communication files
│       ├── research-INBOX.md
│       ├── research-HANDOFF.md
│       ├── research-KB.md
│       ├── writing-INBOX.md
│       ├── writing-HANDOFF.md
│       ├── writing-KB.md
│       ├── review-INBOX.md
│       ├── review-HANDOFF.md
│       └── review-KB.md
```

## Communication Flow

### File-Based Communication

Agents communicate through files in `.github/agent-state/`:

**INBOX Files** (`*-INBOX.md`):
- Asynchronous message queue
- Agents check at session start
- Messages have timestamps, subjects, priorities
- Format auto-provided by `inbox-format.instructions.md`

**HANDOFF Files** (`*-HANDOFF.md`):
- Work assignments with complete context
- Only ONE active handoff per agent
- Include acceptance criteria (checkboxes)
- Format auto-provided by `handoff-format.instructions.md`

**KB Files** (`*-KB.md`):
- Persistent knowledge base
- Lessons learned, patterns, decisions
- Never deleted (archive if needed)
- Format auto-provided by `kb-format.instructions.md`

### Workflow Pattern

```
User Request
    ↓
@research (investigate)
    ↓ research-KB.md (document findings)
    ↓ writing-HANDOFF.md (create instructions)
    ↓ [Handoff button]
    ↓
@writing (implement)
    ↓ writing-KB.md (document patterns)
    ↓ review-HANDOFF.md (create review request)
    ↓ [Handoff button]
    ↓
@review (validate)
    ↓ review-KB.md (document quality insights)
    ↓ writing-INBOX.md (feedback) OR approval
```

## Benefits of This Architecture

### 1. Automatic Context Injection
VSCode applies the right instructions at the right time without manual attachment.

### 2. Scalability
Add new communication file types by creating new `.instructions.md` files.

### 3. Consistency
All agents follow same protocols (Layer 2) and formats (Layer 3).

### 4. Maintainability
Update format examples in one place (`.instructions.md`), affects all usage.

### 5. Clear Roles
Each agent knows its responsibilities (Layer 4) and how to collaborate (Layer 2).

### 6. Knowledge Persistence
KB files preserve learnings across sessions, compounding agent effectiveness.

## Extending the System

### Adding a New Agent

1. Create `.github/agents/newagent.agent.md`
2. Define tools, handoffs, description
3. Create communication files in `agent-state/`:
   - `newagent-INBOX.md`
   - `newagent-HANDOFF.md`
   - `newagent-KB.md`
4. Update `AGENTS.md` workflows to include new agent
5. Update `copilot-instructions.md` to list new agent role

### Adding a New Communication File Type

1. Create `.github/instructions/newtype-format.instructions.md`
2. Add `applyTo: "**/*-NEWTYPE.md"` in frontmatter
3. Document format with examples
4. Update `AGENTS.md` to reference new file type
5. Create files in `agent-state/` for each agent

### Modifying Collaboration Protocols

1. Edit `AGENTS.md` (Layer 2)
2. Update workflows, rules, or quality standards
3. Changes automatically apply to all agents
4. Document rationale in update notes

## Troubleshooting

### Agent doesn't follow format
- Check if `applyTo` pattern matches file being edited
- Verify `.instructions.md` file exists in correct location
- Ensure `github.copilot.chat.codeGeneration.useInstructionFiles` is enabled

### Agent doesn't check INBOX
- Verify `chat.useAgentsMdFile` is enabled
- Check `AGENTS.md` contains clear instructions about INBOX checking
- Ensure agent's `.agent.md` references INBOX in workflow

### Format specs not appearing
- Confirm file name matches `applyTo` glob pattern exactly
- Check `.instructions.md` has valid YAML frontmatter
- Try reloading VSCode window

## References

- **Official VSCode Docs**: [Custom Instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- **Custom Agents Guide**: [Custom Agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
- **Workspace Files**:
  - `AGENTS.md` - Behavioral protocols
  - `docs/WORKFLOWS.md` - Detailed workflow examples
  - `docs/QUICK-START.md` - 5-minute onboarding guide

---

**Architecture Version**: 1.0  
**Last Updated**: 2025-12-03  
**VSCode Version**: 1.106+
