# Multi-Agent Collaboration System

This workspace uses a multi-agent collaboration pattern where specialized agents work together through file-based communication.

## System Overview

### Agent Roles

Three specialized agents collaborate on tasks:

- **Research Agent** (`@research`): Investigates technical solutions, analyzes requirements, compares approaches
- **Writing Agent** (`@writing`): Creates documentation, writes code, implements solutions based on research
- **Review Agent** (`@review`): Validates output quality, provides feedback, ensures standards compliance

### Communication Mechanism

Agents collaborate asynchronously through three types of files:

1. **INBOX** (`*-INBOX.md`): Message queue for inter-agent communication
2. **HANDOFF** (`*-HANDOFF.md`): Work assignments with context and acceptance criteria
3. **KB** (`*-KB.md`): Knowledge base of lessons learned and decisions

## File Locations

```
.github/
├── copilot-instructions.md        # This file - system overview
├── instructions/                  # Format specifications (auto-applied)
│   ├── inbox-format.instructions.md
│   ├── handoff-format.instructions.md
│   └── kb-format.instructions.md
├── agents/                        # Agent configurations
│   ├── research.agent.md
│   ├── writing.agent.md
│   └── review.agent.md
└── agent-state/                   # Runtime communication files
    ├── research-INBOX.md
    ├── research-HANDOFF.md
    ├── research-KB.md
    ├── writing-INBOX.md
    ├── writing-HANDOFF.md
    ├── writing-KB.md
    ├── review-INBOX.md
    ├── review-HANDOFF.md
    └── review-KB.md
```

## Collaboration Flow

**Typical Workflow**: Research → Writing → Review

1. **@research** investigates, documents findings in KB, creates handoff for @writing
2. **@writing** implements solution, creates documentation, hands off to @review
3. **@review** validates quality, provides feedback, approves or requests revisions

**Key Principles**:
- Agents check their INBOX and HANDOFF files at session start
- All communication is file-based and asynchronous
- Knowledge is preserved in KB files for future reference
- Handoffs include complete context and acceptance criteria

## Additional Documentation

- **AGENTS.md**: Behavioral protocols and collaboration rules (automatically applied to all agents)
- **WORKFLOWS.md**: Detailed workflow scenarios and examples
- **QUICK-START.md**: 5-minute onboarding guide

---

**Note**: Detailed format specifications are automatically provided when editing INBOX, HANDOFF, or KB files via `.github/instructions/*.instructions.md` files.
