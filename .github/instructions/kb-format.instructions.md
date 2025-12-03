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

KB (Knowledge Base) files store **workflow lessons learned and user preferences ONLY**. They serve as the agent's long-term memory for improving collaboration patterns and respecting user constraints.

**Key Principle**: KB is for lessons that improve how we work, not what we research. Project-specific research findings belong in reports or completed handoffs.

**What Belongs in KB**:
- Lessons about collaboration and workflow
- User preferences and constraints
- Patterns that improve agent performance
- Common mistakes in the workflow and how to avoid them
- Quality standards discovered through feedback

**What Does NOT Belong in KB**:
- Project-specific research findings (→ use reports or completed handoffs)
- Temporary work notes (→ use NOTEPAD)
- One-time technical decisions (→ unless they reveal a reusable pattern)

**Archive Principle**: Never delete entries, only archive to `<agent>-KB-archive-YYYY.md` if obsolete.

## Required File Structure

```markdown
# <Agent Name> Knowledge Base

## User Preferences

### YYYY-MM-DD: <Preference Category>
<Description of user preference or constraint>

**Type**: <Communication Style / Tool Preference / Workflow Constraint / Format Preference>  
**Context**: <When this preference was expressed>  
**Application**: <How to apply this preference in work>  
**Examples**: <Specific examples of applying the preference>

---

## Workflow Lessons

### YYYY-MM-DD: <Lesson Title>
<Description of what was learned about workflow or collaboration>

**Context**: <Situation where lesson was learned>  
**Outcome**: <Result of applying the lesson>  
**Pattern**: <Reusable pattern derived from this lesson>  
**Related**: <Links to other KB entries or references>

---

## Quality Standards

### <Standard Category>
<Description of quality standard or validation approach>

**Criteria**: <Specific quality criteria>  
**Validation**: <How to validate this standard>  
**Feedback Source**: <Where this standard came from>  
**Last Updated**: YYYY-MM-DD

---

## Technical Patterns

### <Pattern Name> (Workflow-Relevant Only)
<Description of reusable workflow pattern>

**When to Use**: <Situations where this pattern applies>  
**Steps**: <How to apply the pattern>  
**Rationale**: <Why this pattern improves workflow>  
**Last Updated**: YYYY-MM-DD

---

## Anti-Patterns

### <Anti-Pattern Name>
<Description of what to avoid in workflow>

**Problem**: <What goes wrong>  
**Better Approach**: <What to do instead>  
**Example**: <Specific instance>  
**Last Updated**: YYYY-MM-DD

---

## Quick Reference

### <Category Name> (Workflow Commands/Shortcuts Only)
- <Quick reference item>
- <Quick reference item>

---

## Notes & Observations

### <Topic or Theme> (Workflow-Related Only)
<Informal observations about workflow patterns or collaboration>

**Date**: YYYY-MM-DD  
**Relevance**: <Why this improves workflow>

---

**Last Updated**: YYYY-MM-DD  
**Entries**: <Total count>
```

## KB Section Guidelines

### 1. User Preferences
**Purpose**: Document explicit user preferences and constraints for all work

**When to Add**:
- User expresses a communication style preference
- User specifies tool or technology preferences
- User describes workflow constraints or requirements
- User provides explicit guidance on approach

**Entry Requirements**:
- Date in title (YYYY-MM-DD format)
- Clear preference category
- Type classification (Communication/Tool/Workflow/Format)
- Context when expressed
- How to apply the preference
- Specific examples

**Example**:
```markdown
### 2025-12-03: Communication Style Preference
User prefers direct, concise communication without unnecessary pleasantries 
or verbose explanations. Focus on facts and actionable next steps.

**Type**: Communication Style  
**Context**: User feedback after several exchanges where responses were too long  
**Application**: Keep responses focused, use bullet points, skip phrases like 
"I hope this helps" or "Let me know if you have questions"  
**Examples**: 
- Good: "Updated file. Next: test the changes."
- Bad: "I've gone ahead and updated the file for you! I really hope this 
  helps solve your problem. Please let me know if you have any questions or 
  if there's anything else I can help with!"

---
```

### 2. Workflow Lessons
**Purpose**: Document learnings about collaboration patterns and workflow improvements

**When to Add**:
- After discovering better collaboration approach
- When a workflow pattern succeeds or fails
- After receiving feedback about process
- When identifying process bottlenecks

**Entry Requirements**:
- Date in title (YYYY-MM-DD format)
- Clear lesson title focused on workflow
- Context explaining situation
- Outcome of applying the lesson
- Reusable pattern derived
- Related links

