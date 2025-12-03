---
description: Proper session initialization checklist for multi-agent workspace
---

# Session Initialization

Authority note: Operational checklist prompt. Behavioral rules and file formats are defined in `AGENTS.md` and `.github/instructions/*.instructions.md`.

**Note**: When you create messages or handoffs during your session, you must get the actual current timestamp by running:
```bash
date '+%Y-%m-%d %H:%M:%S'
```
Never fabricate or estimate timestamps.

You're starting a new session in the multi-agent collaboration workspace. Follow this checklist to ensure you have all necessary context before beginning work.

## Required Checks (Do These FIRST)

### 1. Check Your INBOX

**File**: `.github/agent-state/<your-agent>-INBOX.md`

**Look for**:
- Messages under `## New Messages` section
- Timestamp and sender agent
- Priority levels (Critical/High/Medium/Low)
- Action required from you

**Actions**:
- Read ALL new messages
- Process in priority order (Critical → High → Medium → Low)
- Respond or take action as needed
- Move processed messages to `## Processed Messages`

**Example Check**:
```markdown
Reading #file:.github/agent-state/research-INBOX.md

Found 2 new messages:
1. [2025-12-03 11:15] From @writing - HIGH priority clarification request
2. [2025-12-03 09:00] From @review - MEDIUM priority feedback

Processing HIGH priority message first...
```

### 2. Check Your HANDOFF

**File**: `.github/agent-state/<your-agent>-HANDOFF.md`

**Look for**:
- Active handoff under `## Current Handoff` section
- From which agent
- Task description
- Requirements and acceptance criteria
- Reference materials needed

**Actions**:
- Read entire handoff carefully
- Gather all referenced materials
- Review acceptance criteria
- Check KB for relevant context
- Confirm you understand requirements before starting

**Example Check**:
```markdown
Reading #file:.github/agent-state/writing-HANDOFF.md

Active handoff found:
- From: @research
- Date: 2025-12-03 10:30
- Task: Create JWT authentication documentation

Reference materials needed:
- research-KB.md section "JWT Authentication Analysis"
- Implementation: src/auth/jwt.ts
- Template: docs/templates/api-template.md

Gathering materials before starting...
```

### 3. Review Your KB

**File**: `.github/agent-state/<your-agent>-KB.md`

**Look for**:
- Recent lessons learned (last 7 days)
- Relevant patterns for current task
- Previous decisions that apply
- Quick reference information

**Actions**:
- Skim recent entries for relevant context
- Check if similar work was done before
- Review patterns that apply to current task
- Note any lessons learned from past similar work

**Example Check**:
```markdown
Reviewing #file:.github/agent-state/research-KB.md

Relevant entries:
- 2025-12-01: API Design Patterns (applies to current task)
- 2025-11-28: Security Analysis Best Practices
- Quick Reference: Common commands and file locations

Noted: Previous lesson about including benchmarks in performance research.
```

## Prioritization After Checks

Process items in this order:

1. **CRITICAL INBOX messages** - Security issues, blocking problems
2. **HIGH priority INBOX messages** - Important clarifications, urgent requests
3. **Active HANDOFF** - Assigned work from another agent
4. **New user requests** - Direct tasks from user
5. **MEDIUM/LOW INBOX messages** - Non-urgent items
6. **Proactive improvements** - Nice-to-haves, cleanup

## No Active Work Scenarios

### Scenario A: No Messages, No Handoff
```
✅ INBOX: No new messages
✅ HANDOFF: No current handoff
✅ KB: Reviewed recent entries

Status: Ready for new work
Action: Wait for user request or proactive task
```

### Scenario B: Handoff But Blocked
```
⚠️ INBOX: No new messages
⚠️ HANDOFF: Active handoff found
❌ PROBLEM: Missing reference materials

Status: Blocked
Action: Send INBOX message to handoff sender requesting missing materials
```

### Scenario C: Multiple Active Items
```
🚨 INBOX: 1 CRITICAL, 2 HIGH, 1 MEDIUM messages
📋 HANDOFF: Active handoff from @research
🎯 NEW: User just made request

Status: Multiple priorities
Action: Handle CRITICAL message first, then assess
```

## Communication Before Starting

If you need clarification before starting work:

**Don't assume** - Ask via INBOX message
**Don't guess** - Request specific information
**Don't skip** - Get clarification before proceeding

**Example**:
```markdown
Before starting the handoff from @research, I need clarification 
on the pagination approach. Sending message to research-INBOX.md...

### [2025-12-03 14:15] From @writing
**Subject**: Clarification needed before starting API docs

Working on your handoff but pagination approach is unclear:
1. Cursor-based or offset-based?
2. Default page size?
3. Max page size?

**Action Required**: Please clarify before I start documentation
**Priority**: HIGH (blocking handoff progress)
```

## Session Initialization Checklist

Use this checklist at the start of every session:

- [ ] Opened and read `<my-agent>-INBOX.md`
- [ ] Processed all new messages (or noted as todo)
- [ ] Checked `<my-agent>-HANDOFF.md` for active work
- [ ] Read entire handoff if one exists
- [ ] Gathered all reference materials from handoff
- [ ] Reviewed `<my-agent>-KB.md` for relevant context
- [ ] Identified highest priority item
- [ ] Clarified any ambiguities via INBOX messages
- [ ] Ready to begin work

## Example: Complete Session Start

```markdown
SESSION START: 2025-12-03 14:00

1. ✅ Checking research-INBOX.md
   - No new messages
   
2. ✅ Checking research-HANDOFF.md
   - No active handoff
   
3. ✅ Reviewing research-KB.md
   - Recent entry: "Performance Analysis Best Practices" (relevant)
   - Pattern: Always include benchmark methodology
   
4. 🎯 User Request Received
   - Task: "Analyze database performance for user queries"
   - Priority: Start work on this request
   
5. 📋 Plan
   - Research 3 database solutions
   - Benchmark each with realistic queries
   - Document findings in research-KB.md
   - Create handoff for @writing with specs
   
READY TO BEGIN
```

## Red Flags to Watch For

🚨 **Stop and ask for help if**:
- Handoff references files that don't exist
- Requirements contradict each other
- Acceptance criteria are vague or unclear
- Missing critical context for the task
- Conflicting messages in INBOX
- Technical approach seems wrong

## Tips for Efficient Sessions

✅ **DO**:
- Check files at START of every session
- Process CRITICAL items immediately
- Ask clarifying questions early
- Gather all materials before starting
- Review KB for relevant patterns
- Close the loop on INBOX messages

❌ **DON'T**:
- Skip session initialization checks
- Assume you remember previous context
- Start work without checking handoff
- Ignore INBOX messages
- Proceed when blocked or unclear
- Forget to update KB after learning

---

**Quick Reference**:
- Your INBOX: `.github/agent-state/<your-agent>-INBOX.md`
- Your HANDOFF: `.github/agent-state/<your-agent>-HANDOFF.md`
- Your KB: `.github/agent-state/<your-agent>-KB.md`
