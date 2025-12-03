# Multi-Agent System Housekeeping Strategy

## Overview

This document defines the housekeeping strategy for maintaining the multi-agent collaboration system. It covers file archival, naming conventions, retention policies, and maintenance procedures.

## File Naming Conventions

### Archive File Naming

**Format**: `<original-name>-archive-<YYYY>-<MM>.md`

**Examples**:
- `research-KB-archive-2025-12.md` - KB entries archived in December 2025
- `research-INBOX-archive-2025-11.md` - INBOX messages archived in November 2025
- `writing-HANDOFF-archive-2025-Q4.md` - Handoffs archived for Q4 2025

**Rationale**:
- Year-Month format enables chronological sorting
- Keeps archives discoverable and organized
- Allows multiple archives per agent per year
- Quarterly archives acceptable for less-active files

### Backup File Naming

**Format**: `<original-name>.backup-<YYYY-MM-DD-HHMM>.md`

**Examples**:
- `AGENTS.backup-2025-12-03-1430.md`
- `research.agent.backup-2025-12-03-0915.md`

**Use Case**: Before major refactoring or structural changes

## Retention Policies

### INBOX Files

**Active Messages** (in `## New Messages`):
- Retention: Until processed
- Action: Move to `## Processed Messages` after handling

**Processed Messages**:
- Retention: Keep most recent 20 messages
- Archive: Monthly, messages older than 30 days
- Target: `.github/agent-state/<agent>-INBOX-archive-<YYYY-MM>.md`

### HANDOFF Files

**Current Handoff**:
- Retention: Until work completed
- Action: Move to `## Completed Handoffs` when done

**Completed Handoffs**:
- Retention: Keep most recent 10 handoffs
- Archive: Quarterly, entries older than 90 days
- Target: `.github/agent-state/<agent>-HANDOFF-archive-<YYYY-QN>.md`

### KB (Knowledge Base) Files

**Active Entries**:
- Retention: Permanent (never auto-delete)
- Action: Consolidate similar entries when they accumulate

**Outdated Entries**:
- Retention: Manual review only
- Archive: When explicitly identified as obsolete
- Target: `.github/agent-state/<agent>-KB-archive-<YYYY>.md`
- Note: Include reason for archival at top of archived content

### Configuration Files

**Agent Definitions** (`.agent.md`):
- Retention: Permanent
- Backup: Before major changes only
- Target: `.github/agents/backups/<agent>.agent.backup-<YYYY-MM-DD-HHMM>.md`

**Instruction Files** (`.instructions.md`):
- Retention: Permanent
- Backup: Before major format changes
- Target: `.github/instructions/backups/<name>.instructions.backup-<YYYY-MM-DD-HHMM>.md`

**Core Documentation** (`AGENTS.md`, `docs/WORKFLOWS.md`, etc.):
- Retention: Permanent
- Backup: Before significant updates
- Version Control: Rely on git history primarily

## Maintenance Schedule

### Daily (Automatic - Agent Responsibility)
- [ ] Process new INBOX messages
- [ ] Update active HANDOFF status
- [ ] Document significant learnings in KB

### Weekly (Semi-Automatic)
- [ ] Archive processed INBOX messages older than 7 days (keep recent 20)
- [ ] Review active handoffs for stale items
- [ ] Quick scan of KB for obvious duplicates

### Monthly (Manual Review)
- [ ] Archive old INBOX messages (>30 days) to monthly archive
- [ ] Review completed handoffs, archive if >90 days or beyond top 10
- [ ] Consolidate similar KB entries
- [ ] Clean up example/test files from agent work

### Quarterly (Strategic Review)
- [ ] Archive completed handoffs to quarterly archive
- [ ] Review KB for outdated technical decisions
- [ ] Assess if any instruction files need updates based on KB learnings
- [ ] Update this housekeeping strategy if patterns change

### Annually (Major Cleanup)
- [ ] Review all KB archives for consolidation
- [ ] Archive rarely-accessed INBOX/HANDOFF archives to annual storage
- [ ] Update documentation to reflect system evolution
- [ ] Prune old backups (keep only milestone backups beyond 1 year)

## Archive File Structure

### INBOX Archive Template

```markdown
# <Agent> INBOX Archive - <Month> <YYYY>

**Archive Date**: YYYY-MM-DD  
**Message Count**: <N>  
**Date Range**: YYYY-MM-DD to YYYY-MM-DD

---

## Archived Messages

### [YYYY-MM-DD HH:MM:SS] From @<agent>
**Subject**: <subject>

<content>

**Priority**: <priority>  
**Resolution**: <what happened>

---

<next message>
```

