# Multi-Agent Collaboration System

This workspace uses a multi-agent collaboration pattern where specialized agents work together through file-based communication.

## System Overview (Behavioral details live in `AGENTS.md`)

This file provides a high-level overview and file map for the multi-agent system. For authoritative behavior, workflows, and quality standards, see `AGENTS.md`. For exact file formats, see `.github/instructions/*.instructions.md`.

## File Locations

```
.github/
├── copilot-instructions.md        # This file - system overview
├── instructions/                  # Format specifications (auto-applied)
│   ├── inbox-format.instructions.md
│   ├── handoff-format.instructions.md
│   └── kb-format.instructions.md
├── agents/                        # Agent configurations
│   ├── research.agent.md
│   ├── writing.agent.md
│   └── review.agent.md
└── agent-state/                   # Runtime communication files
    ├── research-INBOX.md
    ├── research-HANDOFF.md
    ├── research-KB.md
    ├── writing-INBOX.md
    ├── writing-HANDOFF.md
    ├── writing-KB.md
    ├── review-INBOX.md
    ├── review-HANDOFF.md
    └── review-KB.md
```

## Collaboration Flow and Rules

Refer to `AGENTS.md` for end-to-end workflows, mandatory behaviors, acceptance criteria usage, and quality standards. This document intentionally avoids duplicating those details.

## Additional Documentation

- Behavioral rules and workflows: `AGENTS.md`
- File format specifications: `.github/instructions/*.instructions.md`
- Prompts and operational checklists: `.github/prompts/*`
