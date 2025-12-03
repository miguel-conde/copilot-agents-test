description: Create a complete handoff to the Writing agent with all required context and specifications
---

# Hand Off to Writing Agent

Authority note: Operational guidance only. For behavioral rules and file formats, see `AGENTS.md` and `.github/instructions/*.instructions.md`.

You are preparing to hand off work to the @writing agent. Create a complete handoff in `writing-HANDOFF.md` that includes:

## Required Sections

### Context
- Explain WHY this work is needed
- Provide background on the problem or request
- Mention any relevant decisions made during research
- Note any constraints or dependencies

### Requirements
Create a numbered list of specific, actionable requirements. Each requirement should be:
- Clear and unambiguous
- Independently verifiable
- Concrete (not vague like "make it good")

Example:
```
1. Create API documentation file at `docs/api/user-service.md`
2. Document all 8 REST endpoints with request/response examples
3. Include authentication requirements section
4. Add error codes table with descriptions
```

### Deliverables
List the specific files, documents, or outputs expected:
```
- Complete documentation file: `docs/api/user-service.md`
- Updated API index: `docs/api/README.md`
- At least 3 code examples in `examples/api/`
```

### Acceptance Criteria
Use checkboxes (- [ ]) for each criterion:
```
- [ ] All endpoints documented with complete details
- [ ] Request/response examples for each endpoint
- [ ] Error codes table included
- [ ] Authentication requirements clearly stated
- [ ] Code examples compile successfully
- [ ] Follows documentation template exactly
```

### Reference Materials
List ALL materials needed with exact paths:
```
- research-KB.md section "Analysis Title YYYY-MM-DD"
- Implementation: `src/api/user/`
- Template: `docs/templates/api-template.md`
- Related docs: `docs/api/existing-service.md`
```

### Next Steps
State what happens after completion:
```
After completion, hand off to @review for technical accuracy 
and documentation quality validation.
```

## Before Submitting

1. Verify all file paths are correct and absolute
2. Ensure acceptance criteria are testable
3. Confirm all reference materials are accessible
4. Update `writing-HANDOFF.md` with this content
5. Use the "Hand off to Writing" button to transfer work

## Tips for Effective Handoffs

✅ DO:
- Provide complete context (don't assume knowledge)
- Reference specific KB sections with dates
- Include examples of expected quality
- Make requirements independently checkable
- Specify exact file locations

❌ DON'T:
- Use vague requirements ("improve the docs")
- Assume the agent knows background
- Skip acceptance criteria
- Forget to list reference materials
- Use relative paths or ambiguous references