### HANDOFF Archive Template

```markdown
# <Agent> HANDOFF Archive - Q<N> <YYYY>

**Archive Date**: YYYY-MM-DD  
**Handoff Count**: <N>  
**Date Range**: YYYY-MM-DD to YYYY-MM-DD

---

## Archived Handoffs

### <YYYY-MM-DD> — <Task Title>
**From**: @<agent>  
**Completed**: YYYY-MM-DD  
**Outcome**: <summary>

<optional: key learnings or notable aspects>

---

<next handoff>
```

### KB Archive Template

```markdown
# <Agent> KB Archive - <YYYY>

**Archive Date**: YYYY-MM-DD  
**Reason**: <why these entries were archived>  
**Entry Count**: <N>

---

## Archived Knowledge

### <Date>: <Title>

**Archive Reason**: <why this was archived - e.g., "technology deprecated", "approach superseded", "project completed">

<original KB entry content>

---

<next entry>
```

## Archive Directory Structure

```
.github/
└── agent-state/
    ├── archives/
    │   ├── 2025/
    │   │   ├── research-INBOX-archive-2025-12.md
    │   │   ├── research-INBOX-archive-2025-11.md
    │   │   ├── research-HANDOFF-archive-2025-Q4.md
    │   │   ├── writing-INBOX-archive-2025-12.md
    │   │   └── ...
    │   └── 2024/
    │       └── ...
    ├── research-INBOX.md
    ├── research-HANDOFF.md
    ├── research-KB.md
    └── ...
```

**Alternative** (if file count becomes unwieldy):
```
.github/
└── agent-state/
    ├── archives/
    │   ├── research/
    │   │   ├── INBOX-archive-2025-12.md
    │   │   ├── INBOX-archive-2025-11.md
    │   │   └── HANDOFF-archive-2025-Q4.md
    │   ├── writing/
    │   └── review/
    ├── research-INBOX.md
    └── ...
```

## Automation Recommendations

### Low Priority (Manual is Fine)
- KB archival (rare, requires human judgment)
- Backup creation (infrequent, pre-major changes)
- Quarterly/annual reviews

### Medium Priority (Script-Assisted)
- INBOX message archival (monthly)
- HANDOFF archival (quarterly)
- File age reporting

### High Priority (Future Automation)
- Auto-archive processed messages >30 days
- Auto-create monthly archive files
- Warning alerts for >25 processed messages in INBOX
- Stale handoff detection (>14 days in current)

## Script Ideas (Future Implementation)

### Archive Old Messages (`housekeeping/archive-messages.sh`)
```bash
# Archives processed INBOX messages older than 30 days
# Creates monthly archive files automatically
# Usage: ./archive-messages.sh research
```

### Report File Health (`housekeeping/health-report.sh`)
```bash
# Reports:
# - Number of unprocessed INBOX messages
# - Age of oldest processed message
# - Number of completed handoffs
# - Current handoff age
# Usage: ./health-report.sh
```

### Clean Archives (`housekeeping/clean-archives.sh`)
```bash
# Consolidates small archive files
# Moves old archives to year-based storage
# Usage: ./clean-archives.sh --year 2024
```

## Implementation Priority

### Phase 1: Immediate (Manual)
1. Create `archives/` directory structure
2. Define archive templates in this document
3. Add housekeeping checklist to agent KB files
4. Document retention policies in `AGENTS.md` reference

### Phase 2: Near-term (Process)
1. Add weekly/monthly housekeeping to agent workflows
2. Create example archives for each agent
3. Train agents to follow archival conventions
4. Monitor and adjust retention policies

### Phase 3: Future (Automation)
1. Develop basic shell scripts for archival
2. Add health reporting
3. Integrate with git hooks for backup triggers
4. Consider VS Code task integration

## Success Metrics

- **File Size**: Active INBOX/HANDOFF files stay <50KB
- **Performance**: Agent sessions start in <2 seconds
- **Discoverability**: Agents can find relevant archived info in <30 seconds
- **Maintenance Time**: <15 minutes per month for manual housekeeping

## Review and Updates

This strategy should be reviewed:
- After first 3 months of use (assess if policies are realistic)
- When archive directories exceed 50 files
- If agents report difficulty finding information
- Annually, regardless of issues

---

**Version**: 1.0  
**Created**: 2025-12-03  
**Last Updated**: 2025-12-03  
**Owner**: System Administrator
