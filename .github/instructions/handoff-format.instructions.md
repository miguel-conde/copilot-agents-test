---
description: Format guidelines for agent HANDOFF files
name: HANDOFF_File_Format
applyTo: "**/*-HANDOFF.md"
---

# HANDOFF File Format Guidelines

Authority note: Format specifications only. For behavioral rules and workflows, see `AGENTS.md`.

**CRITICAL**: Before creating any HANDOFF, agents must get the current timestamp by running:
```bash
date '+%Y-%m-%d %H:%M:%S'
```
Use the actual output in the date field—do not fabricate or estimate times.

This file provides format specifications for agent HANDOFF files used in the multi-agent collaboration system.

## File Purpose

HANDOFF files contain work assignments with complete context and acceptance criteria. When an agent completes work and needs to pass it to another agent, they write detailed handoff instructions to the target agent's HANDOFF file.

**Key Principle**: Only ONE active handoff per agent at a time.

## Required File Structure

```markdown
# <Agent Name> HANDOFF

## Current Handoff

**From**: @<sender-agent>  
**Date**: YYYY-MM-DD HH:MM  
**Task**: <Clear task title>

### Context
<Why this work is needed, background information>

### Requirements
1. <Specific, actionable requirement>
2. <Specific, actionable requirement>
3. <Specific, actionable requirement>

### Deliverables
- <Expected output or file>
- <Expected output or file>

### Acceptance Criteria
- [ ] <How to verify requirement 1 is complete>
- [ ] <How to verify requirement 2 is complete>
- [ ] <How to verify requirement 3 is complete>

### Reference Materials
- <File paths, KB sections, documentation>
- <External resources, research findings>

### Next Steps
After completion: <What to do next, who to hand off to>

---

## Completed Handoffs

### [YYYY-MM-DD] <Task Title>
**From**: @<sender> → **Completed**: YYYY-MM-DD  
<Brief summary of outcome>

---
```

## Handoff Format Requirements

### Header Components (Required)
- **From**: Agent initiating the handoff (@agentname)
- **Date**: When handoff was created (YYYY-MM-DD HH:MM:SS; get actual time by running `date '+%Y-%m-%d %H:%M:%S'`)
- **Task**: Clear, concise task title (5-10 words)

### Context Section (Required)
- **Purpose**: Explain WHY this work is needed
- **Background**: Relevant history or decisions
- **Dependencies**: What came before this task
- **Constraints**: Limitations or requirements to consider

### Requirements Section (Required)
- **Format**: Numbered list of specific, actionable items
- **Clarity**: Each requirement should be unambiguous
- **Completeness**: Include all necessary details
- **Testability**: Requirements should be verifiable

### Deliverables Section (Required)
- **Outputs**: Specific files, documents, or results expected
- **Format**: Bullet list of concrete deliverables
- **Location**: Where outputs should be placed

### Acceptance Criteria (Required)
- **Format**: Checkboxes (- [ ]) for each criterion
- **Specificity**: Concrete, testable conditions
- **Completeness**: Cover all requirements
- **Objectivity**: Should be verifiable by review agent

### Reference Materials (Required)
- **Files**: Exact paths to relevant code, docs, research
- **KB Sections**: Specific KB entries with dates/titles
- **External Resources**: URLs, documentation links
- **Context**: Previous handoffs or related work

### Next Steps (Required)
- **Completion Action**: What happens when done
- **Next Agent**: Who receives the next handoff
- **Follow-up**: Any ongoing work or monitoring needed

## Examples

### Example 1: Research → Writing Handoff
```markdown
## Current Handoff

**From**: @research  
**Date**: 2025-12-03 14:30  
**Task**: Create API documentation for user service

### Context
Research has been completed on the user service endpoints. All endpoints 
follow RESTful conventions. The service handles user registration, 
authentication, profile management, and password resets.

Decision: Use OpenAPI 3.0 format for consistency with other services.

### Requirements
1. Document all 8 user service endpoints in `docs/api/user-service.md`
2. Include request/response examples for each endpoint
3. Document error codes and authentication requirements
4. Follow the API documentation template in `docs/templates/api-template.md`
5. Add code examples in curl and JavaScript

### Deliverables
- Complete API documentation file: `docs/api/user-service.md`
- Updated main API index: `docs/api/README.md` with link to new docs
- At least 3 common use case examples in `docs/api/examples/user-flows.md`

### Acceptance Criteria
- [ ] All 8 endpoints documented with complete details
- [ ] Each endpoint has request/response examples
- [ ] Error codes table included with descriptions
- [ ] Authentication requirements clearly stated
- [ ] Examples compile and run successfully
- [ ] Follows template structure exactly
- [ ] All internal links work correctly
- [ ] Code examples are syntax-highlighted

### Reference Materials
- Endpoint implementation: `src/api/user/`
- Existing API docs: `docs/api/`
- API template: `docs/templates/api-template.md`
- research-KB.md section "User Service Analysis 2025-12-03"
- OpenAPI spec: `openapi/user-service.yaml`

### Next Steps
After completion, hand off to @review for documentation quality check.
Review should verify technical accuracy and example validity.

---
```

