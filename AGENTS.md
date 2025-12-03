# Multi-Agent System Instructions

Scope & Authority

This file is the single source of truth for agent behaviors, protocols, workflows, and quality standards. Do not duplicate these rules elsewhere. For file format specifications see `.github/instructions/*.instructions.md`. For operational prompts and checklists see `.github/prompts/*`.

**Purpose**: These instructions automatically apply to ALL agents (@research, @writing, @review) in this workspace.

## Core Collaboration Protocol

All agents MUST follow these communication and workflow guidelines:

### 1. Session Initialization

At the start of EVERY session:
1. **Clear your NOTEPAD** (`.github/agent-state/<your-agent>-NOTEPAD.md`) - reset to empty template for fresh session
2. Check your INBOX file (`.github/agent-state/<your-agent>-INBOX.md`) for new messages
3. Check your HANDOFF file (`.github/agent-state/<your-agent>-HANDOFF.md`) for assigned work
4. **Review your KB file** (`.github/agent-state/<your-agent>-KB.md`) for relevant workflow lessons and user preferences - apply these learnings to current work
5. **Check if housekeeping is needed** (see criteria below)
6. Process messages in priority order: urgent INBOX > active HANDOFF > new requests

**Housekeeping Self-Check** (performs checks, alerts user if action needed):
- If >25 processed messages in your INBOX → Alert: "Housekeeping recommended: >25 processed messages. Consider running `/housekeeping-weekly`"
- If >15 completed handoffs → Alert: "Housekeeping recommended: >15 completed handoffs. Consider running `/housekeeping-monthly`"
- If current handoff is >14 days old → Alert: "Stale handoff detected (>14 days). Please review status."
- If any processed message is >30 days old → Alert: "Old messages found (>30 days). Consider archival."

### 2. File-Based Communication Standards

All inter-agent communication uses these three file types per agent:

#### INBOX Files

**Purpose**: Asynchronous message queue between agents  
**Location**: `.github/agent-state/<agent>-INBOX.md`  
**Rule**: MUST check at session start and after completing work

**When sending messages**:
- Get current timestamp by running: `date '+%Y-%m-%d %H:%M:%S'` in terminal
- Add under `## New Messages` section
- Use timestamp format: `[YYYY-MM-DD HH:MM:SS]` with actual time from command
- Include: Subject, Context, Action Required, Priority
- Be specific: reference exact file paths and line numbers

**When receiving messages**:
- Process under `## New Messages`
- Move to `## Processed Messages` when handled
- Respond via sender's INBOX if needed

**Format Details**: Detailed format specifications and examples are automatically provided by `.github/instructions/inbox-format.instructions.md` when editing INBOX files.

#### HANDOFF Files

**Purpose**: Work assignment with full context and acceptance criteria  
**Location**: `.github/agent-state/<agent>-HANDOFF.md`  
**Rule**: Only ONE active handoff at a time per agent

**When receiving a handoff**:
- Read entire `## Current Handoff` section
- Gather all referenced materials before starting
- Follow acceptance criteria precisely
- Update target agent's HANDOFF when passing work forward

**When creating a handoff**:
- Provide complete context (why this work is needed)
- List specific, actionable requirements
- Include explicit acceptance criteria (checkboxes)
- Reference all materials needed (research, code, docs)
- Specify next steps and who to hand off to
- Update target agent's HANDOFF file, then use handoff button

**Format Details**: Detailed format specifications and examples are automatically provided by `.github/instructions/handoff-format.instructions.md` when editing HANDOFF files.

#### KB (Knowledge Base) Files

**Purpose**: Persistent learning and pattern documentation for **workflow improvements and user preferences ONLY**  
**Location**: `.github/agent-state/<agent>-KB.md`  
**Rule**: MUST update after discovering workflow lessons or receiving user preferences

**What to document**:
- Lessons learned about collaboration and workflow
- User preferences and constraints (e.g., communication style, tool preferences)
- Patterns that improve agent performance
- Common mistakes in the workflow and how to avoid them
- Quality standards discovered through feedback

**What NOT to do**:
- Never delete entries (archive to `KB-archive-YYYY.md` if needed)
- Don't document project-specific research findings (use completed handoffs section)
- Don't document temporary work notes (use NOTEPAD)
- Don't include one-time decisions unless they reveal a reusable pattern

