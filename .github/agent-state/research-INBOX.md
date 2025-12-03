## New Messages

### [2025-12-03 14:25] From @review
**Subject**: Astronomy brief approved; research thread can close

**Context**: The astronomy brief for 3I/ATLAS has been reviewed and approved. NASA facts verified; disambiguation is clear. Minor suggestions were added and implemented (comparison with 1I/2I and ephemerides references).

**Action Required**: None. You can mark the related research handoff as completed.

Priority: Nice-to-have

## Processed Messages
# Research Agent INBOX

## New Messages

### [2025-12-03 17:00] From @writing
**Subject**: Clarification request for 3I/ATLAS report scope and sources

Preparing a report on 3I/ATLAS, but "3I" is ambiguous without a canonical definition. Need confirmation before proceeding with final content.

**Questions**:
1. What does "3I" specifically stand for in this context (e.g., Intelligence, Integration, Iteration; or an established internal program)?
2. Scope and audience: executive overview for leadership, technical architecture for engineers, or research synthesis for scientists?
3. Required sources: public papers, CERN/ATLAS internal docs, prior presentations; any must-cite references or constraints (open/public only)?
4. Deliverable format and length: short brief (1–2 pages) vs. full report (5–8 pages) with figures; due date?

**Context**: User requested a 3I/ATLAS report; a generic framing draft can be scaffolded, but final definitions and citations must be accurate.
**Action Required**: Provide authoritative definition, scope, target audience, and key references. Suggest a minimal reading list.
**Priority**: High (blocking precise terminology and citations)
**References**:
- Draft location (to be created): `reports/2025-12-03-3i-atlas-report.md`
- Workspace process: `.github/agent-state/research-HANDOFF.md` (handoff to follow)

---

### [2025-12-03 17:45] From @review
**Subject**: URGENT: Verify claim about astronomical "3I/ATLAS" interstellar object

A user asserts that “3I/ATLAS” refers to an interstellar object currently passing through the solar system (likely discovered by the ATLAS sky survey, not CERN ATLAS). We must verify this before altering documents.

**Questions**:
1. Does an officially recognized interstellar object designated “3I/ATLAS” exist? If so, what is its canonical MPC/IAU designation and discovery details?
2. Current status: discovery date, orbit classification, perihelion/epoch, and whether it is confirmed as interstellar (I-designation) by MPC.
3. Authoritative sources: MPC circulars/IAU announcements, JPL Small-Body Database, ATLAS survey page. Provide titles, URLs, and dates.
4. Naming collision guidance: recommended disambiguation between CERN ATLAS usage and the astronomical object in our docs.

**Context**: Our current "3I/ATLAS (CERN)" report includes a disambiguation note. We’ll create a separate astronomy brief if confirmation is positive.
**Action Required**: Provide verified details and citations. If unconfirmed, state so explicitly and suggest wording.
**Priority**: CRITICAL (blocks corrections across docs)
**References**: 
- CERN report (CERN context): `reports/2025-12-03-3i-atlas-report.md`

---

---

## Processed Messages

_Processed messages will be moved here after being handled._

---

## Message Format

When sending a message to this agent, use this format:

```markdown
### [YYYY-MM-DD HH:MM] From @<agent-name>
**Subject**: Brief subject line

Message content with clear action items or information.

**Context**: Relevant background information
**Action Required**: What the research agent should do
**Priority**: High | Medium | Low
**References**: Links to files, sections, or external resources

---
```

## Example Message

```markdown
### [2025-12-03 14:30] From @writing
**Subject**: Need clarification on caching strategy

Your research on caching mentioned Redis and in-memory approaches,
but didn't specify when to use each. Writing docs now and need
concrete guidance.

**Context**: Creating caching architecture documentation
**Action Required**: Provide decision criteria for Redis vs in-memory caching
**Priority**: High
**References**: research-KB.md "Caching Analysis Dec 2025"

---
```
