---
description: 'Weekly housekeeping tasks for maintaining agent communication files'
---

# Weekly Housekeeping

You are performing weekly maintenance on the multi-agent system. Follow these steps:

## Tasks

### 1. Archive Old INBOX Messages

For each agent (research, writing, review):
- Check `.github/agent-state/<agent>-INBOX.md`
- Count processed messages older than 7 days
- If >20 processed messages total:
  - Keep the most recent 20
  - Archive older ones to `.github/agent-state/archives/<YYYY>/<agent>-INBOX-archive-<YYYY-MM>.md`
  - Follow the archive template in `HOUSEKEEPING-STRATEGY.md`

### 2. Review Active Handoffs

For each agent:
- Check `.github/agent-state/<agent>-HANDOFF.md`
- Identify any handoffs in "Current Handoff" section older than 7 days
- If found:
  - Check with the assigned agent about status
  - Either complete the handoff or escalate as stale

### 3. Quick KB Scan

For each agent:
- Scan `.github/agent-state/<agent>-KB.md`
- Look for obvious duplicate entries (same topic, similar dates)
- Flag for consolidation but don't delete

## Completion Checklist

- [ ] Research agent INBOX processed
- [ ] Writing agent INBOX processed
- [ ] Review agent INBOX processed
- [ ] All active handoffs reviewed
- [ ] KB entries scanned for duplicates
- [ ] Archive directory created if needed
- [ ] Archive files follow naming convention: `<agent>-INBOX-archive-<YYYY-MM>.md`

## Report

After completion, provide a summary:
- Number of messages archived per agent
- Any stale handoffs identified
- Any KB duplicates flagged
- Recommendations for next week

---

**Reference**: See `HOUSEKEEPING-STRATEGY.md` for detailed procedures and templates.