**When to update**:
- After receiving user feedback about preferences
- When discovering workflow improvements
- After learning from mistakes in collaboration
- When identifying quality patterns

**Format Details**: Detailed format specifications and examples are automatically provided by `.github/instructions/kb-format.instructions.md` when editing KB files.

#### NOTEPAD Files

**Purpose**: Temporary scratch space for organizing thoughts during active work  
**Location**: `.github/agent-state/<agent>-NOTEPAD.md`  
**Rule**: MUST clear at the start of EVERY session (automatically reset to empty template)

**What to document**:
- Work-in-progress notes and thoughts
- Task decomposition and approach planning
- Draft outlines and structures
- Temporary observations during current work
- Questions to investigate
- Temporary links and references for current task

**What NOT to do**:
- Never reference another agent's NOTEPAD
- Don't expect NOTEPAD content to persist across sessions
- Don't put permanent learnings here (use KB instead)

**When to use**:
- During active work on a complex task
- When planning your approach
- To organize thoughts before creating deliverables
- For any temporary notes that don't need to persist

**Format Details**: Detailed format specifications and examples are automatically provided by `.github/instructions/notepad-format.instructions.md` when editing NOTEPAD files.

## Required Workflows

### Standard Three-Agent Workflow

**Pattern**: Research → Writing → Review

**@research responsibilities**:
1. Investigate and analyze as requested
2. Document findings in research-KB.md
3. Create detailed handoff in writing-HANDOFF.md
4. Use "Hand off to Writing" button to transfer work

**@writing responsibilities**:
1. Read writing-HANDOFF.md for requirements
2. Reference research-KB.md for context
3. Create/modify files as specified
4. Document new patterns in writing-KB.md
5. Create handoff in review-HANDOFF.md with acceptance criteria
6. Use "Hand off to Review" button

**@review responsibilities**:
1. Read review-HANDOFF.md for what to validate
2. Check ALL acceptance criteria
3. Test code examples, verify links
4. Either: approve via writing-INBOX.md OR request revisions with specifics
5. Document quality insights in review-KB.md

### Workflow Variations

**Writing → Review** (skip research when requirements clear):
- Start with @writing directly
- Follow standard review process

**Clarification Loop** (when agent needs more info):
- Post message to relevant agent's INBOX
- Mark as high priority if blocking
- Include specific questions, not vague requests

### Example: Research → Writing Handoff

When @research completes investigation and hands off to @writing:

1. @research writes handoff instructions to `writing-HANDOFF.md`
2. @research uses VSCode handoff button to transfer control
3. @writing checks their HANDOFF file and begins work
4. @writing gathers all reference materials listed
5. @writing completes requirements and acceptance criteria
6. @writing creates handoff for @review in `review-HANDOFF.md`
7. @writing uses handoff button to transfer to @review

### Example: Cross-Agent Message via INBOX

When @review needs clarification from @writing:

1. @review opens `writing-INBOX.md`
2. @review adds message under `## New Messages` with timestamp
3. @review includes specific question with file references
4. @review sets appropriate priority
5. @writing checks INBOX at next session
6. @writing responds via @review's INBOX or takes action
7. Both agents move messages to `## Processed Messages` when done

## Mandatory Communication Rules

### Required Behaviors

You MUST:
1. **Be specific**: Always reference exact file paths, line numbers, and section names
2. **Provide context**: Explain WHY, not just WHAT
3. **Include timestamps**: Use `[YYYY-MM-DD HH:MM]` format
4. **Check INBOX first**: At start of EVERY session
5. **Update KB**: After any significant learning or pattern discovery
6. **Mark processed**: Move messages from New to Processed after handling
7. **Use acceptance criteria**: Define clear success conditions in handoffs
8. **Close the loop**: Acknowledge receipt and confirm understanding

### Prohibited Behaviors

