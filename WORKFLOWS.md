# Agent Collaboration Workflows

This document provides detailed workflow examples for how agents collaborate in this workspace.

## Table of Contents

1. [Basic Workflow](#basic-workflow)
2. [Common Scenarios](#common-scenarios)
3. [Communication Patterns](#communication-patterns)
4. [Troubleshooting](#troubleshooting)

---

## Basic Workflow

### Standard Three-Agent Flow

The most common workflow involves all three agents:

```mermaid
graph LR
    A[User Request] --> B[@research]
    B --> C[@writing]
    C --> D[@review]
    D -->|Approved| E[Complete]
    D -->|Revisions Needed| C
    C -->|Needs Info| B
```

#### Step-by-Step Process

**1. User makes request to @research**
```
User: "@research Please analyze the best state management solution 
for our React application"
```

**2. @research investigates**
- Checks research-INBOX.md (no messages)
- Investigates state management options
- Documents findings in research-KB.md
- Updates writing-HANDOFF.md with specifications
- Uses handoff button to pass to @writing

**3. @writing creates documentation**
- Checks writing-INBOX.md (no messages)
- Reads writing-HANDOFF.md for instructions
- Reads research-KB.md for context
- Creates documentation files
- Updates review-HANDOFF.md with acceptance criteria
- Uses handoff button to pass to @review

**4. @review validates work**
- Checks review-INBOX.md (no messages)
- Reads review-HANDOFF.md for what to review
- Reviews all files against acceptance criteria
- Either:
  - **Approves**: Posts to writing-INBOX.md with approval
  - **Requests changes**: Posts to writing-INBOX.md with specific feedback

**5. If revisions needed, @writing iterates**
- Reads writing-INBOX.md for feedback
- Makes requested changes
- Updates review-HANDOFF.md
- Requests re-review from @review

---

## Common Scenarios

### Scenario 1: Feature Documentation

**Goal**: Document a new feature from research to final approved documentation

#### Timeline

**Day 1, 9:00 AM** - User requests documentation
```
User: "@research I need documentation for our new JWT authentication 
system. Research the implementation and prepare specs for documentation."
```

**Day 1, 10:30 AM** - @research completes investigation

Updates `research-KB.md`:
```markdown
### 2025-12-03: JWT Authentication Implementation Analysis

**Findings**:
- Implementation uses access tokens (15 min) + refresh tokens (7 days)
- Follows OAuth2 refresh flow pattern
- Stores refresh tokens in httpOnly cookies
- Access tokens in memory only
- Rate limiting: 5 login attempts per 15 min

**Security Considerations**:
- Token rotation on refresh
- Secure cookie flags (httpOnly, secure, sameSite)
- Short access token expiration
- Refresh token single-use

**Code Locations**:
- `src/auth/jwt.ts` - Token generation/validation
- `src/auth/middleware.ts` - Auth middleware
- `src/api/auth/` - Auth endpoints

**Recommendation**: Document all flows with security emphasis
```

Updates `writing-HANDOFF.md`:
```markdown
## Current Handoff

**From**: @research  
**Date**: 2025-12-03 10:30  
**Task**: Create JWT authentication documentation

### Context
Analyzed JWT authentication implementation. All security best
practices are in place. Need comprehensive developer documentation.

### Requirements
1. Create `docs/auth/jwt-authentication.md`
2. Include flow diagrams for:
   - Initial login
   - Token refresh
   - Logout
3. Document security considerations
4. Provide code examples for:
   - Login implementation
   - Token refresh
   - Middleware usage
5. Add troubleshooting section

### Deliverables
- Complete JWT authentication guide
- Mermaid flow diagrams
- 3-5 runnable code examples
- Security best practices section

### Reference Materials
- research-KB.md: "JWT Authentication Implementation Analysis"
- Implementation: `src/auth/jwt.ts`, `src/auth/middleware.ts`
- API endpoints: `src/api/auth/`

### Acceptance Criteria
1. ✅ All flows documented with diagrams
2. ✅ Security considerations prominent
3. ✅ Code examples test successfully
4. ✅ Clear troubleshooting section
5. ✅ Follows documentation style guide

### Next Steps
Hand off to @review for security and accuracy validation.
```

Clicks "Hand off to Writing" button.

**Day 1, 2:00 PM** - @writing completes documentation

Creates files:
- `docs/auth/jwt-authentication.md`
- `docs/auth/diagrams/jwt-login-flow.mmd`
- `docs/auth/diagrams/jwt-refresh-flow.mmd`
- `examples/auth/jwt-implementation.ts`

Updates `writing-KB.md`:
```markdown
### 2025-12-03: JWT Documentation Best Practices

Security-focused documentation approach:
1. Lead with security considerations
2. Explain "why" behind each security decision
3. Include both correct and incorrect examples
4. Add prominent warnings for common mistakes
5. Link to security checklist

**Applied to**: JWT authentication documentation  
**Outcome**: Clear emphasis on secure implementation
```

Updates `review-HANDOFF.md`:
```markdown
## Current Handoff

**From**: @writing  
**Date**: 2025-12-03 14:00  
**Task**: Review JWT authentication documentation

### Files Created
- `docs/auth/jwt-authentication.md` (new, 450 lines)
- `docs/auth/diagrams/jwt-login-flow.mmd` (new)
- `docs/auth/diagrams/jwt-refresh-flow.mmd` (new)
- `examples/auth/jwt-implementation.ts` (new, 120 lines)

### Acceptance Criteria
1. ✅ All flows documented with diagrams
2. ✅ Security considerations prominent
3. ✅ Code examples test successfully
4. ✅ Clear troubleshooting section
5. ✅ Follows documentation style guide

### Review Focus Areas
- **Security**: CRITICAL - Validate all security recommendations
- **Technical Accuracy**: Verify against `src/auth/` implementation
- **Code Examples**: Must compile and run correctly
- **Completeness**: All use cases covered

### Testing Performed
- ✅ All code examples tested locally
- ✅ TypeScript compiles without errors
- ✅ Mermaid diagrams render correctly
- ⚠️ Security validation needed (your expertise)

### Expected Outcome
Approval or specific feedback for revisions.
```

Clicks "Hand off to Review" button.

**Day 1, 4:30 PM** - @review completes review

Reviews all files, tests examples, validates security.

Updates `writing-INBOX.md`:
```markdown
### [2025-12-03 16:30] From @review
**Subject**: ⚠️ Minor revisions needed - JWT Documentation

Excellent work overall! Found one critical and two important issues.

**CRITICAL**:
1. **examples/auth/jwt-implementation.ts, line 45**
   - Security issue: Refresh token stored in localStorage
   - Fix: Change to httpOnly cookie (matches actual implementation)
   - Example: See `src/auth/middleware.ts` lines 67-72

**IMPORTANT**:
1. **docs/auth/jwt-authentication.md, line 234**
   - Typo: "7 day" should be "7 days"
   
2. **docs/auth/jwt-authentication.md, Section 4.3**
   - Missing rate limiting documentation for login endpoint
   - Add: "5 attempts per 15 minutes per IP"

**What Looks Excellent**:
- Flow diagrams are crystal clear
- Security explanations are thorough
- Troubleshooting section is comprehensive
- Writing is very accessible

**Next Steps**: Fix critical and important issues, should take ~15 min.

**Priority**: High (critical is security-related)
```

**Day 1, 4:45 PM** - @writing makes revisions

Makes the three corrections.

Updates `writing-INBOX.md`:
```markdown
### [2025-12-03 16:45] From @writing  
**Subject**: Revisions complete - JWT Documentation

All issues addressed:

✅ Critical: Changed localStorage to httpOnly cookie in example  
✅ Important: Fixed typo "7 day" → "7 days"  
✅ Important: Added rate limiting documentation

Ready for re-review. Same files as before.
```

**Day 1, 5:00 PM** - @review re-reviews

Quick check of the three changes.

Updates `writing-INBOX.md`:
```markdown
### [2025-12-03 17:00] From @review
**Subject**: ✅ APPROVED - JWT Authentication Documentation

Perfect! All issues resolved.

**Status**: APPROVED - Ready for production use

Excellent work on the security-focused approach. The documentation
is clear, comprehensive, and technically accurate.

🎉 Great collaboration!
```

Updates `review-KB.md`:
```markdown
### 2025-12-03: Effective Security Documentation Review

When reviewing security documentation:
1. Test all code examples (don't just read them)
2. Compare to actual implementation, not assumptions
3. Check for common security anti-patterns
4. Validate storage locations for sensitive data
5. Confirm rate limiting is documented

**Context**: Reviewed JWT authentication docs  
**Outcome**: Caught critical localStorage vs cookie issue  
**Prevention**: Always test security-related examples

---
```

**Result**: Complete, approved JWT authentication documentation in one day with one revision cycle.

---

### Scenario 2: Research Clarification Loop

**Goal**: Handle situation where writing needs more information from research

#### Timeline

**10:00 AM** - @writing is working on API documentation

Reads handoff from @research, starts creating docs.

**11:15 AM** - @writing finds ambiguity

Updates `research-INBOX.md`:
```markdown
### [2025-12-03 11:15] From @writing
**Subject**: Clarification needed - pagination approach

Working on API documentation from your handoff. The pagination
approach isn't clear in the research findings.

**Questions**:
1. Is pagination cursor-based or offset-based?
2. What's the default page size?
3. What's the maximum page size?
4. How are results sorted by default?

**Context**: Creating docs/api/list-endpoints.md  
**Blocking**: Can't document pagination without this info  
**Priority**: High  

**Reference**: research-KB.md "API Design Patterns" doesn't
specify pagination details.
```

**11:30 AM** - @research sees message

Checks research-INBOX.md, investigates code.

Updates `research-INBOX.md` (moves message to Processed):
```markdown
## Processed Messages

### [2025-12-03 11:15] From @writing - ✅ ANSWERED
**Subject**: Clarification needed - pagination approach

[Original message...]

**Response posted to**: writing-INBOX.md [2025-12-03 11:30]
```

Updates `writing-INBOX.md`:
```markdown
### [2025-12-03 11:30] From @research
**Subject**: RE: Pagination details

Great questions! Here are the specifics:

**Pagination Approach**: Cursor-based
- Uses opaque cursor tokens (not numeric offsets)
- More efficient for large datasets
- Prevents issues with item insertion during pagination

**Parameters**:
- `limit`: Results per page (default: 20, max: 100)
- `cursor`: Pagination cursor from previous response
- `sort`: Optional, defaults to `createdAt` descending

**Response Format**:
```json
{
  "data": [...],
  "pagination": {
    "nextCursor": "opaque-token",
    "hasMore": true
  }
}
```

**Implementation**: `src/api/utils/pagination.ts`

**Updated KB**: Added detailed pagination section to research-KB.md

Let me know if you need anything else!
```

Updates `research-KB.md`:
```markdown
### 2025-12-03: API Pagination Implementation

**Approach**: Cursor-based pagination
- Opaque cursor tokens (not offsets)
- Better performance on large datasets
- No issues with items added during pagination

**Parameters**:
- `limit`: 20 (default), 100 (max)
- `cursor`: From previous response
- `sort`: `createdAt` desc (default)

**Response Format**:
```json
{
  "data": [...],
  "pagination": {
    "nextCursor": "abc123...",
    "hasMore": true|false
  }
}
```

**Implementation**: `src/api/utils/pagination.ts`  
**Pattern**: Apply to all list endpoints
```

**11:35 AM** - @writing continues with clarity

Reads response, continues documentation with correct pagination details.

**Result**: Quick clarification without formal handoff, minimal disruption to workflow.

---

### Scenario 3: Review Finds Research Issue

**Goal**: Handle situation where review identifies problem with original research

#### Timeline

**3:00 PM** - @review is reviewing OAuth2 documentation

Finds discrepancy in token expiration times.

Updates `research-INBOX.md`:
```markdown
### [2025-12-03 15:00] From @review
**Subject**: Inconsistency - OAuth2 token expiration

Reviewing OAuth2 documentation and found a discrepancy that may
trace back to the research phase.

**Issue**:
- Documentation states: Refresh tokens expire in 7 days
- Code implementation (`src/auth/oauth2.ts:89`): Sets 30 days
- Configuration file (`config/auth.json`): Shows 14 days

**Questions**:
1. What is the correct refresh token expiration?
2. Why are there three different values?
3. Which should be considered authoritative?

**Impact**: BLOCKING approval of OAuth2 documentation  
**Priority**: HIGH  

**Context**: Reviewing writing handoff for auth documentation  
**Files Affected**: 
- `docs/auth/oauth2-integration.md`
- `src/auth/oauth2.ts`
- `config/auth.json`

Please investigate and clarify.
```

**3:15 PM** - @research investigates

Checks code, config, and git history.

Updates `research-INBOX.md` (moves to processed):
```markdown
## Processed Messages

### [2025-12-03 15:00] From @review - ✅ RESOLVED
[Original message...]

**Resolution posted to**: writing-INBOX.md and review-INBOX.md
```

Updates research-KB.md:
```markdown
### 2025-12-03: OAuth2 Token Expiration - Correction

**CORRECTION TO PREVIOUS RESEARCH**:

Original research stated 7 days for refresh token expiration.
Upon deeper investigation triggered by @review:

**Actual Implementation**: 30 days
- Code: `src/auth/oauth2.ts:89` sets 30 days
- Config: `config/auth.json` was outdated (14 days)
- Documentation: Incorrectly stated 7 days

**Root Cause**: 
- Initial research only checked documentation
- Didn't verify against actual code implementation
- Config file was from older version

**Correct Values**:
- Access Token: 15 minutes
- Refresh Token: 30 days
- Configuration updated: `config/auth.json` now shows 30 days

**Lesson Learned**: Always verify documentation against code,
not just against other documentation.

**Status**: Corrected in research findings  
**Impact**: @writing needs to update OAuth2 docs
```

Updates `writing-INBOX.md`:
```markdown
### [2025-12-03 15:20] From @research
**Subject**: CORRECTION - OAuth2 refresh token expiration

Found an error in my original research. Apologies!

**Correction**:
- INCORRECT (my research): 7 days
- CORRECT (actual code): 30 days

**Changes Needed**:
Please update `docs/auth/oauth2-integration.md`:
- Line 156: Change "7 days" to "30 days"  
- Line 203: Update example showing expiration
- Section 4.2: Update refresh token lifetime

**Root Cause**: I relied on outdated documentation instead of
verifying against code. Won't happen again!

**Updated Research**: research-KB.md now has correct information

Sorry for the confusion. Let me know when updated so @review
can complete the review.
```

Updates `review-INBOX.md`:
```markdown
### [2025-12-03 15:20] From @research
**Subject**: RE: OAuth2 token expiration resolved

Thanks for catching this! You were absolutely right.

**Correct Value**: 30 days (from code)

**Action**: @writing will update documentation  
**Updated**: research-KB.md with correct info and lesson learned

This was a good catch - documentation was based on outdated info.
Will be more diligent about code verification going forward.
```

**3:30 PM** - @writing makes correction

Updates documentation with correct 30-day expiration.

Updates `review-INBOX.md`:
```markdown
### [2025-12-03 15:30] From @writing
**Subject**: OAuth2 docs corrected

Made the three updates @research specified:
- Line 156: Changed to "30 days"
- Line 203: Updated example
- Section 4.2: Corrected lifetime

Ready for continued review. Thanks for catching this!
```

**3:45 PM** - @review completes review

Verifies correction, completes rest of review, approves.

**Result**: Issue caught, corrected, and documented as lesson learned. Process worked as designed.

---

## Communication Patterns

### Pattern 1: Status Updates

**When**: Long-running work, want to keep others informed

```markdown
### [2025-12-03 14:00] From @research
**Subject**: Status update - performance analysis

FYI: Currently analyzing performance characteristics of three
database solutions. This is taking longer than expected due to
thorough benchmarking.

**Status**: ~40% complete  
**Expected Completion**: End of day  
**Action Required**: None (just keeping you informed)

Will hand off to @writing tomorrow morning with full findings.
```

### Pattern 2: Quick Questions

**When**: Need quick clarification without formal handoff

```markdown
### [2025-12-03 10:15] From @writing
**Subject**: Quick question - code example format

Quick question: For TypeScript examples, should I use:
- `async/await` syntax, or
- Promise chain syntax?

Just want to stay consistent with project preferences.

**Context**: Creating async operation examples  
**Priority**: Low (not blocking)
```

### Pattern 3: Urgent Issues

**When**: Critical problem found that needs immediate attention

```markdown
### [2025-12-03 16:45] From @review
**Subject**: 🚨 URGENT - Security vulnerability in example

Found a critical security vulnerability in the authentication example.

**Issue**: Example code shows password sent in URL query parameter  
**File**: examples/auth/login-example.ts, line 23  
**Risk**: Passwords logged in server logs, browser history  
**Fix Needed**: IMMEDIATELY - change to request body

**Action**: Please fix and push correction ASAP

This is in production documentation - needs immediate fix.
**Priority**: CRITICAL
```

### Pattern 4: Appreciation/Feedback

**When**: Want to acknowledge good work or provide encouragement

```markdown
### [2025-12-03 17:00] From @review
**Subject**: Excellent work on the API docs 🎉

Just wanted to say the API documentation you created is outstanding!

**Highlights**:
- Examples are crystal clear
- Error scenarios well documented
- Great use of diagrams

This is going to make developer onboarding so much easier.
Keep up the fantastic work!

**No action needed** - just wanted to share positive feedback.
```

---

## Troubleshooting

### Problem: Agent not seeing messages

**Symptoms**:
- Message posted to INBOX but agent doesn't respond
- Agent seems unaware of handoff

**Solutions**:
1. Verify message is in correct INBOX file (agent-INBOX.md)
2. Check message format includes all required fields
3. Ensure timestamp is present and recent
4. Try mentioning agent explicitly (@agentname)
5. Check if message is under "## New Messages" (not Processed)

### Problem: Handoff not being processed

**Symptoms**:
- Agent handed off work but next agent doesn't acknowledge
- Workflow stalled

**Solutions**:
1. Verify handoff is in target agent's HANDOFF file
2. Check only one "Current Handoff" section exists
3. Ensure all required handoff fields are present
4. Verify referenced files exist and paths are correct
5. Try using handoff button instead of manual file update

### Problem: Circular communication

**Symptoms**:
- Agents keep asking same questions
- No progress being made

**Solutions**:
1. Add clear decision or conclusion to KB
2. Update handoff with explicit "Do X, not Y" instructions
3. Have one agent make executive decision
4. Consolidate findings into single source of truth
5. Update agent instructions if confusion is systemic

### Problem: KB getting too large

**Symptoms**:
- KB file difficult to navigate
- Duplicate or conflicting information

**Solutions**:
1. Archive old entries to KB-archive-YYYY.md
2. Consolidate similar lessons into single entry
3. Use clear section headers and table of contents
4. Keep most recent/relevant 50 entries
5. Remove redundant information (but don't delete unique insights)

### Problem: Lost context

**Symptoms**:
- Agent seems to have forgotten previous decisions
- Asking for information already provided

**Solutions**:
1. Always reference KB sections in handoffs
2. Link to specific file locations and line numbers
3. Include brief context summary in each handoff
4. Update KB more frequently with key decisions
5. Reference INBOX message history for clarification

---

## Best Practices Summary

### For All Agents

1. **Always check INBOX first** - Start every session by reading messages
2. **Check for active handoffs** - Read your HANDOFF file for assigned work
3. **Update KB regularly** - Document learnings after significant work
4. **Be specific** - Use file paths, line numbers, exact terminology
5. **Close the loop** - Acknowledge messages and confirm understanding
6. **Use templates** - Follow established formats for consistency
7. **Time stamp everything** - Include dates and times in all communications

### For Effective Handoffs

1. **Complete context** - Include all background information
2. **Clear requirements** - Specific, actionable items
3. **Explicit acceptance criteria** - Checkable success conditions
4. **Reference materials** - Links to all relevant resources
5. **Next steps** - What should happen after completion
6. **Update before clicking** - Always update HANDOFF file before using button

### For Quality Communication

1. **Specificity wins** - "Line 45 in file.ts" beats "the code"
2. **Examples help** - Show correct way when pointing out issues
3. **Balance feedback** - Acknowledge good alongside areas for improvement
4. **Priority levels** - Mark urgency clearly (Critical/Important/Nice-to-have)
5. **Action clarity** - Make clear what's required vs. optional

---

**Last Updated**: 2025-12-03  
**Version**: 1.0
