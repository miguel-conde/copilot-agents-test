---
description: Format guidelines for agent Knowledge Base files
name: KB_File_Format
applyTo: "**/*-KB.md"
---

# KB (Knowledge Base) File Format Guidelines

Authority note: This file defines KB format specifications only. Behavioral rules and workflows are in `AGENTS.md`.

Authority note: This document defines KB format only. Behavioral rules and required workflows are centralized in `AGENTS.md`.

This file provides format specifications for agent KB files used in the multi-agent collaboration system.

## File Purpose

KB (Knowledge Base) files store persistent learning, patterns, decisions, and observations for each agent. They serve as the agent's long-term memory, capturing lessons learned, technical decisions, useful patterns, and common pitfalls discovered during work.

**Key Principle**: KB entries are permanent. Never delete, only archive.

## Required File Structure

```markdown
# <Agent Name> Knowledge Base

## Learned Lessons

### YYYY-MM-DD: <Lesson Title>
<Description of what was learned>

**Context**: <Situation or task where lesson was learned>  
**Outcome**: <Result or impact of applying the lesson>  
**Related**: <Links to files, other KB entries, or external resources>

---

## Patterns & Conventions

### <Pattern Name>
<Description of the pattern or convention>

```<language>
<Code example or template>
```

**When to Use**: <Situations where this pattern applies>  
**Rationale**: <Why this pattern is preferred>  
**Last Updated**: YYYY-MM-DD

---

## Decisions Log

### YYYY-MM-DD: <Decision Title>
**Decision**: <What was decided>  
**Rationale**: <Why this decision was made>  
**Alternatives Considered**: <Other options that were evaluated>  
**Trade-offs**: <Pros and cons of the decision>  
**Status**: <Approved/Implemented/Under Review/Deprecated>  
**Impact**: <How this affects the project>

---

## Quick Reference

### <Category Name>
- <Quick reference item>
- <Quick reference item>

---

## Notes & Observations

### <Topic or Theme>
<Informal notes, observations, or insights>

**Date**: YYYY-MM-DD  
**Relevance**: <Why this is worth noting>

---

**Last Updated**: YYYY-MM-DD  
**Entries**: <Total count>
```

## KB Section Guidelines

### 1. Learned Lessons
**Purpose**: Document specific learnings from completed work

**When to Add**:
- After solving a complex problem
- When discovering a non-obvious solution
- After making a mistake and learning from it
- When receiving valuable feedback

**Entry Requirements**:
- Date in title (YYYY-MM-DD format)
- Clear, descriptive lesson title
- Context explaining the situation
- Outcome describing the result
- Related links or references

**Example**:
```markdown
### 2025-12-03: API Documentation Best Practices
When documenting REST APIs, always include curl examples that users 
can copy and paste directly. Also document both success AND error responses 
with actual example data.

**Context**: Documented user service API and received feedback that examples 
were too abstract and not immediately usable.

**Outcome**: After adding curl examples and real response data, developer 
questions about the API decreased by ~60%.

**Related**: `docs/api/user-service.md`, writing-KB.md "Documentation Standards"

---
```

### 2. Patterns & Conventions
**Purpose**: Reusable templates, code patterns, and established conventions

**When to Add**:
- When establishing a new project pattern
- After creating a useful code template
- When documenting a convention to follow
- After discovering an anti-pattern to avoid

**Entry Requirements**:
- Clear pattern name
- Description of the pattern
- Code example or template
- When to use (applicability)
- Rationale for the pattern
- Last updated date

**Example**:
```markdown
### Error Response Format
All API errors should follow this consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "additional context"
    },
    "timestamp": "2025-12-03T14:30:00Z",
    "request_id": "uuid-v4"
  }
}
```

**When to Use**: All REST API error responses  
**Rationale**: Consistent error handling across all services makes client 
integration easier and improves debugging  
**Last Updated**: 2025-12-03

---
```

### 3. Decisions Log
**Purpose**: Track important technical decisions with rationale

**When to Add**:
- After making a significant technical choice
- When selecting between competing approaches
- After architectural decisions
- When deprecating existing approaches

**Entry Requirements**:
- Date in title
- Clear decision statement
- Rationale explaining why
- Alternatives that were considered
- Trade-offs (pros and cons)
- Current status
- Impact on project

**Example**:
```markdown
### 2025-12-03: Chose Fastify over Express
**Decision**: Migrate from Express to Fastify framework  

**Rationale**:
- 2x faster request handling in benchmarks
- Superior TypeScript support out of the box
- Built-in schema validation with JSON Schema
- Modern async/await patterns throughout
- Better plugin architecture

**Alternatives Considered**:
- Express 5 (in beta, limited improvements)
- Koa (good but smaller ecosystem)
- Hapi (too heavyweight for our needs)

**Trade-offs**:
- Pros: Performance, TypeScript, modern patterns
- Cons: Migration effort (~2 weeks), team learning curve, smaller community

**Status**: Approved, implementation scheduled for Q1 2026  

**Impact**: All new API endpoints will use Fastify. Express services migrate 
gradually during maintenance cycles.

---
```

### 4. Quick Reference
**Purpose**: Fast lookup for common commands, files, or patterns

**When to Add**:
- When you look up the same thing repeatedly
- For frequently used commands or paths
- For common file locations
- For key configuration values

**Entry Requirements**:
- Clear category names
- Concise bullet points
- Accurate information
- Regular updates

**Example**:
```markdown
## Quick Reference

