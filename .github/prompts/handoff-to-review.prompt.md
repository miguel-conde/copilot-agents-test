---
description: Create a complete handoff to the Review agent with review criteria and deliverables
---

# Hand Off to Review Agent

Authority note: Use this prompt for operational guidance. For behavioral rules and file formats, see `AGENTS.md` and `.github/instructions/*.instructions.md`.

You are preparing to hand off work to the @review agent for validation. Create a complete handoff in `review-HANDOFF.md` that includes:

## Required Sections

### Context
- Summarize what work was completed
- Mention the original request or research that led to this work
- Note any challenges encountered during implementation
- Highlight any areas that need special attention

Example:
```
Created comprehensive JWT authentication documentation based on 
@research's security analysis. Implementation follows all security 
best practices. Special attention needed on code examples - want to 
ensure they demonstrate secure patterns.
```

### Files Changed/Created
List all files with status indicators:
```
**New Files**:
- `docs/auth/jwt-authentication.md` (450 lines)
- `docs/auth/diagrams/jwt-login-flow.mmd`
- `examples/auth/jwt-implementation.ts` (120 lines)

**Modified Files**:
- `docs/api/README.md` (added link to new auth docs)
```

### Acceptance Criteria
Copy the acceptance criteria from your handoff and check them off:
```
- [x] All flows documented with diagrams
- [x] Security considerations prominent
- [x] Code examples compile and run
- [x] Clear troubleshooting section
- [x] Follows documentation style guide
```

### Review Focus Areas
Specify what needs special attention:
```
**CRITICAL**:
- Security validation - all examples must demonstrate secure patterns
- Code accuracy - verify against actual implementation

**IMPORTANT**:
- Technical accuracy of flow descriptions
- Completeness of error scenarios
- Link validation

**NICE-TO-HAVE**:
- Writing clarity and tone
- Diagram aesthetics
```

### Testing Performed
Document what testing you've already done:
```
✅ All code examples tested locally
✅ TypeScript compiles without errors
✅ All internal links verified
✅ Diagrams render correctly in preview
⚠️ Security validation needed (review agent's expertise)
```

### Expected Outcome
Be explicit about what you expect:
```
**Option A**: Approval and completion
**Option B**: Specific feedback in writing-INBOX.md for revisions

If revisions needed, please provide:
- Exact file and line numbers
- Specific changes required
- Priority level (Critical/Important/Nice-to-have)
```

## Before Submitting

1. Verify all files listed actually exist
2. Confirm acceptance criteria are complete
3. List exact paths to all deliverables
4. Specify review priorities clearly
5. Update `review-HANDOFF.md` with this content
6. Use the "Hand off to Review" button to transfer work

## Quality Checklist

Before handing off to review, ask yourself:

**Completeness**:
- [ ] All requirements from original handoff met?
- [ ] All deliverables created?
- [ ] All acceptance criteria satisfied?

**Quality**:
- [ ] Code examples tested and working?
- [ ] Links verified?
- [ ] Formatting consistent?
- [ ] No obvious errors or typos?

**Documentation**:
- [ ] KB updated with lessons learned?
- [ ] Patterns documented if discovered?
- [ ] Decisions recorded with rationale?

## Tips for Effective Review Handoffs

✅ DO:
- Make review priorities crystal clear
- Admit areas where you're uncertain
- Document what testing you performed
- Provide context on difficult decisions
- Set clear expectations for feedback format

❌ DON'T:
- Say "please review" without specifics
- Hide challenges or uncertainties
- Skip testing before handoff
- Assume reviewer knows background
- Leave success criteria ambiguous
