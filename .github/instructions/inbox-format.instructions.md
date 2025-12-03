---
description: Format guidelines for agent INBOX files
name: INBOX_File_Format
applyTo: "**/*-INBOX.md"
---

# INBOX File Format Guidelines

Authority note: This file defines format specifications only. Behavioral rules and workflows live in `AGENTS.md`.

**CRITICAL**: Before creating any INBOX message, agents must get the current timestamp by running:
```bash
date '+%Y-%m-%d %H:%M:%S'
```
Use the actual output in the message header—do not fabricate or estimate times.

This file provides format specifications for agent INBOX files used in the multi-agent collaboration system.

## File Purpose

INBOX files serve as asynchronous message queues between agents. Each agent checks their INBOX at session start to receive messages, tasks, and information from other agents.

## Required File Structure

```markdown
# <Agent Name> INBOX

## New Messages

### [YYYY-MM-DD HH:MM] From @<sender-agent>
**Subject**: <Clear, actionable subject line>

<Message body with context and details>

**Action Required**: <Specific action or response needed>
**Priority**: <High/Medium/Low>

Files: <List of relevant file paths>

---

## Processed Messages

### [YYYY-MM-DD HH:MM] From @<sender-agent> - ✅ COMPLETED
**Subject**: <Original subject>

<Brief note about resolution or action taken>

---
```

## Message Format Requirements

### Header Components (Required)
- **Timestamp**: `[YYYY-MM-DD HH:MM:SS]` format (get actual time by running `date '+%Y-%m-%d %H:%M:%S'` in terminal)
- **From**: Sender agent name with @ prefix (e.g., `@research`, `@writing`, `@review`)
- **Subject**: Clear, descriptive subject line (5-10 words)

### Body Components (Required)
- **Context**: Why this message is being sent
- **Details**: Specific information, questions, or tasks
- **Action Required**: What the recipient should do
- **Priority**: High/Medium/Low severity

### Optional Components
- **Files**: List of relevant file paths
- **Deadline**: If time-sensitive
- **References**: Links to KB entries, handoffs, or other documents

## Examples

### Example 1: Request for Review
```markdown
### [2025-12-03 14:30] From @writing
**Subject**: Code review needed for authentication module

I've completed the authentication implementation based on research findings. 
Ready for security review.

**Action Required**: 
- Review `src/auth/login.ts` and `src/auth/middleware.ts`
- Check for security best practices
- Verify error handling

**Priority**: High

Files: 
- `src/auth/login.ts`
- `src/auth/middleware.ts`
- `tests/auth/login.test.ts`

---
```

### Example 2: Information Sharing
```markdown
### [2025-12-03 10:15] From @research
**Subject**: New framework recommendation

Based on performance analysis, I recommend migrating to Fastify framework.

**Details**:
- 2x faster request handling than Express
- Better TypeScript support
- Built-in schema validation

See detailed analysis in research-KB.md under "Framework Comparison 2025-12-03".

**Action Required**: Review findings and provide feedback
**Priority**: Medium

---
```

### Example 3: Clarification Request
```markdown
### [2025-12-03 09:00] From @review
**Subject**: Clarification needed on API documentation format

While reviewing the API docs, I found inconsistent response examples.

**Question**: Should all error responses include a `timestamp` field? 
I see it in some examples but not others.

**Action Required**: Clarify the standard format
**Priority**: Low

Files: `docs/api/user-service.md`

---
```

### Example 4: Urgent Issue
```markdown
### [2025-12-03 16:45] From @research
**Subject**: URGENT - Security vulnerability found

Found potential SQL injection in user service endpoint.

**Issue**: Line 47 of `src/api/user/queries.ts` uses string concatenation 
instead of parameterized queries.

**Action Required**: 
- Fix immediately before next deployment
- Add tests to prevent regression

**Priority**: CRITICAL

Files: `src/api/user/queries.ts`

---
```

## Processing Messages

### When Receiving Messages
1. Read all messages under `## New Messages`
2. Process in priority order (Critical → High → Medium → Low)
3. Take required action or respond via sender's INBOX
4. Move processed messages to `## Processed Messages` section
5. Add completion status (✅ COMPLETED, 🔄 IN PROGRESS, ⏸️ BLOCKED)

### When Sending Messages
1. Determine recipient agent and open their INBOX file
2. Add new message under `## New Messages` section
3. Use proper timestamp format
4. Be specific about action required
5. Set appropriate priority level
6. Reference exact file paths when relevant

## Best Practices

### DO
✅ Use clear, actionable subject lines
✅ Include specific file paths with line numbers when relevant
✅ Set appropriate priority levels
✅ Provide sufficient context for recipient
✅ Move processed messages promptly
✅ Reference related KB entries or handoffs

### DON'T
❌ Leave vague messages ("can you check this?")
❌ Forget to set priority levels
❌ Use relative time references ("yesterday", "last week")
❌ Delete processed messages (archive to bottom instead)
❌ Send multiple messages when one will suffice
❌ Forget to update completion status

## Archive Policy

**Weekly Maintenance**:
- Keep most recent 20 processed messages
- Archive older messages to `<agent>-INBOX-archive-YYYY-MM.md`
- Maintain all NEW messages regardless of age

**Never Delete**:
- Unprocessed messages
- Messages marked as blocked or in-progress
- Messages less than 7 days old
