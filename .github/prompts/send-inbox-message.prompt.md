description: Send a well-formatted message to another agent's INBOX
---

# Send INBOX Message

Authority note: Use this prompt for operational steps. Message format rules are in `.github/instructions/inbox-format.instructions.md`; behavioral workflows are in `AGENTS.md`.

You need to communicate with another agent via their INBOX file. Create a properly formatted message that follows the workspace communication standards.

## Message Format

```markdown
### [YYYY-MM-DD HH:MM] From @<your-agent>
**Subject**: <Clear, descriptive subject (5-10 words)>

<Message body with complete context and details>

**Action Required**: <Specific action or response needed>  
**Priority**: <High/Medium/Low/Critical>

Files: <Relevant file paths, if any>
```

## Components

### 1. Timestamp
Use format: `[2025-12-03 14:30]`
- Always include current date and time
- Use 24-hour format
- Include in square brackets

### 2. Subject Line
- Clear and descriptive (5-10 words)
- Indicates message purpose at a glance
- Examples:
  - "Clarification needed - API pagination approach"
  - "Code review complete - minor revisions needed"
  - "Research findings ready for documentation"
  - "URGENT - Security issue in example code"

### 3. Message Body
Provide complete information:
- **Context**: Why are you sending this message?
- **Details**: Specific information, questions, or findings
- **Background**: Any relevant history
- **Examples**: Show what you mean when possible

### 4. Action Required
Be explicit about what you need:
- "Please review and provide feedback"
- "Answer questions 1-3 above"
- "Fix critical security issue in file.ts:45"
- "No action - just keeping you informed"

### 5. Priority Level
Use consistent priority indicators:
- **CRITICAL**: Blocks progress, security issue, data loss risk
- **HIGH**: Should be addressed today, affects quality
- **MEDIUM**: Should be addressed this week
- **LOW**: Nice to have, not blocking

### 6. Files (Optional)
List relevant files when applicable:
```
Files:
- `src/auth/jwt.ts` (lines 45-67)
- `docs/api/authentication.md`
- research-KB.md section "Security Analysis"
```

## Message Types

### Type 1: Question/Clarification
```markdown
### [2025-12-03 11:15] From @writing
**Subject**: Clarification needed - pagination approach

I'm creating API documentation from your handoff. The pagination 
approach isn't clear in the research findings.

**Questions**:
1. Is pagination cursor-based or offset-based?
2. What's the default page size?
3. What's the maximum page size allowed?

**Context**: Creating `docs/api/list-endpoints.md`  
**Action Required**: Please answer questions 1-3  
**Priority**: HIGH (blocking documentation progress)

Files: research-KB.md section "API Design Patterns"
```

### Type 2: Feedback/Review Results
```markdown
### [2025-12-03 16:30] From @review
**Subject**: Minor revisions needed - JWT documentation

Excellent work overall! Found one critical and two important issues.

**CRITICAL**:
- Line 45 of examples/auth/jwt-implementation.ts
- Security issue: Refresh token stored in localStorage
- Fix: Use httpOnly cookie instead (matches implementation)

**IMPORTANT**:
1. Line 234: Typo "7 day" should be "7 days"
2. Section 4.3: Missing rate limiting documentation

**What's Great**:
- Flow diagrams are crystal clear
- Security explanations are thorough

**Action Required**: Fix critical + important issues (~15 min work)  
**Priority**: HIGH (critical is security-related)
```

### Type 3: Status Update
```markdown
### [2025-12-03 14:00] From @research
**Subject**: Status update - performance analysis ongoing

FYI: Currently analyzing performance of three database solutions. 
Taking longer than expected due to thorough benchmarking.

**Progress**: ~40% complete  
**Expected Completion**: End of day today  
**Next Step**: Will hand off to @writing tomorrow morning

**Action Required**: None (just keeping you informed)  
**Priority**: LOW (informational only)
```

### Type 4: Urgent Issue
```markdown
### [2025-12-03 16:45] From @review
**Subject**: 🚨 URGENT - Security vulnerability in published example

Found critical security vulnerability in production documentation.

**Issue**: Password sent in URL query parameter  
**Location**: examples/auth/login-example.ts, line 23  
**Risk**: Passwords logged in server logs and browser history  
**Fix**: Change to POST body immediately

**Action Required**: Fix and deploy correction ASAP  
**Priority**: CRITICAL (security vulnerability in production)
```

## Before Sending

Check your message includes:
- [ ] Correct timestamp format
- [ ] Clear subject line
- [ ] Complete context in body
- [ ] Specific action required
- [ ] Appropriate priority level
- [ ] Correct target agent's INBOX file

## Target INBOX Files

Make sure you're writing to the correct file:
- Research Agent: `.github/agent-state/research-INBOX.md`
- Writing Agent: `.github/agent-state/writing-INBOX.md`
- Review Agent: `.github/agent-state/review-INBOX.md`

Add your message under the `## New Messages` section.

## Tips for Effective Messages

✅ DO:
- Be specific with file paths and line numbers
- Provide sufficient context
- State exact action needed
- Use consistent priority levels
- Include examples when helpful

❌ DON'T:
- Be vague ("can you check this?")
- Assume recipient has context
- Forget to set priority
- Use relative time ("yesterday")
- Leave action unclear
