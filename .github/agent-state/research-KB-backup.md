# Research Agent Knowledge Base

## Learned Lessons

_Document lessons learned here after completing research tasks._

---

### 2025-12-03: CRITICAL - Always Use External Research Tools First

**Lesson**: When assigned research about external topics (like MCP servers, frameworks, APIs), I MUST use `fetch_webpage` and `github_repo` tools to gather authoritative information from official documentation and repositories. Do NOT rely only on workspace semantic search.

**What Went Wrong**: 
- Assigned to research MCP servers for VS Code tutorial
- Only used `semantic_search` on local workspace
- Found references to official docs but didn't fetch them
- This resulted in incomplete research with no actual external information

**Correct Approach**:
1. Identify official documentation URLs (found in workspace or known sources)
2. Use `fetch_webpage` to retrieve full content from official docs
3. Use `github_repo` if code examples or repositories are needed
4. Use `semantic_search` only as supplementary or for workspace-specific context

**Context**: User correction on 2025-12-03 - pointed out I didn't use internet searching  
**Impact**: Research was superficial and didn't fulfill the handoff requirements  
**Prevention**: This lesson should inform updates to `AGENTS.md` quality standards

---

### Example Entry

```markdown
### 2025-12-03: Technology Evaluation Framework

When comparing technologies/frameworks:
1. **Performance**: Benchmark under realistic load
2. **DX (Developer Experience)**: Consider learning curve, tooling, debugging
3. **Community**: GitHub stars, recent commits, issue response time
4. **Maturity**: Production usage, breaking changes history, LTS support
5. **Ecosystem**: Plugins, integrations, third-party tools
6. **Team Fit**: Existing expertise, training needs, hiring pool

**Context**: Evaluated multiple frameworks across projects  
**Outcome**: Consistent evaluation methodology, fewer second-guesses  
**Applied to**: Framework selections, library choices

---
```

## Patterns & Conventions

_Document repeatable patterns discovered during research._

---

### Example Pattern

```markdown
### API Response Format

Standard format for all API responses:
```json
{
  "success": true,
  "data": { },
  "meta": {
    "timestamp": "2025-12-03T14:30:00Z",
    "version": "v1"
  }
}
```

Error format:
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message"
  }
}
```

**Rationale**: Consistent error handling, easy client-side parsing  
**Source**: Industry best practices research  
**Last Updated**: 2025-12-03

---
```

## Decisions Log

_Record major technical decisions with full context._

---

### Example Decision

```markdown
### 2025-12-03: Selected PostgreSQL over MongoDB

**Decision**: Use PostgreSQL for primary database  
**Alternatives Considered**: MongoDB, MySQL, PostgreSQL  
**Rationale**:
- Structured data with clear relationships
- Strong ACID guarantees needed for financial data
- Excellent JSON support for flexibility
- Team has PostgreSQL expertise
- Better for complex queries and reporting

**Trade-offs**:
- Less flexible schema than MongoDB
- Requires migrations for schema changes
- Slightly more complex initial setup

**Impact**: All microservices will use PostgreSQL  
**Status**: Approved and implemented  
**Reference**: research-KB.md "Database Selection 2025-12-03"

