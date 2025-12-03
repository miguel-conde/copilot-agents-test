# Quick Start: Multi-Agent Collaboration System

Get started with the multi-agent collaboration system in 5 minutes.

## Overview

This workspace has three specialized AI agents that work together:

- **@research** - Gathers information and analyzes requirements
- **@writing** - Creates documentation and code
- **@review** - Validates quality and provides feedback

They communicate through file-based messaging (INBOX, HANDOFF, KB files).

## Basic Usage

### 1. Start a Task

Mention the agent you want to start with:

```
@research Please analyze authentication options for our API
```

The agent will investigate and prepare specifications.

### 2. Agent Does Their Work

Each agent:
1. Checks their INBOX for messages
2. Reads their HANDOFF for assigned work
3. Completes the work
4. Documents learnings in their KB
5. Hands off to the next agent

### 3. Automatic Handoffs

Agents use handoff buttons to pass work:
- @research → @writing (when research is complete)
- @writing → @review (when implementation is done)
- @review → @writing (when revisions needed)

### 4. Track Progress

Monitor agent communication:
- Check `.github/agent-state/<agent>-INBOX.md` for messages
- Check `.github/agent-state/<agent>-HANDOFF.md` for current work
- Check `.github/agent-state/<agent>-KB.md` for documented knowledge

## Example Task

**You**: `@research I need documentation for JWT authentication`

**What Happens**:

1. **@research** investigates:
   - Analyzes the JWT implementation
   - Documents findings in `research-KB.md`
   - Creates specs in `writing-HANDOFF.md`
   - Clicks "Hand off to Writing"

2. **@writing** implements:
   - Reads handoff instructions
   - Creates `docs/auth/jwt-authentication.md`
   - Adds code examples
   - Updates `review-HANDOFF.md` with acceptance criteria
   - Clicks "Hand off to Review"

3. **@review** validates:
   - Checks technical accuracy
   - Tests code examples
   - Either approves or requests revisions
   - Posts feedback to `writing-INBOX.md`

4. **Done!** - You have approved, high-quality documentation

## Communication Files

Each agent has three files in `.github/agent-state/`:

### INBOX
Messages from other agents. Agents check this at start of each session.

**Example**:
```markdown
### [2025-12-03 14:30] From @review
**Subject**: Please clarify token expiration time

The documentation says 7 days but code shows 30 days.
Which is correct?

**Priority**: High
```

### HANDOFF
Current work assignment with full context and requirements.

**Example**:
```markdown
## Current Handoff

**From**: @research
**Task**: Create API documentation

### Requirements
1. Document all 5 endpoints
2. Include code examples
3. Add error codes

### Reference Materials
- research-KB.md: "API Analysis"
- Code: `src/api/`
```

### KB (Knowledge Base)
Learned lessons, patterns, and decisions for future reference.

**Example**:
```markdown
### 2025-12-03: API Documentation Best Practices

When documenting APIs:
1. Always include request/response examples
2. Document all error codes
3. Show cURL examples first
4. Add rate limiting information

**Context**: Documented user API
**Outcome**: Clear, comprehensive docs
```

## Agent Interaction Patterns

### Quick Question
Send a message to agent's INBOX:

```markdown
### [2025-12-03 10:00] From @writing
**Subject**: Quick question

Should I use TypeScript or JavaScript for examples?

**Priority**: Low
```

### Request Clarification
When you need more information:

```markdown
### [2025-12-03 11:00] From @writing
**Subject**: Need clarification on authentication

Your research mentions "token-based auth" but doesn't specify
if it's JWT or OAuth2. Please clarify.

**Priority**: High (blocking my work)
```

### Hand Off Work
Update target agent's HANDOFF file, then click handoff button.

## File Locations

```
.github/
├── copilot-instructions.md          # System-wide instructions
├── agents/
│   ├── research.agent.md            # Research agent config
│   ├── writing.agent.md             # Writing agent config
│   └── review.agent.md              # Review agent config
└── agent-state/
    ├── research-INBOX.md            # Research messages
    ├── research-HANDOFF.md          # Research assignments
    ├── research-KB.md               # Research knowledge
    ├── writing-INBOX.md             # Writing messages
    ├── writing-HANDOFF.md           # Writing assignments
    ├── writing-KB.md                # Writing knowledge
    ├── review-INBOX.md              # Review messages
    ├── review-HANDOFF.md            # Review assignments
    └── review-KB.md                 # Review knowledge

AGENTS.md                            # Detailed file formats
./WORKFLOWS.md                       # Workflow examples
```

## Tips

### For Efficiency
- Start with @research for investigation tasks
- Start with @writing for implementation tasks
- Use handoff buttons to automate transitions
- Check INBOX files to see what's happening

### For Quality
- Review agents check their INBOX at session start
- Agents document learnings in KB files
- Acceptance criteria ensure quality standards
- Handoffs include all necessary context

### For Troubleshooting
- Check INBOX for error messages
- Review HANDOFF for current assignments
- Look in KB for past decisions and patterns
- See ./WORKFLOWS.md for detailed examples

## Common Commands

### Start Research
```
@research Investigate [topic]
```

### Start Writing
```
@writing Create documentation for [feature]
```

### Request Review
```
@review Please review [files/work]
```

### Use Prompt Files

The workspace includes helpful prompt files you can invoke with `/`:

- **/start-session** - Checklist for initializing an agent session (check INBOX, HANDOFF, KB)
- **/handoff-to-writing** - Guide for creating a handoff to the Writing agent
- **/handoff-to-review** - Guide for creating a handoff to the Review agent
- **/send-inbox-message** - Format for sending messages between agents
- **/update-kb** - Guide for documenting lessons learned in KB files

**Example**:
```
/start-session
```
This helps you properly initialize when working as an agent.

### Check Status
Look at agent state files:
```
- .github/agent-state/research-HANDOFF.md (current work)
- .github/agent-state/writing-INBOX.md (messages)
- .github/agent-state/review-KB.md (learnings)
```

## Next Steps

1. **Read full documentation**:
   - `AGENTS.md` - File format details and examples
   - `./WORKFLOWS.md` - Complete workflow scenarios
   - `.github/copilot-instructions.md` - System overview

2. **Try a simple task**:
   ```
   @research What's the best way to structure our project documentation?
   ```

3. **Monitor the collaboration**:
   - Watch INBOX files for messages
   - Check HANDOFF files for work assignments
   - Review KB files for documented learnings

4. **Explore agent capabilities**:
   - Each agent's `.agent.md` file lists their tools and skills
   - Try different types of tasks
   - Experiment with handoffs

## Need Help?

- **File formats**: See `AGENTS.md`
- **Workflow examples**: See `./WORKFLOWS.md`
- **Agent roles**: See `.github/copilot-instructions.md`
- **Troubleshooting**: See `./WORKFLOWS.md` troubleshooting section

---

**Ready to start?** Try: `@research Analyze the best practices for [your topic]`
