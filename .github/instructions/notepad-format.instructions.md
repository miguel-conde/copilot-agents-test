---
description: Format guidelines for agent NOTEPAD files
applyTo: '**/*-NOTEPAD.md'
---

# NOTEPAD File Format

## Purpose

NOTEPAD files are **temporary scratch spaces** for agents to organize thoughts and plan work during active sessions. They are automatically cleared at the start of each new session.

## Key Characteristics

- **Temporary**: Content does not persist across sessions
- **Private**: Never referenced by other agents
- **Flexible**: Can be organized however works best for current task
- **Session-scoped**: Automatically reset at session start

## Standard Structure

```markdown
# <Agent Name> NOTEPAD

**Session**: YYYY-MM-DD HH:MM
**Current Task**: [Brief description]

## Approach

[How I plan to tackle this task]

## Draft Outline

[Rough structure or plan for deliverable]

## Work Notes

[Observations and thoughts while working]

## Questions

[Things to clarify or investigate]

## Temporary References

[Links and resources for current task only]
```

## What Belongs in NOTEPAD

✅ **DO use NOTEPAD for**:
- Breaking down complex tasks into steps
- Drafting structure before creating final deliverable
- Tracking progress on multi-step work
- Noting observations specific to current task
- Planning your approach to a problem
- Temporary bookmarks and references
- Questions that arise during work

## What Does NOT Belong in NOTEPAD

❌ **DON'T use NOTEPAD for**:
- Permanent learnings (→ use KB instead)
- Information other agents need (→ use INBOX instead)
- Work assignment details (→ use HANDOFF instead)
- Research findings for reports (→ document in final deliverable)
- Anything you need to remember next session (→ use KB)

## Example 1: Research Agent NOTEPAD

```markdown
# Research Agent NOTEPAD

**Session**: 2025-12-03 14:30
**Current Task**: Investigate MCP server architecture for tutorial

## Approach

1. Start with official MCP docs
2. Look for Python SDK examples
3. Find minimal server implementation
4. Document architecture concepts

## Draft Outline

1. Architecture overview
2. Client-server model
3. Transport layer (stdio)
4. Code example structure

## Work Notes

- Found FastMCP class in Python SDK - seems like the easiest approach
- Official docs have good diagrams
- Need to clarify difference between mcp.json (consumer) vs providing server

## Questions

- How exactly does VS Code connect to local server?
- What's the registration process?

## Temporary References

- https://modelcontextprotocol.io/docs/learn/architecture
- GitHub: modelcontextprotocol/python-sdk examples folder
```

## Example 2: Writing Agent NOTEPAD

```markdown
# Writing Agent NOTEPAD

**Session**: 2025-12-03 16:00
**Current Task**: Create MCP server guide from research

## Approach

- Structure as Q&A format (7 questions from handoff)
- Lead with architecture explanation
- Provide complete runnable code example
- Keep language simple and direct

## Draft Outline

1. What is MCP architecture?
2. How to create minimal server?
3. Custom tool example (timestamp)
4. VS Code registration process
5. mcp.json clarification
6. Security model
7. References section

## Work Notes

- Research KB has all the details I need
- Code example looks clean - just needs comments
- Important to distinguish providing vs consuming

## Questions

- Should I add troubleshooting section?
- Any prerequisites beyond Python 3.8+?

## Temporary References

- research-KB.md section "Local MCP Server Creation"
- writing-HANDOFF.md for requirements
```

## Example 3: Review Agent NOTEPAD

```markdown
# Review Agent NOTEPAD

**Session**: 2025-12-03 16:20
**Current Task**: Review MCP server guide

## Approach

1. Check all 6 acceptance criteria explicitly
2. Verify code syntax and completeness
3. Test all external links
4. Check clarity for target audience

## Work Notes

- Architecture explanation is clear ✓
- Python code looks correct - has proper decorator usage ✓
- Step-by-step instructions are complete ✓
- Links need to be verified

## Questions

- None so far

## Temporary References

- outputs/2025-12-03-local-mcp-server-guide.md
- review-HANDOFF.md for acceptance criteria
```

## Session Management

### At Session Start

Agents MUST clear their NOTEPAD by resetting it to the empty template:

```markdown
# <Agent Name> NOTEPAD

**Session**: [current date/time]
**Status**: This file is cleared at the start of each new session

## Current Task

## Approach

## Draft Outline

## Observations

## Questions

## Temporary Links/References
```

### During Work

- Update freely as thoughts develop
- Don't worry about format perfection
- Use whatever structure helps current task

### At Session End

- No cleanup needed
- Content will be cleared next session
- Permanent insights go to KB before ending

## Tips for Effective NOTEPAD Use

1. **Start with task description**: Always note what you're working on
2. **Plan before doing**: Sketch approach before executing
3. **Capture questions**: Write down things to clarify as they arise
4. **Track progress**: Note what's done vs what remains
5. **Extract lessons**: Before ending session, move learnings to KB

---

**Last Updated**: 2025-12-03
**Auto-applied**: This format is automatically attached when editing NOTEPAD files