### Example 2: Writing → Review Handoff
```markdown
## Current Handoff

**From**: @writing  
**Date**: 2025-12-03 16:00  
**Task**: Review caching architecture documentation

### Context
Created comprehensive caching documentation based on @research's findings.
Covers Redis configuration, in-memory caching strategy, and CDN setup.
Includes code examples and architecture diagrams.

### Requirements
1. Verify technical accuracy of all Redis configurations
2. Test that all code examples compile and run
3. Check architecture diagrams for clarity and correctness
4. Validate all links and file references
5. Ensure consistency with existing architecture docs

### Deliverables
- Approved documentation OR
- Detailed feedback in writing-INBOX.md with specific issues

### Acceptance Criteria
- [ ] Redis config values are correct and secure
- [ ] All code examples run without errors
- [ ] Diagrams accurately represent system flow
- [ ] All links resolve correctly
- [ ] Terminology consistent with other docs
- [ ] No security issues in example code
- [ ] Performance claims are accurate

### Reference Materials
- Documentation: `docs/architecture/caching.md`
- Code examples: `src/cache/redis-client.ts`
- Config file: `config/redis.ts`
- research-KB.md section "Caching Analysis 2025-12-03"
- Related docs: `docs/architecture/data-flow.md`

### Next Steps
If approved: Mark complete and update writing-KB.md with documentation 
patterns learned.

If revisions needed: Send specific feedback to writing-INBOX.md and 
keep handoff active until resolved.

---
```

### Example 3: Review → Research Handoff (Clarification)
```markdown
## Current Handoff

**From**: @review  
**Date**: 2025-12-03 11:00  
**Task**: Clarify database migration strategy

### Context
While reviewing the database schema documentation, found conflicting 
information about migration approach. Need research to determine the 
correct strategy before writing can proceed.

### Requirements
1. Research current best practices for database migrations in production
2. Evaluate Flyway vs. Liquibase for our PostgreSQL setup
3. Determine rollback strategy for failed migrations
4. Investigate zero-downtime migration approaches
5. Document recommended tooling and process

### Deliverables
- Research findings in research-KB.md under new section
- Recommendation with pros/cons analysis
- Example migration workflow diagram
- Tool comparison table

### Acceptance Criteria
- [ ] At least 3 migration tools evaluated
- [ ] Rollback strategy clearly defined
- [ ] Zero-downtime approach documented
- [ ] Recommendation includes rationale
- [ ] Security considerations addressed
- [ ] Team training requirements identified

### Reference Materials
- Current migration scripts: `db/migrations/`
- Database schema: `db/schema/`
- review-INBOX.md message from 2025-12-03 10:30
- Existing migration docs: `docs/database/migrations.md`

### Next Steps
After research complete, hand back to @writing to update database 
documentation with the recommended approach.

---
```

## Creating Effective Handoffs

### DO
✅ Provide complete context (why, not just what)
✅ Write specific, testable acceptance criteria
✅ Reference all materials needed to complete work
✅ Include examples of expected quality
✅ Specify exact file paths and locations
✅ State what happens after completion
✅ Update target agent's HANDOFF before using handoff button

### DON'T
❌ Write vague requirements ("make it better")
❌ Assume context without stating it
❌ Skip acceptance criteria
❌ Forget to reference source materials
❌ Leave next steps unclear
❌ Create multiple active handoffs per agent
❌ Use relative paths or ambiguous references

## Processing Handoffs

### When Receiving a Handoff
1. Read entire `## Current Handoff` section carefully
2. Verify you have access to all reference materials
3. Ask clarifying questions in sender's INBOX if needed
4. Gather all materials before starting work
5. Follow acceptance criteria exactly
6. Update progress in your own KB
7. Complete all deliverables
8. Create handoff for next agent (if applicable)
9. Move completed handoff to `## Completed Handoffs` section

### When Creating a Handoff
1. Ensure all previous work is complete
2. Write clear context explaining why work is needed
3. Break down work into specific requirements
4. Define concrete acceptance criteria (checkboxes)
5. List all reference materials with exact paths
6. Specify deliverables and their locations
7. State next steps and who receives next handoff
8. Update target agent's HANDOFF file
9. Use VSCode handoff button to transfer control

## Archive Policy

**Completed Handoffs Section**:
- Keep most recent 10 completed handoffs
- Archive older entries to `<agent>-HANDOFF-archive-YYYY-MM.md`
- Include brief summary and completion date

**Current Handoff Section**:
- Only ONE active handoff at a time
- Never delete until work is 100% complete
- Move to completed section when done

## Handoff Quality Checklist

Before creating a handoff, verify:
- [ ] Context explains WHY work is needed
- [ ] Requirements are specific and actionable
- [ ] Acceptance criteria are testable
- [ ] All reference materials are listed
- [ ] Deliverables are clearly defined
- [ ] Next steps are specified
- [ ] Target agent's HANDOFF file is updated
- [ ] All file paths are absolute and correct
