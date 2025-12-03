# Directory Structure

Complete file structure of the multi-agent collaboration system.

```
copilot-agents-test/
│
├── README.md                              # Main overview and introduction
├── AGENTS.md                              # Agent behavioral protocols
├── HOUSEKEEPING-STRATEGY.md               # Maintenance procedures
│
├── docs/                                  # Reference documentation
│   ├── QUICK-START.md                     # 5-minute quick start guide
│   ├── WORKFLOWS.md                       # Workflow examples and scenarios
│   ├── ARCHITECTURE.md                    # System architecture
│   ├── DIRECTORY.md                       # This file - complete structure
│   └── history/
│       └── PROJECT-REQUIREMENTS.md        # Original project requirements
│
└── .github/
    │
    ├── copilot-instructions.md            # System-wide agent instructions
    │
    ├── agents/                            # Agent configuration files
    │   ├── research.agent.md              # Research agent config
    │   ├── writing.agent.md               # Writing agent config
    │   └── review.agent.md                # Review agent config
    │
    └── agent-state/                       # Agent communication files
        │
        ├── research-INBOX.md              # Research agent messages
        ├── research-HANDOFF.md            # Research agent work assignments
        ├── research-KB.md                 # Research agent knowledge base
        │
        ├── writing-INBOX.md               # Writing agent messages
        ├── writing-HANDOFF.md             # Writing agent work assignments
        ├── writing-KB.md                  # Writing agent knowledge base
        │
        ├── review-INBOX.md                # Review agent messages
        ├── review-HANDOFF.md              # Review agent work assignments
        └── review-KB.md                   # Review agent knowledge base
```

## File Descriptions

### Root Level Documentation

| File | Purpose | Audience |
|------|---------|----------|
| `README.md` | System overview, quick intro | New users |
| `docs/QUICK-START.md` | 5-minute getting started guide | New users |
| `AGENTS.md` | Detailed file format specs | All users, agents |
| `docs/WORKFLOWS.md` | Complete workflow examples | All users, agents |
| `docs/ARCHITECTURE.md` | System architecture | Developers |
| `docs/DIRECTORY.md` | Complete file structure | Reference |
| `docs/history/PROJECT-REQUIREMENTS.md` | Original project requirements | Reference |
| `outputs/` | Agent deliverables (reports, guides, briefs) | Users |

### System Configuration

| File | Purpose | Used By |
|------|---------|---------|
| `.github/copilot-instructions.md` | System-wide instructions | All agents |

### Agent Configurations

| File | Purpose | Agent |
|------|---------|-------|
| `.github/agents/research.agent.md` | Research agent config, tools, handoffs | @research |
| `.github/agents/writing.agent.md` | Writing agent config, tools, handoffs | @writing |
| `.github/agents/review.agent.md` | Review agent config, tools, handoffs | @review |

### Communication Files

**Research Agent**:
| File | Purpose | Updated By |
|------|---------|------------|
| `research-INBOX.md` | Incoming messages | Other agents |
| `research-HANDOFF.md` | Current work assignment | Other agents |
| `research-KB.md` | Knowledge base | @research |

**Writing Agent**:
| File | Purpose | Updated By |
|------|---------|------------|
| `writing-INBOX.md` | Incoming messages | Other agents |
| `writing-HANDOFF.md` | Current work assignment | Other agents |
| `writing-KB.md` | Knowledge base | @writing |

**Review Agent**:
| File | Purpose | Updated By |
|------|---------|------------|
| `review-INBOX.md` | Incoming messages | Other agents |
| `review-HANDOFF.md` | Current work assignment | Other agents |
| `review-KB.md` | Knowledge base | @review |

## File Sizes

- Agent config files: ~5-7 KB each (detailed instructions)
- INBOX files: ~1-2 KB (templates and examples)
- HANDOFF files: ~2-3 KB (templates and examples)
- KB files: ~5-8 KB (examples and patterns)
- Documentation files: 10-30 KB (comprehensive guides)

## File Relationships

```mermaid
graph TD
    A[README.md] --> B[docs/QUICK-START.md]
    A --> C[AGENTS.md]
    A --> D[docs/WORKFLOWS.md]
    
    E[copilot-instructions.md] --> F[research.agent.md]
    E --> G[writing.agent.md]
    E --> H[review.agent.md]
    
    F --> I[research-INBOX.md]
    F --> J[research-HANDOFF.md]
    F --> K[research-KB.md]
    
    G --> L[writing-INBOX.md]
    G --> M[writing-HANDOFF.md]
    G --> N[writing-KB.md]
    
    H --> O[review-INBOX.md]
    H --> P[review-HANDOFF.md]
    H --> Q[review-KB.md]
    
    C --> I
    C --> J
    C --> K
    C --> L
    C --> M
    C --> N
    C --> O
    C --> P
    C --> Q
```

## Access Patterns

### New User Journey
1. Read `README.md` - Get overview
2. Read `docs/QUICK-START.md` - Quick intro
3. Try first task with `@research`
4. Monitor `.github/agent-state/` files
5. Refer to `docs/WORKFLOWS.md` for examples

### Agent Workflow
1. Read own `.agent.md` file (configuration)
2. Check own `INBOX.md` (new messages)
3. Read own `HANDOFF.md` (assigned work)
4. Do work
5. Update own `KB.md` (learnings)
6. Update next agent's `HANDOFF.md`
7. Use handoff button

### Documentation Maintenance
- `copilot-instructions.md` - Update for system changes
- `AGENTS.md` - Update when file formats change
- `docs/WORKFLOWS.md` - Add new workflow examples
- Agent `.agent.md` files - Update when capabilities change
- KB files - Continuously updated by agents

## File Management

### Never Delete
- Agent configuration files (`.agent.md`)
- System documentation (`README.md`, `AGENTS.md`, etc.)
- Current communication files (INBOX, HANDOFF, KB)

### Can Archive
- Old KB entries (move to `KB-archive-YYYY.md`)
- Processed INBOX messages (after 30 days)
- Completed HANDOFFs (keep last 10)

### Auto-Updated
- INBOX files (by agents messaging each other)
- HANDOFF files (by agents passing work)
- KB files (by agents documenting learnings)

## Quick File Reference

**Want to see what agents are doing?**
→ Check `.github/agent-state/*-HANDOFF.md` files

**Want to see agent communication?**
→ Check `.github/agent-state/*-INBOX.md` files

**Want to see what agents learned?**
→ Check `.github/agent-state/*-KB.md` files

**Want to understand file formats?**
→ Read `AGENTS.md`

**Want to see workflow examples?**
→ Read `docs/WORKFLOWS.md`

**Want to get started quickly?**
→ Read `docs/QUICK-START.md`

## Maintenance Schedule

**Daily** (by agents):
- Check and update INBOX files
- Process HANDOFF assignments
- Update KB with new learnings

**Weekly** (optional):
- Review KB files for consolidation
- Archive old INBOX messages
- Clean up completed HANDOFFs

**Monthly** (optional):
- Audit agent configurations
- Update documentation with new patterns
- Review and optimize workflows

---

**Total Files**: 19 markdown files  
**Total Size**: ~150-200 KB  
**Last Updated**: 2025-12-03