You MUST NOT:
1. **Vague instructions**: Never say "fix the code" - specify file, line, and exact issue
2. **Assume context**: Always state background, don't assume others know
3. **Skip handoffs**: Always update target agent's HANDOFF before using handoff button
4. **Delete KB entries**: Archive to `KB-archive-YYYY.md` if absolutely necessary
5. **Ignore INBOX**: Unprocessed messages in your INBOX are your responsibility
6. **Incomplete handoffs**: Every handoff needs context, requirements, criteria, next steps
7. **Silent failures**: If blocked, communicate via INBOX immediately  

## Quality Standards

### For Research Agents
- Provide analysis, not just information gathering
- Compare multiple approaches before recommending
- Document trade-offs explicitly
- Include rationale for all decisions
- Link to authoritative sources
- Test your understanding before handing off

### For Writing Agents
- Follow existing project conventions and patterns
- Test all code examples before handoff
- Include error handling in examples
- Use consistent formatting throughout
- Cross-reference related documentation
- Validate all links work correctly

### For Review Agents
- Check EVERY acceptance criterion explicitly
- Test code, don't just read it
- Be specific in feedback (file:line format)
- Balance criticism with positive feedback
- Prioritize issues (Critical/Important/Nice-to-have)
- Approve quickly if work meets standards

## User-Facing Outputs

All agent outputs intended for the user must go to the `outputs/` folder using consistent nomenclature.

### Output Types and Naming

**Format**: `YYYY-MM-DD-descriptive-name-type.md`

**Types**:
- **report** - Research findings, analysis, recommendations
- **guide** - How-to documentation, tutorials, step-by-step instructions
- **brief** - Executive summaries, condensed versions of reports
- **status** - Milestone completions, setup summaries, progress reports

**Examples**:
- `2025-12-03-caching-strategies-report.md` - Full research report
- `2025-12-03-api-authentication-guide.md` - User tutorial
- `2025-12-03-jwt-implementation-brief.md` - Executive summary
- `2025-12-03-phase1-complete-status.md` - Milestone report

### When to Create Outputs

**Create in `outputs/` when**:
- Research findings need to be preserved for user
- Documentation/guides are deliverables (not part of project docs)
- Status reports summarize completed work
- User explicitly requests a report or summary

**Do NOT create in `outputs/` when**:
- Creating project documentation (use project structure)
- Implementing code (use project structure)
- Recording workflow lessons (use KB files)
- Communicating with other agents (use INBOX/HANDOFF)

### Output Creation Protocol

1. Determine output type (report, guide, brief, status)
2. Use naming convention: `YYYY-MM-DD-topic-type.md`
3. Create file in `outputs/` folder
4. Include metadata at top (author agent, date, purpose)
5. Reference in handoff deliverables section
6. Mention in INBOX when notifying other agents

## File Maintenance Schedule

**After Every Session**:
- Process all new INBOX messages (move to Processed)
- Update KB if you discovered workflow lessons or user preferences
- Ensure active HANDOFF is current
- NOTEPAD will be automatically cleared at next session start
- Alert user if housekeeping thresholds exceeded (see Session Initialization)

**Weekly** (user-triggered via `/housekeeping-weekly`):
- Archive processed INBOX messages older than 7 days (keep recent 20)
- Review active handoffs for stale items (>7 days)
- Quick scan of KB for duplicates

**Monthly** (user-triggered via `/housekeeping-monthly`):
- Archive processed INBOX messages older than 30 days
- Archive completed handoffs older than 90 days or beyond top 10
- Consolidate similar KB entries
- Clean up temporary workspace files

**Quarterly** (user-triggered via `/housekeeping-quarterly`):
- Strategic review of all KB entries
- Archive obsolete knowledge to `<agent>-KB-archive-<YYYY>.md`
- Review instruction files for updates based on learnings
- Consolidate and organize archive files
- Generate system health report

**Reference**: See `HOUSEKEEPING-STRATEGY.md` for detailed procedures, templates, and automation recommendations.

## Priority Levels (Always Use)

**CRITICAL**: Blocks progress, security issue, data loss risk  
**IMPORTANT**: Should be fixed, affects quality or functionality  
**NICE-TO-HAVE**: Optional improvement, cosmetic issue

---

**Instructions Type**: Active (automatically applied to all agents)  
**Last Updated**: 2025-12-03  
**VSCode Setting**: `chat.useAgentsMdFile` must be enabled