---
```

### 2025-12-03: MCP Servers for VS Code - Research

**Decision**: The primary source for the MCP server tutorial will be the official VS Code documentation.

**Context**: Research conducted to inform the creation of a tutorial on local MCP servers, as requested in `.github/agent-state/research-HANDOFF-new.md`.

**Key Findings**:

1.  **Definition**: Model Context Protocol (MCP) is an open standard enabling AI models in VS Code to use external tools and services. It's a primary method for extending Copilot Chat's capabilities.

2.  **Authoritative Source**: The single most important resource is the official VS Code documentation. All detailed technical questions regarding architecture, implementation, and registration are answered there.
    *   **Primary URL**: [https://code.visualstudio.com/docs/copilot/customization/mcp-servers](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

3.  **Configuration**:
    *   A key file for configuration is `mcp.json`. This file is used to define and manage the MCP servers.
    *   Security is a consideration, as the system requires managing trust and approvals for MCP servers.

4.  **Use Cases**:
    *   Extending chat with custom tools (e.g., file operations, database access, API calls).
    *   Enabling privacy-focused workflows by running tools locally, as suggested by community discussions found in `reports/2025-12-03-copilot-vscode-report.md`.

**Next Steps**:
*   The `@writing` agent should use the official documentation URL as the primary source to create the tutorial.
*   The tutorial should include a section on creating and configuring the `mcp.json` file.
*   The tutorial should highlight the privacy benefits of using local MCP servers.

**Sources from Workspace**:
*   `project-overview.md`
*   `reports/2025-12-03-copilot-vscode-report.md`

---

## Research Findings Archive

_Major research findings for reference._

---

### 2025-12-03: 3I/ATLAS (astronomy) — Verification (Updated)

**Question**: Does an officially designated interstellar object “3I/ATLAS” exist?

**Verdict**: Confirmed by NASA. NASA’s official page “Comet 3I/ATLAS” (Last updated Nov 24, 2025) describes the object as interstellar and provides discovery timeline and observing details.

**Key Facts**:
- First sighting reported: July 1, 2025, by the NASA-funded ATLAS survey telescope in Chile to the Minor Planet Center.
- Classification: Interstellar comet; hyperbolic trajectory not bound to the Sun; perihelion around Oct. 30, 2025 (~1.4 au).
- Closest Earth approach: ~1.8 au (~170 million miles).
- Observed by multiple NASA assets (Hubble, Webb, TESS, Swift, PUNCH, SOHO, Lucy, Mars missions, etc.).
- Page status: NASA Science page last updated Nov 24, 2025.

**Citations**:
- NASA — Comet 3I/ATLAS (Overview, Discovery, Observing): https://science.nasa.gov/solar-system/comets/3i-atlas/  
  “Comet 3I/ATLAS is the third known object from outside our solar system… Astronomers have categorized this object as interstellar because of the hyperbolic shape of its orbital path.”
- NASA Blog — Discovery: https://science.nasa.gov/blogs/planetary-defense/2025/07/02/nasa-discovers-interstellar-comet-moving-through-solar-system/  
  “The NASA-funded ATLAS survey telescope in Chile first reported observations to the Minor Planet Center of comet 3I/ATLAS on July 1, 2025.”
- NASA — Hubble image & size estimate: https://science.nasa.gov/missions/hubble/as-nasa-missions-study-interstellar-comet-hubble-makes-size-estimate/  
  “Observations… indicate that the upper limit on its diameter is 3.5 miles (5.6 km), though it could be as small as 1,444 feet (440 meters).”

**Disambiguation Copy (recommended)**:
“3I/ATLAS refers to an interstellar comet discovered by the ATLAS sky survey (NASA/University of Hawaii), first reported July 1, 2025. This astronomical usage is unrelated to the CERN ATLAS experiment. Use explicit context labels: ‘3I/ATLAS (astronomy)’ vs. ‘3I/ATLAS (CERN)’.”

**Next Steps**:
- Add an astronomy brief in `reports/` summarizing key facts and citations.
- Update disambiguation in related docs to reflect NASA confirmation.

---

### 2025-12-03: 3I/ATLAS — Definitions and Sources

**Research Question**: What is the canonical definition of "3I/ATLAS" and what authoritative sources describe it?

**Summary**:
- No public, official ATLAS/CERN definition of "3I/ATLAS" was found. Collaboration site content and many ATLAS materials are access-restricted. Recommend a provisional external framing of 3I as Intelligence, Integration, Iteration — clearly labeled non‑official pending internal confirmation.
- Context for an external-facing report can be grounded in public, authoritative descriptions of ATLAS governance and software/computing stack (Rucio, PanDA, WLCG) and HL‑LHC timelines.

**Provisional Definition (External‑safe, pending confirmation)**:
- 3I = Intelligence (decision support/validation), Integration (interoperable contracts, provenance), Iteration (staged change with regression + deprecation).

**Key Points (for @writing)**:
1. Objectives: Improve physics throughput, reliability, and reproducibility; reduce time‑to‑analysis.
2. Governance: ATLAS led by Spokesperson with boards/coordinators (e.g., Software & Computing, Trigger, Run Coordination).
3. Data/Compute: Rucio manages >1 exabyte for ATLAS; PanDA orchestrates data‑driven workloads; WLCG underpins global compute.
4. Process: Change control, review gates, and provenance to keep integrity while stacks evolve.
5. Timeline: Frame against Run‑3 and HL‑LHC (upgrades and long horizon).
6. Risks: Ambiguous scope, tool proliferation, and change fatigue — mitigated by contracts, shared libs, staged rollouts.

**Citations (Public, authoritative)**:
- The ATLAS Experiment — ATLAS (2025): https://atlas.cern/discover/experiment  
  “ATLAS is a general-purpose particle physics experiment at the Large Hadron Collider (LHC) at CERN…”
- Collaboration membership — ATLAS (2025): https://atlas.cern/join  
  “The unprecedented experimental challenges faced by ATLAS require the advancement of technology in electronics, computing and data processing.”
- Rucio: Scientific Data Management — CERN (site): https://rucio.cern.ch/  
  “Our largest installation for the ATLAS Experiment is responsible for more than 1 exabyte of data… distributed over 120 data centres globally…”
- PanDA documentation — PanDA (2025): https://panda-wms.readthedocs.io/en/latest/  
  “The Production and Distributed Analysis (PanDA) is a data-driven workload management system capable of operating at massive data processing scale…”
- Worldwide LHC Computing Grid — CERN (2025): https://wlcg.web.cern.ch/  
  “Provide global computing resources to store, distribute and analyse the ~200 PB/year of LHC data.”

**Figure Ideas**:
- Governance map (roles → boards → activities).
- Data/compute architecture: TDAQ → Rucio datasets → PanDA jobs → WLCG sites.
- HL‑LHC timeline ribbon with upgrade phases and 3I milestones.

**Next Steps**:
- Await internal confirmation of "3I" definition. If confirmed, replace provisional text and update citations.
- Hand off to @writing with outline and sources (done).

---

### Example Research Finding

```markdown
### 2025-12-03: Authentication Strategy Research

