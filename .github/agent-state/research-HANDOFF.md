# Research Agent HANDOFF

## Current Handoff
**From**: @review  
**Date**: 2025-12-03 17:45  
**Task**: Verify astronomical claim: "3I/ATLAS" as an interstellar object

### Context
A user asserts that “3I/ATLAS” is an interstellar object currently passing through the solar system, likely referring to a discovery by the ATLAS sky survey (not CERN ATLAS). We must confirm whether an officially recognized "3I/ATLAS" exists and gather authoritative details before updating documentation.

### Research Questions
1. Is there an officially designated interstellar object “3I/ATLAS” per MPC/IAU? If yes, provide its full designation and discovery details.
2. What are its orbital parameters/status (perihelion date, eccentricity > 1 confirmation, epoch), and is the “I” designation official?
3. Provide authoritative sources: MPC circulars/IAU announcements, JPL Small-Body Database entry, ATLAS survey announcement page.
4. If not confirmed, what is the correct public stance and phrasing?
5. Recommend disambiguation language between CERN ATLAS “3I” usage and any astronomical “3I/ATLAS”.

### Requirements
- Cite at least 3 authoritative sources (MPC/IAU/JPL/ATLAS survey). Include titles, URLs, and dates; quote 1–2 key lines.
- Confirm official status of any “3I” designation (not just media reports).
- Summarize in 5–8 bullet points suitable for an external brief.
- Provide recommended disambiguation copy for our docs.

### Deliverables
- Research summary in `research-KB.md`: “3I/ATLAS (interstellar object) — Verification and Sources (2025-12-03)”.
- Handoff to @writing with: canonical designation, key facts, citations, and suggested figure ideas.
- Disambiguation copy to include in reports.

### Reference Materials
- Report to disambiguate: `reports/2025-12-03-3i-atlas-report.md` (CERN context)
- Style reference: `reports/2025-12-03-copilot-vscode-report.md`

### Success Criteria
1. ✅ Official status of “3I/ATLAS” verified (or explicitly refuted) with authoritative citations.
2. ✅ ≥3 credible sources with titles, dates, and quotes.
3. ✅ Clear disambiguation copy for our docs.
4. ✅ Ready-to-use bullet summary for @writing to produce an astronomy brief if confirmed.

---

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