**Example**:
```markdown
### 2025-12-03: Always Check INBOX Before Starting New Work
When beginning a session, checking INBOX first prevents working on stale 
assumptions or missing important context updates from other agents.

**Context**: Started work on task without checking INBOX, later discovered 
requirements had changed via message from @research  
**Outcome**: Had to redo 30 minutes of work. Now check INBOX at session start.  
**Pattern**: Session init checklist: 1) Check INBOX, 2) Check HANDOFF, 
3) Review KB for relevant lessons, 4) Begin work  
**Related**: AGENTS.md "Session Initialization"

---
```

### 3. Quality Standards
**Purpose**: Document quality criteria and validation approaches discovered through work

**When to Add**:
- After receiving quality-related feedback
- When discovering effective validation approach
- After catching issues through specific checks
- When establishing new quality bar

**Entry Requirements**:
- Standard category name
- Specific quality criteria
- Validation method
- Feedback source
- Last updated date

**Example**:
```markdown
### Code Example Validation
All code examples in documentation must be tested before handoff to ensure 
they execute without errors.

**Criteria**: 
- Code runs without syntax errors
- Code produces expected output
- All imports are included
- Code is self-contained (no hidden dependencies)

**Validation**: 
1. Copy code example to test file
2. Run with appropriate interpreter
3. Verify output matches documentation
4. Check for any warnings or deprecations

**Feedback Source**: @review feedback after finding broken examples in user docs  
**Last Updated**: 2025-12-03

---
```

### 4. Technical Patterns
**Purpose**: Document reusable workflow patterns for approaching work (NOT project code patterns)

**When to Add**:
- After discovering effective workflow approach
- When establishing tool usage pattern
- After finding efficient way to collaborate
- When documenting reusable process

**Entry Requirements**:
- Clear pattern name
- Description focused on workflow
- When to use (applicability)
- Steps to apply
- Rationale
- Last updated date

**Example**:
```markdown
### Parallel Research Gathering
When research requires checking multiple independent sources, use parallel 
tool calls to gather information faster, then synthesize results.

**When to Use**: Research tasks with 3+ independent information sources  
**Steps**:
1. Identify all independent sources needed
2. Make parallel fetch_webpage or github_repo calls
3. Review all results together
4. Synthesize findings into coherent analysis

**Rationale**: Reduces research time by ~50% compared to sequential fetching, 
improves thoroughness by seeing all information before drawing conclusions  
**Last Updated**: 2025-12-03

---
```

### 5. Anti-Patterns
**Purpose**: Document workflow mistakes to avoid

**When to Add**:
- After making workflow mistake
- When identifying collaboration blockers
- After discovering inefficient approach
- When receiving feedback about process issues

**Entry Requirements**:
- Clear anti-pattern name
- Problem description
- Better approach
- Specific example
- Last updated date

**Example**:
```markdown
### Starting Work Without Context Gathering
Don't start writing code or documentation before fully understanding 
requirements and gathering all relevant context.

**Problem**: Leads to rework, misaligned deliverables, wasted time  
**Better Approach**: 
1. Read full handoff including acceptance criteria
2. Gather all referenced materials
3. Ask clarifying questions if needed
4. Create outline/plan before executing

**Example**: Started writing API docs without reading research findings about 
user needs. Had to completely rewrite after realizing wrong focus.  
**Last Updated**: 2025-12-03

---
```

### 6. Quick Reference
**Purpose**: Workflow commands, shortcuts, and frequently used patterns

**When to Add**:
- After discovering useful workflow command
- When establishing shortcut or alias
- After documenting frequently used pattern
- When creating workflow template

**Entry Requirements**:
- Category name
- List of quick reference items
- Focus on workflow, not project code

