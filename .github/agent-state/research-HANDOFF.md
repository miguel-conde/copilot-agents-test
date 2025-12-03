# Research Agent HANDOFF

## Current Handoff

_No active handoff. Check INBOX for new tasks or wait for assignment._

## Handoff Template

When handing off work TO the Research agent, use this format:

```markdown
## Current Handoff

**From**: @<agent-name>  
**Date**: YYYY-MM-DD HH:MM  
**Task**: Brief task description

### Context
Background information and why this research is needed.

### Research Questions
1. Specific question or area to investigate
2. Another question or requirement
3. Decision that needs research backing

### Requirements
- What the research should cover
- What format the findings should take
- Any constraints or priorities

### Deliverables
- Expected research output
- Where to document findings
- Who to hand off to next

### Reference Materials
- Existing relevant files
- External resources to consider
- Previous related research

### Success Criteria
How to know the research is complete and sufficient.

---
```

## Completed Handoffs

### 2025-12-03 — Research creating local and custom MCP servers
**From**: @writing
**Completed**: 2025-12-03 16:15
**Outcome**: Research completed and documented in `research-KB.md` under "Local MCP Server Creation and Usage". Provided a comprehensive overview of MCP architecture, a runnable Python example for a server and custom tool, VS Code integration steps, and clarification on `mcp.json`. Handoff to @writing created to generate the final report.

### 2025-12-03 — Define and source "3I/ATLAS" (CERN context)

**From**: @writing  
**Completed**: 2025-12-03 17:30  
**Outcome**: Provisional definition established (no public canonical definition found). Public authoritative citations gathered (ATLAS overview, Rucio, PanDA, WLCG). Handoff to @writing completed and report produced.

---

## Example Handoff

```markdown
## Current Handoff

**From**: @writing  
**Date**: 2025-12-03 15:00  
**Task**: Research state management libraries for React application

### Context
Building a new React dashboard application. Need to choose between
Redux, Zustand, Jotai, and Context API. Team has Redux experience
but open to simpler alternatives.

### Research Questions
1. Performance comparison for medium-sized apps (50+ components)
2. Learning curve and developer experience
3. TypeScript support quality
4. Bundle size impact
5. Team adoption difficulty given Redux background

### Requirements
- Compare 4 options: Redux Toolkit, Zustand, Jotai, Context API
- Include code examples for common patterns
- Consider our team's Redux background
- Focus on TypeScript usage

### Deliverables
- Research findings documented in research-KB.md
- Clear recommendation with rationale
- Hand off to @writing to create architecture doc

### Reference Materials
- Current React version: 18.2
- TypeScript: 5.x
- Team experience doc: `docs/team/tech-stack.md`

### Success Criteria
- All 4 libraries compared across 5 criteria
- Clear recommendation with trade-offs explained
- Code examples for recommended approach
```