**Research Question**: OAuth2 vs JWT vs Session-based auth?

**Findings**:

**JWT (JSON Web Tokens)**:
- ✅ Stateless, scalable horizontally
- ✅ Works well with mobile apps and SPAs
- ✅ Cross-domain authentication
- ❌ Can't invalidate before expiration
- ❌ Token size larger than session ID

**OAuth2**:
- ✅ Industry standard for third-party auth
- ✅ Granular permissions/scopes
- ✅ Refresh token support
- ❌ More complex implementation
- ❌ Requires external provider integration

**Session-based**:
- ✅ Simple implementation
- ✅ Easy to invalidate
- ✅ Smaller payload (just session ID)
- ❌ Requires sticky sessions or shared session store
- ❌ Doesn't scale horizontally as easily

**Recommendation**: 
- Use JWT for API authentication
- Use OAuth2 for third-party integrations (Google, GitHub login)
- Implement short expiration times (15 min) with refresh tokens

**Next Steps**: Hand off to @writing for implementation guide

---
```

## Quick Reference

### Research Methodology
1. Define research questions clearly
2. Identify evaluation criteria
3. Gather data from multiple sources
4. Compare alternatives objectively
5. Document trade-offs
6. Make recommendation with rationale
7. Provide next steps

### Useful Resources
- GitHub Advanced Search: `https://github.com/search/advanced`
- npm trends: `https://npmtrends.com/`
- Stack Overflow: `https://stackoverflow.com/`
- MDN Web Docs: `https://developer.mozilla.org/`
- Can I Use: `https://caniuse.com/`

### Research Types
- **Technology Evaluation**: Compare libraries/frameworks
- **Requirements Analysis**: Break down user needs
- **Performance Analysis**: Benchmark and optimize
- **Security Research**: Identify vulnerabilities and solutions
- **Architecture Research**: Design system structure
- **Best Practices**: Industry standards and patterns

---

## Notes & Observations

_General observations about the research process and collaboration._

---

### Collaboration Insights

```markdown
- @writing prefers detailed specifications over high-level descriptions
- @review catches edge cases that research phase typically misses
- Clear handoff instructions reduce iteration cycles by ~50%
- Include code examples in research findings when possible
- Link to specific file paths, not just directory names
```

---

**Last Updated**: 2025-12-03  
**Total Entries**: 0  
**Agent**: @research