### Common Commands
- Build: `npm run build`
- Test: `npm test -- --coverage`
- Lint: `npm run lint -- --fix`
- Dev server: `npm run dev` (port 3000)
- DB migrate: `npm run db:migrate`

### Key Files
- API routes: `src/api/`
- Database models: `src/models/`
- Configuration: `config/`
- Documentation: `docs/`
- Tests: `tests/`

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `REDIS_URL`: Redis connection string
- `JWT_SECRET`: Token signing key (32+ chars)
- `NODE_ENV`: development|staging|production

---
```

### 5. Notes & Observations
**Purpose**: Informal insights, observations, or reminders

**When to Add**:
- When noticing patterns in collaboration
- For observations about the project
- When you have insights to record
- For reminders to yourself

**Entry Requirements**:
- Clear topic or theme
- Date stamp
- Relevance explanation
- Informal, conversational tone OK

**Example**:
```markdown
## Notes & Observations

### Agent Collaboration Insights
Noticed that handoffs work much better when I include specific file paths 
and line numbers in requirements. Vague instructions lead to back-and-forth 
in INBOX messages.

Also, @review catches edge cases I consistently miss. Worth having review 
check all public APIs before they ship.

**Date**: 2025-12-03  
**Relevance**: Improves collaboration efficiency and code quality

---

### Project Velocity Observation
Test coverage above 80% correlates with fewer production bugs. When coverage 
drops below 70%, we see more regression issues.

**Date**: 2025-12-02  
**Relevance**: Consider making 80% coverage a requirement for new code

---
```

## KB Best Practices

### DO
✅ Add entries immediately after learning something
✅ Include context, not just facts
✅ Use specific dates (YYYY-MM-DD)
✅ Link to relevant files and resources
✅ Update entries when information changes
✅ Include code examples where helpful
✅ Explain rationale for decisions
✅ Document both successes and failures

### DON'T
❌ Delete entries (archive instead)
❌ Use vague descriptions ("fixed bug")
❌ Skip context or outcomes
❌ Forget to date entries
❌ Document trivial or obvious information
❌ Copy-paste without understanding
❌ Let KB become outdated
❌ Skip updating "Last Updated" dates

## Writing Effective KB Entries

### Learned Lessons - Template
```markdown
### YYYY-MM-DD: [Clear, descriptive title]
[What you learned - 2-3 sentences]

**Context**: [Where/when/why this lesson was learned]  
**Outcome**: [What resulted from applying this lesson]  
**Related**: [Links to files, other entries, or resources]
```

### Patterns & Conventions - Template
```markdown
### [Pattern Name]
[Description of pattern - 2-3 sentences]

```[language]
[Code example]
```

**When to Use**: [Situations where pattern applies]  
**Rationale**: [Why this pattern is preferred]  
**Last Updated**: YYYY-MM-DD
```

### Decisions Log - Template
```markdown
### YYYY-MM-DD: [Decision Title]
**Decision**: [What was decided]  
**Rationale**: [Why - bullet points OK]  
**Alternatives Considered**: [Other options]  
**Trade-offs**: [Pros and cons]  
**Status**: [Approved/Implemented/Under Review/Deprecated]  
**Impact**: [Effect on project]
```

## KB Maintenance

### After Every Session
- Add new lessons learned
- Update patterns if discovered improvements
- Add quick reference items if looked up repeatedly
- Record any significant observations

### Weekly Review
- Update "Last Updated" date at bottom
- Update entry count
- Review recent entries for consolidation opportunities
- Update status of decisions (if changed)

### Monthly Review
- Consolidate similar entries
- Update patterns that have evolved
- Archive deprecated decisions
- Review quick reference for accuracy

### Archive Policy
**When to Archive**:
- Decisions marked as deprecated for >6 months
- Patterns no longer used in the project
- Information that is outdated or superseded

**How to Archive**:
- Move to `<agent>-KB-archive-YYYY.md`
- Include note about why archived
- Keep reference in main KB if still relevant historically

**Never Archive**:
- Active lessons (learned in last 6 months)
- Current patterns and conventions
- Active or implemented decisions
- Quick reference entries still in use

## KB Quality Checklist

Before adding a KB entry, verify:
- [ ] Entry includes date (YYYY-MM-DD)
- [ ] Clear, descriptive title
- [ ] Sufficient context provided
- [ ] Outcome or impact stated
- [ ] Related resources linked
- [ ] Code examples are correct
- [ ] Rationale is explained
- [ ] Proper section chosen
- [ ] "Last Updated" date current

## Integration with Other Files

### KB → INBOX
Reference KB entries in INBOX messages to provide context:
```markdown
See research-KB.md section "API Best Practices 2025-12-03" for details.
```

### KB → HANDOFF
Point to KB sections in handoff reference materials:
```markdown
### Reference Materials
- research-KB.md section "Caching Analysis 2025-12-03"
```

### HANDOFF → KB
After completing handoffs, add lessons to KB:
```markdown
### 2025-12-03: Effective Handoff Structure
Clear acceptance criteria reduce revision cycles by ~40%.

**Context**: Completed 10 handoffs, tracked revision requests  
**Outcome**: Handoffs with checkboxes needed fewer clarifications
```