**Example**:
```markdown
### Git Workflow Commands
- Check branch status before handoff: `git status && git diff`
- Get timestamp for INBOX: `date '+%Y-%m-%d %H:%M:%S'`
- Count lines in file: `wc -l <file>`
- Search across KB files: `grep -r "pattern" .github/agent-state/*-KB.md`

---
```

### 7. Notes & Observations
**Purpose**: Informal observations about workflow patterns

**When to Add**:
- After noticing workflow pattern
- When observing collaboration dynamics
- After informal discovery about process
- When noting workflow context

**Entry Requirements**:
- Topic or theme (workflow-related)
- Informal description
- Date
- Relevance to workflow

**Example**:
```markdown
### Handoff Completeness Correlation
Noticed that handoffs with explicit acceptance criteria (checkboxes) get 
completed correctly ~90% of time, while vague handoffs often require 
clarification loops.

**Date**: 2025-12-03  
**Relevance**: When creating handoffs, always include specific acceptance 
criteria as checkboxes to improve success rate

---
```

## Best Practices

### What Makes a Good KB Entry

**DO**:
- Focus on workflow lessons and user preferences
- Be specific with examples
- Include context and rationale
- Date all entries
- Link to related entries
- Keep entries focused and scannable
- Update when patterns evolve
- Document WHY, not just WHAT

**DON'T**:
- Document project research findings (→ use reports or completed handoffs)
- Include temporary notes (→ use NOTEPAD)
- Make vague observations without examples
- Duplicate information across sections
- Delete entries (archive instead)
- Mix different topics in one entry
- Forget to update timestamps
- Document one-time technical decisions unless they reveal reusable patterns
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

### User Preferences - Template
```markdown
### YYYY-MM-DD: [Preference Category]
[Description of user preference or constraint]

**Type**: [Communication Style / Tool Preference / Workflow Constraint / Format Preference]  
**Context**: [When this preference was expressed]  
**Application**: [How to apply this preference in work]  
**Examples**: [Specific examples of applying the preference]
```

### Workflow Lessons - Template
```markdown
### YYYY-MM-DD: [Clear, descriptive title about workflow]
[What you learned about collaboration or workflow - 2-3 sentences]

**Context**: [Where/when/why this lesson was learned]  
**Outcome**: [What resulted from applying this lesson]  
**Pattern**: [Reusable pattern derived from this lesson]  
**Related**: [Links to other KB entries or references]
```

### Quality Standards - Template
```markdown
### [Standard Category]
[Description of quality standard or validation approach]

**Criteria**: [Specific quality criteria]  
**Validation**: [How to validate this standard]  
**Feedback Source**: [Where this standard came from]  
**Last Updated**: YYYY-MM-DD
```

### Technical Patterns - Template (Workflow-Relevant Only)
```markdown
### [Pattern Name]
[Description of reusable workflow pattern - 2-3 sentences]

**When to Use**: [Situations where pattern applies]  
**Steps**: [How to apply the pattern]  
**Rationale**: [Why this pattern improves workflow]  
**Last Updated**: YYYY-MM-DD
```

### Anti-Patterns - Template
```markdown
### [Anti-Pattern Name]
[What to avoid in workflow]

**Problem**: [What goes wrong]  
**Better Approach**: [What to do instead]  
**Example**: [Specific instance]  
**Last Updated**: YYYY-MM-DD
```

## KB Maintenance

### After Every Session
- Add user preferences if expressed
- Add workflow lessons learned
- Update quality standards from feedback
- Record workflow observations

### Weekly Review
- Update "Last Updated" date at bottom
- Update entry count
- Review recent entries for consolidation opportunities
- Check if any patterns need updating

### Monthly Review
- Consolidate similar workflow lessons
- Update patterns that have evolved
- Review anti-patterns for accuracy
- Organize user preferences by category

### Archive Policy
**When to Archive**:
- Patterns no longer relevant to workflow
- Obsolete workflow lessons (process changed)
- Outdated quality standards (superseded)

**How to Archive**:
- Move to `<agent>-KB-archive-YYYY.md`
- Include note about why archived
- Keep reference in main KB if historically relevant

**Never Archive**:
- Current user preferences
- Active workflow lessons (last 6 months)
- Quality standards still in use

## KB Quality Checklist

Before adding a KB entry, verify:
- [ ] Entry includes date (YYYY-MM-DD)
- [ ] Clear, descriptive title
- [ ] Sufficient context provided
- [ ] Outcome or impact stated
- [ ] Related resources linked
- [ ] Entry is about WORKFLOW or USER PREFERENCES (not project research)
- [ ] Rationale is explained
- [ ] Proper section chosen
- [ ] "Last Updated" date current
- [ ] Examples provided where helpful

## Integration with Other Files

### KB → INBOX
Reference KB entries in INBOX messages to provide context:
```markdown
See research-KB.md section "Workflow Lessons > Effective Research Patterns 2025-12-03" for details.
```

### KB → HANDOFF
Point to KB sections in handoff reference materials:
```markdown
### Reference Materials
- research-KB.md "User Preferences > Communication Style"
```

### HANDOFF → KB
After completing handoffs, add workflow lessons to KB:
```markdown
### 2025-12-03: Effective Handoff Structure
Clear acceptance criteria reduce revision cycles by ~40%.

**Context**: Completed 10 handoffs, tracked revision requests  
**Outcome**: Handoffs with checkboxes needed fewer clarifications  
**Pattern**: Always use checkboxes for acceptance criteria in handoffs  
**Related**: AGENTS.md "HANDOFF Files"
```

### User Feedback → KB
When user expresses preferences, document immediately:
```markdown
### 2025-12-03: Testing Approach Preference
User prefers pytest with fixtures over unittest.

**Type**: Tool Preference  
**Context**: User feedback during test review  
**Application**: Use pytest for all new Python tests, include fixtures for common setup  
**Examples**: See `tests/` directory for reference implementation
```
