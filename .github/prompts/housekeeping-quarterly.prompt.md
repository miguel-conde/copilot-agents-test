---
description: 'Quarterly strategic review and housekeeping for the multi-agent system'
---

# Quarterly Housekeeping

You are performing quarterly maintenance and strategic review. This is a comprehensive assessment of system health and evolution.

## Tasks

### 1. Complete Monthly Housekeeping First

Run all monthly housekeeping tasks:
- Archive old INBOX messages
- Archive completed handoffs
- Consolidate KB entries
- Clean workspace

### 2. Strategic KB Review

For each agent:
- Review ALL KB entries for relevance
- Identify outdated technical decisions:
  - Deprecated technologies
  - Superseded approaches
  - Completed projects
- Archive obsolete entries to: `.github/agent-state/<agent>-KB-archive-<YYYY>.md`
- Include archival reason in header
- Ensure remaining KB represents current best practices

### 3. Instruction File Assessment

Review based on KB learnings:
- Check `.github/agents/*.agent.md` for needed updates
- Review `.github/instructions/*.instructions.md` for format improvements
- Assess if `AGENTS.md` needs behavioral rule updates
- Check if `docs/WORKFLOWS.md` examples still reflect reality

### 4. Archive Consolidation

- Review all quarterly archives created this quarter
- Consolidate small archives (<5 entries) into larger files
- Organize archives by year if volume is high
- Consider agent-specific subdirectories if file count >20 per year

### 5. System Metrics Analysis

Analyze trends across the quarter:
- **Message Volume**: Average messages per agent per month
- **Handoff Patterns**: Common handoff sequences
- **KB Growth**: Rate of knowledge accumulation
- **Collaboration Efficiency**: Average handoff cycle time
- **Quality Trends**: Review outcomes (approvals vs revisions)

### 6. Process Improvement Review

Based on quarterly experience:
- Which workflows worked well?
- Where did agents get stuck repeatedly?
- Are retention policies appropriate?
- Is archival happening smoothly?
- Do agents follow protocols consistently?

## Completion Checklist

- [ ] All monthly tasks completed
- [ ] Obsolete KB entries archived
- [ ] Instruction files reviewed and updated if needed
- [ ] Archives consolidated and organized
- [ ] Quarterly metrics calculated
- [ ] Process improvement recommendations documented

## Quarterly Report

Provide comprehensive report including:

### System Health
- Overall file organization status
- Archive directory structure assessment
- Communication file size metrics
- System documentation completeness

### Usage Patterns
- Most active agent
- Most common workflow types
- Average collaboration cycle time
- Handoff success rate

### Knowledge Evolution
- Key learnings this quarter
- Patterns discovered
- Technical decisions made
- Process improvements implemented

### Recommendations
- Retention policy adjustments
- Workflow optimizations
- Instruction updates needed
- Automation opportunities

### Action Items
- Specific tasks for next quarter
- Documentation updates needed
- Training or guidance improvements

## Long-term Strategy Review

Every 4th quarter (annually), also assess:
- Is the three-agent model still optimal?
- Should we add/remove/restructure agents?
- Are communication file formats working?
- Should we implement automation (Phase 3)?
- Update `HOUSEKEEPING-STRATEGY.md` if patterns changed

---

**Reference**: See `HOUSEKEEPING-STRATEGY.md` for detailed procedures and templates.
