description: Document lessons learned, patterns, or decisions in your Knowledge Base
---

# Update KB

Authority note: Operational guidance for KB updates. KB format is defined in `.github/instructions/kb-format.instructions.md`; behavioral rules are in `AGENTS.md`.

You've completed significant work and learned something valuable. Document it in your KB file to preserve this knowledge for future reference.

## When to Update KB

Update your KB after:
- ✅ Solving a complex or non-obvious problem
- ✅ Discovering a useful pattern or convention
- ✅ Making a significant technical decision
- ✅ Learning from a mistake or receiving feedback
- ✅ Finding a reusable template or approach
- ✅ Identifying a common pitfall to avoid

**Don't update KB for**:
- ❌ Trivial or obvious information
- ❌ One-time, project-specific data
- ❌ Information that changes frequently
- ❌ Content that belongs in regular documentation

## KB Section Types

### 1. Learned Lessons

**When**: You learned something valuable from experience

**Format**:
```markdown
### YYYY-MM-DD: <Clear, descriptive title>

<What you learned - 2-3 sentences describing the lesson>

**Context**: <Where/when/why this lesson was learned>
**Outcome**: <What resulted from applying this lesson>
**Related**: <Links to files, KB entries, or resources>
```

**Example**:
```markdown
### 2025-12-03: API Documentation Requires Runnable Examples

When documenting APIs, developers need copy-paste ready examples,
not abstract pseudo-code. Always include curl commands and actual
response data with realistic values.

**Context**: Documented user service API, received feedback that 
examples were too abstract and not immediately usable.

**Outcome**: After adding curl examples and real response data, 
developer questions about the API decreased by ~60%.

**Related**: `docs/api/user-service.md`, writing-KB.md 
"Documentation Standards"
```

### 2. Patterns & Conventions

**When**: You established or discovered a reusable pattern

**Format**:
```markdown
### <Pattern Name>

<Description of the pattern>

```<language>
<Code example or template>
```

**When to Use**: <Situations where this pattern applies>
**Rationale**: <Why this pattern is preferred>
**Last Updated**: YYYY-MM-DD
```

**Example**:
```markdown
### Consistent API Error Response Format

All API errors should follow this standard JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "additional context if needed"
    },
    "timestamp": "2025-12-03T14:30:00Z",
    "request_id": "uuid-v4"
  }
}
```

**When to Use**: All REST API error responses across all services
**Rationale**: Consistent error handling makes client integration 
easier and improves debugging with request tracking
**Last Updated**: 2025-12-03
```

### 3. Decisions Log

**When**: You made an important technical choice

**Format**:
```markdown
### YYYY-MM-DD: <Decision Title>

**Decision**: <What was decided>

**Rationale**: <Why this decision was made>

**Alternatives Considered**: <Other options evaluated>

**Trade-offs**:
- Pros: <Benefits of this choice>
- Cons: <Drawbacks or costs>

**Status**: <Approved/Implemented/Under Review/Deprecated>

**Impact**: <How this affects the project>
```

**Example**:
```markdown
### 2025-12-03: Chose Fastify over Express Framework

**Decision**: Migrate from Express to Fastify framework for all 
new API services.

**Rationale**:
- 2x faster request handling in our benchmarks
- Superior TypeScript support out of the box
- Built-in schema validation using JSON Schema
- Modern async/await patterns throughout
- Better plugin architecture for modularity

**Alternatives Considered**:
- Express 5: Still in beta, limited improvements over v4
- Koa: Good but smaller ecosystem and community
- Hapi: Too heavyweight for our microservice needs

**Trade-offs**:
- Pros: Performance, TypeScript, modern patterns, validation
- Cons: Migration effort (~2 weeks), team learning curve, 
  smaller community than Express

**Status**: Approved, implementation scheduled for Q1 2026

**Impact**: All new API endpoints use Fastify. Existing Express 
services migrate gradually during maintenance cycles.
```

### 4. Quick Reference

**When**: You repeatedly look up the same information

**Format**:
```markdown
### <Category Name>

- <Quick reference item>
- <Quick reference item>
- <Quick reference item>
```

**Example**:
```markdown
### Common Commands

- Build: `npm run build`
- Test with coverage: `npm test -- --coverage`
- Lint with auto-fix: `npm run lint -- --fix`
- Dev server: `npm run dev` (runs on port 3000)
- Database migration: `npm run db:migrate`
- Generate API docs: `npm run docs:generate`

### Key Configuration Files

- API routes: `src/api/`
- Database models: `src/models/`
- Configuration: `config/` (environment-specific)
- Documentation: `docs/`
- Tests: `tests/` (mirrors src/ structure)
- Migrations: `db/migrations/`
```

### 5. Notes & Observations

**When**: You have informal insights worth recording

**Format**:
```markdown
### <Topic or Theme>

<Informal notes, observations, or insights>

**Date**: YYYY-MM-DD
**Relevance**: <Why this is worth noting>
```

**Example**:
```markdown
### Agent Collaboration Efficiency Insights

Noticed that handoffs work much better when including specific 
file paths and line numbers in requirements. Vague instructions 
like "improve the auth code" lead to back-and-forth in INBOX 
messages and wasted time.

Also, @review consistently catches edge cases that I miss during 
implementation. Worth having review validation on all public APIs 
before they ship to production.

**Date**: 2025-12-03
**Relevance**: Improves collaboration efficiency, reduces 
revision cycles by ~40%
```

## Before Adding Entry

Ask yourself:
- [ ] Is this knowledge worth preserving?
- [ ] Will this be useful in the future?
- [ ] Have I provided sufficient context?
- [ ] Is the lesson clear and actionable?
- [ ] Did I include relevant file references?
- [ ] Is this the right section for this entry?

## KB Maintenance

**After Every Session**:
- Add new lessons from completed work
- Update patterns if you discovered improvements
- Add quick reference items you looked up repeatedly

**Don't Forget**:
- Include dates (YYYY-MM-DD format)
- Provide context and outcomes
- Link to relevant files and resources
- Update "Last Updated" date at bottom of KB
- Never delete entries (archive if truly necessary)

## Your KB File Location

Add entries to your agent-specific KB file:
- Research Agent: `.github/agent-state/research-KB.md`
- Writing Agent: `.github/agent-state/writing-KB.md`
- Review Agent: `.github/agent-state/review-KB.md`

## Tips for Valuable KB Entries

✅ DO:
- Document both successes AND failures
- Include specific context and outcomes
- Explain rationale for decisions
- Link to relevant code/docs
- Use concrete examples
- Update entries when information changes

❌ DON'T:
- Document obvious or trivial information
- Skip context or outcomes
- Use vague descriptions
- Forget to date entries
- Copy-paste without understanding
- Let KB become outdated
