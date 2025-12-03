---
description: 'Monthly housekeeping tasks for maintaining the multi-agent system'
---

# Monthly Housekeeping

You are performing monthly maintenance on the multi-agent system. This includes weekly tasks plus additional monthly reviews.

## Tasks

### 1. Archive Old INBOX Messages (Monthly)

For each agent (research, writing, review):
- Check `.github/agent-state/<agent>-INBOX.md`
- Archive ALL processed messages older than 30 days
- Target: `.github/agent-state/archives/<YYYY>/<agent>-INBOX-archive-<YYYY-MM>.md`
- Keep only the most recent 20 processed messages in active file
- Follow the archive template in `HOUSEKEEPING-STRATEGY.md`

### 2. Review and Archive Completed Handoffs

For each agent:
- Check `.github/agent-state/<agent>-HANDOFF.md`
- Review completed handoffs older than 90 days OR beyond the most recent 10
- Archive to: `.github/agent-state/archives/<YYYY>/<agent>-HANDOFF-archive-<YYYY-Q[1-4]>.md`
- Use quarterly archives for handoffs

### 3. Consolidate KB Entries

For each agent:
- Review `.github/agent-state/<agent>-KB.md` thoroughly
- Identify similar entries that can be consolidated:
  - Multiple entries about the same pattern
  - Repeated lessons that can be generalized
  - Sequential decisions that form a progression
- Consolidate without deleting (preserve context)
- If entries are obsolete, mark for archival review

### 4. Clean Up Workspace

- Remove any temporary files created during agent work
- Check for example/test files in unexpected locations
- Verify all agent state files are in correct locations

### 5. Review Archive Organization

- Check `.github/agent-state/archives/<YYYY>/` structure
- Ensure monthly archives follow naming conventions
- Verify archive files use proper templates
- Consolidate tiny archives if needed (<5 entries)

## Completion Checklist

- [ ] All agents' INBOX messages archived (>30 days)
- [ ] Completed handoffs archived (>90 days or >10 total)
- [ ] KB entries consolidated where appropriate
- [ ] Workspace cleaned of temporary files
- [ ] Archive directory structure verified
- [ ] Archive files follow naming conventions

## Health Metrics

Report on:
- **INBOX Health**: Number of unprocessed messages per agent
- **HANDOFF Health**: Any handoffs >14 days old
- **KB Size**: Line count per agent KB (flag if >1000 lines)
- **Archive Count**: Number of archive files created this month
- **File Sizes**: Size of each active communication file

## Recommendations

Based on this month's review:
- Suggest any process improvements
- Identify patterns in message/handoff volume
- Recommend retention policy adjustments if needed
- Flag any systemic issues

---

**Reference**: See `HOUSEKEEPING-STRATEGY.md` for detailed procedures and templates.
