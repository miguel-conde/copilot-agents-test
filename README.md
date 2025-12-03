# Multi-Agent Collaboration Workspace

This workspace implements a multi-agent collaboration system where specialized AI agents work together through file-based communication to complete complex tasks.

## Overview

Three specialized agents collaborate to handle research, implementation, and quality assurance:

- **@research** - Information gathering and analysis
- **@writing** - Documentation and code creation
- **@review** - Quality validation and feedback

## Quick Start

1. **Start a task** with any agent:
   ```
   @research Analyze authentication options for our API
   ```

2. **Agents collaborate automatically**:
   - @research investigates → hands off to @writing
   - @writing creates content → hands off to @review
   - @review validates → approves or requests revisions

3. **Track progress** via agent state files:
   - INBOX: Messages between agents
   - HANDOFF: Current work assignments
   - KB: Documented learnings and patterns

## Documentation

- **[QUICK-START.md](QUICK-START.md)** - Get started in 5 minutes
- **[AGENTS.md](AGENTS.md)** - File formats and communication patterns
- **[WORKFLOWS.md](WORKFLOWS.md)** - Detailed workflow examples
- **[.github/copilot-instructions.md](.github/copilot-instructions.md)** - System architecture

## Agent Capabilities

### @research
- Information gathering and analysis
- Technology evaluation and comparison
- Requirements analysis
- Best practices research

### @writing  
- Documentation creation
- Code implementation
- Content development
- Template and example creation

### @review
- Quality validation
- Technical accuracy verification
- Security review
- Constructive feedback

## File Structure

```
.github/
├── copilot-instructions.md          # System overview
├── agents/                           # Agent configurations
│   ├── research.agent.md
│   ├── writing.agent.md
│   └── review.agent.md
├── prompts/                          # Reusable user prompts
│   ├── start-session.prompt.md      # Session initialization
│   ├── handoff-to-writing.prompt.md # Create Writing handoff
│   ├── handoff-to-review.prompt.md  # Create Review handoff
│   ├── send-inbox-message.prompt.md # Format INBOX messages
│   └── update-kb.prompt.md          # Document learnings
└── agent-state/                      # Agent communication
    ├── research-INBOX.md             # Messages
    ├── research-HANDOFF.md           # Work assignments
    ├── research-KB.md                # Knowledge base
    ├── writing-INBOX.md
    ├── writing-HANDOFF.md
    ├── writing-KB.md
    ├── review-INBOX.md
    ├── review-HANDOFF.md
    └── review-KB.md

docs/                                 # Reference documentation
├── WORKFLOWS.md                      # Workflow examples
├── QUICK-START.md                    # Quick start guide
├── ARCHITECTURE.md                   # System architecture
├── DIRECTORY.md                      # Complete file structure
└── history/
    └── PROJECT-REQUIREMENTS.md       # Original requirements

outputs/                              # Agent deliverables for users
└── YYYY-MM-DD-topic-type.md          # Reports, guides, briefs, status

AGENTS.md                             # Communication details
HOUSEKEEPING-STRATEGY.md              # Maintenance procedures
```

## Prompt Files

The workspace includes reusable prompt files in `.github/prompts/` that you can invoke with `/` commands:

- **/start-session** - Initialize agent session (check INBOX, HANDOFF, KB)
- **/handoff-to-writing** - Create complete handoff to Writing agent
- **/handoff-to-review** - Create handoff to Review agent with criteria
- **/send-inbox-message** - Send properly formatted messages between agents
- **/update-kb** - Document lessons learned in Knowledge Base files

These prompts help you follow the correct workflows when managing agent collaboration.

## Example Workflow

**User Request**: "Document our JWT authentication system"

1. **@research** analyzes the implementation
   - Investigates code in `src/auth/`
   - Documents findings in `research-KB.md`
   - Creates specifications in `writing-HANDOFF.md`

2. **@writing** creates documentation
   - Reads handoff instructions
   - Creates comprehensive docs with examples
   - Updates `review-HANDOFF.md` with acceptance criteria

3. **@review** validates quality
   - Checks technical accuracy
   - Tests code examples
   - Provides feedback or approval

Result: High-quality, validated documentation created through agent collaboration.

## Key Features

- **Automatic Handoffs**: Agents pass work seamlessly using handoff buttons
- **File-Based Communication**: All communication persists in markdown files
- **Knowledge Retention**: KB files capture learnings for future reference
- **Quality Assurance**: Built-in review process ensures high standards
- **Transparency**: All agent communication is visible and traceable

## Getting Started

See **[QUICK-START.md](docs/QUICK-START.md)** for a 5-minute introduction.

Try your first collaboration:
```
@research What are the best practices for structuring API documentation?
```

## Learn More

- **VSCode Copilot Customization**: https://code.visualstudio.com/docs/copilot/customization/overview
- **Context Engineering Guide**: https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide
- **Prompt Engineering Guide**: https://code.visualstudio.com/docs/copilot/guides/prompt-engineering-guide

---

**Ready to collaborate?** Mention an agent (@research, @writing, @review) to begin!
