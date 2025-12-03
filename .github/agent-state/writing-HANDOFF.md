# Writing Agent HANDOFF

## Current Handoff

**From**: @research  
**Date**: 2025-12-03 17:25  
**Task**: Finalize and publish 3I/ATLAS report (provisional framing)

### Context
@research investigated "3I/ATLAS" and found no public, official ATLAS/CERN definition. A provisional external framing (Intelligence, Integration, Iteration) was used, grounded in authoritative public sources about ATLAS governance and software/computing (Rucio, PanDA, WLCG) and HL‑LHC timelines.

### Requirements
1. Edit `reports/2025-12-03-3i-atlas-report.md` for clarity, neutrality, and concision; keep the provisional-disclaimer intact.
2. Ensure all citations are formatted consistently with brief supporting quotes (already included); validate links resolve.
3. Add a short “How this applies operationally” subsection tying pillars to 2–3 concrete ATLAS activities (e.g., provenance hardening with Rucio, workload efficiency via PanDA, staged upgrades for HL‑LHC).
4. Add a small figures section callout with suggested diagrams (keep text-only; no images needed).
5. Prepare a 3–5 line summary suitable for `README.md` or release notes.

### Deliverables
- Updated `reports/2025-12-03-3i-atlas-report.md` ready for sharing.
- Optional summary snippet for `README.md`.

### Reference Materials
- Research summary: `.github/agent-state/research-KB.md` → “3I/ATLAS — Definitions and Sources (2025-12-03)”
- Current draft: `reports/2025-12-03-3i-atlas-report.md`
- Prior style reference: `reports/2025-12-03-copilot-vscode-report.md`

### Acceptance Criteria
- [x] Provisional definition disclaimer retained and clearly visible.
- [x] Links validate and quotes correspond to sources.
- [x] Operational applicability subsection added (2–3 concrete examples).
- [x] Figures callout present (no images required).
- [x] Summary snippet provided (3–5 lines).

### Next Steps
After completion, hand off to @review focusing on:
1) Accuracy of the provisional framing and neutrality of tone
2) Link/quote verification
3) Clarity for external audiences

## Handoff Template

When handing off work TO the Writing agent, use this format:

```markdown
## Current Handoff

**From**: @<agent-name>  
**Date**: YYYY-MM-DD HH:MM  
**Task**: Brief task description

### Context
Background information about what needs to be created and why.

### Requirements
1. Specific deliverable with details
2. Another deliverable
3. Standards or conventions to follow

### Deliverables
- Exact file paths for what should be created/modified
- Expected format and structure
- Any templates to use

### Reference Materials
- Research findings location (e.g., research-KB.md section)
- Existing files to reference for patterns
- External documentation if relevant
- Templates or examples to follow

### Acceptance Criteria
How to know the work is complete and meets requirements:
1. Specific criterion
2. Another criterion
3. Quality standards

### Next Steps
After completion, hand off to @review (or other agent) with
specific validation requirements.

---
```

## Completed Handoffs

### 2025-12-03 — Polish and publish Copilot+VS Code report (Completed)

**From**: @research  
**Completed**: 2025-12-03 16:30  
**Task**: Polish and prepare publication of the Copilot+VS Code report

### Context
Research was completed on using GitHub Copilot with VS Code, combining official documentation and community experiences from the last two weeks. The draft report was in the workspace.

### Deliverable
- Updated report at `reports/2025-12-03-copilot-vscode-report.md` (edited and ready to share), including a "How to Use in This Workspace" section and an optional README summary.

### Acceptance Criteria
- [x] Report reads clearly, is well-structured, and free of grammatical issues.
- [x] All links validated; broken links corrected or annotated.
- [x] "How to use this in our workspace" section added with correct file references.
- [x] Sources and dates preserved; formatting consistent with repository docs.
- [x] Handoff to @review created with specific review focus areas (accuracy, links, clarity).

**Status**: Completed, handed off to @review, and approved.

---

## Example Handoff

```markdown
## Current Handoff

**From**: @research  
**Date**: 2025-12-03 14:30  
**Task**: Create API documentation for user service endpoints

### Context
Research completed on user service REST API. All endpoints follow
RESTful conventions. Need comprehensive documentation for external
developers to integrate with our API.

### Requirements
1. Document all 8 user service endpoints
2. Include request/response schemas with types
3. Add authentication requirements for each endpoint
4. Provide cURL examples for common use cases
5. Document error codes and meanings
6. Follow OpenAPI 3.0 format

### Deliverables
- `docs/api/user-service.md` (main documentation)
- `docs/api/schemas/user.json` (JSON schemas)
- Update `docs/api/README.md` with link to new docs

### Reference Materials
- Endpoint implementation: `src/api/user/`
- research-KB.md: "User Service API Analysis 2025-12-03"
- Existing API docs for pattern: `docs/api/product-service.md`
- Template: `docs/templates/api-endpoint-template.md`
- OpenAPI spec: `api/openapi.yaml`

### Acceptance Criteria
1. ✅ All 8 endpoints documented with full schemas
2. ✅ Each endpoint has 1-2 cURL examples
3. ✅ Authentication requirements clearly stated
4. ✅ Error codes table included
5. ✅ Follows existing API documentation style
6. ✅ All code examples are valid and runnable
7. ✅ Links to related documentation work

### Next Steps
After completion, hand off to @review for:
- Technical accuracy validation
- Example testing
- Documentation clarity check

Include in handoff: all created files and specific review focus areas.

---
```

## Multiple Handoff Example

Sometimes multiple pieces of work may be handed off:

```markdown
## Current Handoff

**From**: @research  
**Date**: 2025-12-03 09:00  
**Task**: Create authentication system documentation suite

### Context
Completed comprehensive authentication analysis. Need full
documentation suite covering JWT, OAuth2, and session-based auth.

### Requirements - Part 1: JWT Documentation
Create `docs/auth/jwt.md`:
1. JWT flow diagram (Mermaid)
2. Implementation guide
3. Security best practices
4. Code examples (TypeScript)
5. Troubleshooting section

### Requirements - Part 2: OAuth2 Documentation
Create `docs/auth/oauth2.md`:
1. OAuth2 flow diagrams for each grant type
2. Integration guide
3. Provider setup instructions (Google, GitHub)
4. Code examples
5. Common issues and solutions

### Requirements - Part 3: Comparison Guide
Create `docs/auth/comparison.md`:
1. Side-by-side feature comparison table
2. Use case recommendations
3. Migration guides between methods

### Deliverables
- `docs/auth/jwt.md`
- `docs/auth/oauth2.md`
- `docs/auth/comparison.md`
- Update `docs/auth/README.md` with structure
- Add diagrams to `docs/auth/diagrams/`

### Reference Materials
- research-KB.md: "Authentication Strategy Research 2025-12-03"
- Implementation: `src/auth/`
- Security guidelines: `docs/security/checklist.md`

### Acceptance Criteria
1. ✅ All three documents complete and interconnected
2. ✅ Diagrams are clear and accurate
3. ✅ Code examples compile and run
4. ✅ Security recommendations follow industry standards
5. ✅ Writing is clear and suitable for all skill levels
6. ✅ Cross-references between docs work correctly

### Approach Suggestion
Tackle in order: JWT → OAuth2 → Comparison
This allows building on earlier work and ensuring consistency.

### Next Steps
Hand off entire suite to @review for comprehensive validation.

---
```
