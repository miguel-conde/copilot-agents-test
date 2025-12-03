# Instructions Plan: Fully Eliminate Overlaps Across Agent Documentation

**Goal**: Establish a single, durable authority model and eradicate all duplicated behavioral/workflow instructions across `AGENTS.md`, `.github`, and agent files, in full compliance with `project-overview.md`.

---

## 1. Authority Model (Non-negotiable)

### Single Source of Truth Assignments
- **Behavioral rules, workflows, protocols, quality standards**: `AGENTS.md` exclusively
- **File format specifications**: `.github/instructions/*.instructions.md` exclusively
- **Operational checklists and how-to prompts**: `.github/prompts/*` exclusively
- **Role-specific guidance**: `.github/agents/*.agent.md` exclusively (must defer to `AGENTS.md` for behavior)

### Zero-Tolerance Policy
- No behavioral/workflow content outside `AGENTS.md`
- No format specs outside `.github/instructions/*.instructions.md`
- No duplicate guidance across any files

---

## 2. Required Refactors by File Category

### 2.1 `AGENTS.md`
**Current State**: ✅ Correct - has Scope & Authority preface  
**Required Actions**:
- Keep Scope & Authority preface declaring exclusive ownership
- Retain all: collaboration protocol, communication standards, mandatory behaviors, quality standards
- Reference `.github/instructions/*.instructions.md` and `.github/prompts/*` without embedding format details
- **No changes needed**

### 2.2 `.github/copilot-instructions.md`
**Current State**: ✅ Correct - trimmed to overview + file map  
**Required Actions**:
- Keep system overview and file location map only
- Maintain clear links to `AGENTS.md` for behavior/workflows
- Maintain clear links to `.github/instructions/*.instructions.md` for formats
- **No changes needed**

### 2.3 `.github/instructions/*.instructions.md`
**Current State**: ✅ Has authority notes  
**Required Actions**:
- Verify each file starts with "Format Authority" note
- Confirm content limited to: purpose, structure, required sections, examples, formatting best practices
- Remove any remaining behavioral or workflow guidance (if found)
- Files to check: `inbox-format.instructions.md`, `handoff-format.instructions.md`, `kb-format.instructions.md`

### 2.4 `.github/prompts/*.prompt.md`
**Current State**: ✅ Has authority notes  
**Required Actions**:
- Verify each prompt begins with "Authority note" deferring to `AGENTS.md` and instructions
- Confirm prompts contain only operational steps for users
- Remove any restated rules/protocols (if found)
- Files to check: `start-session.prompt.md`, `handoff-to-review.prompt.md`, `handoff-to-writing.prompt.md`, `send-inbox-message.prompt.md`, `update-kb.prompt.md`

### 2.5 `.github/agents/*.agent.md` ⚠️ **MAJOR WORK REQUIRED**
**Current State**: ⚠️ Contains duplicated behavioral/workflow content  
**Required Actions**:

#### For ALL agent files (`research.agent.md`, `writing.agent.md`, `review.agent.md`):

**A. Standardize Top Sections** (already partially done, needs verification):
```markdown
## Scope & Authority
- Behavioral rules and workflows: see `AGENTS.md` (single source of truth)
- File formats: `.github/instructions/*.instructions.md`
- This file: role-specific guidance and quick references only

## Reference Files
- INBOX: `.github/agent-state/<agent>-INBOX.md`
- HANDOFF: `.github/agent-state/<agent>-HANDOFF.md`
- KB: `.github/agent-state/<agent>-KB.md`

## Handoff Targets
- To `@<target>`: <purpose>

## File Operations
- Read: `search/readFile`
- Edit: `edit/editFiles`
- Create: `edit/createFile`
- Search: `search/textSearch`, `search/fileSearch`, `search/codebase`
- Other: [role-specific tools]
```

**B. Remove ALL Duplicated Behavioral Content**:
Search and eliminate these phrases/sections from agent files:
- "Check INBOX at session start" / "Check your INBOX at the start of EVERY session"
- "Only ONE active handoff at a time"
- "Check ALL acceptance criteria"
- "Move processed messages to ## Processed Messages"
- Session initialization workflows (belongs in `AGENTS.md`)
- Acceptance criteria rules (belongs in `AGENTS.md`)
- Communication protocol details (belongs in `AGENTS.md`)
- File format requirements (belongs in `.github/instructions/*.instructions.md`)

Replace with single pointer: "For collaboration protocol and session workflows, see `AGENTS.md`."

**C. Normalize Tool Names**:
Current tool identifiers in frontmatter and text must use namespaced format:
- ✅ Correct: `search/readFile`, `search/textSearch`, `search/fileSearch`, `search/codebase`
- ✅ Correct: `edit/editFiles`, `edit/createFile`
- ✅ Correct: `usages`, `problems`, `runTests` (standalone, no prefix)
- ❌ Wrong: `readFile`, `textSearch`, `fileSearch` (missing namespace)
- ❌ Wrong: `editFiles`, `createFile` (missing namespace)

Role-specific tools:
- Research: `fetch`, `githubRepo`, `runSubagent`
- Review: `problems`, `runTests`

**D. Keep ONLY Role-Specific Content**:
- Core responsibilities unique to this role
- Focus areas and specializations
- Role-specific best practices
- Quick reference material
- Templates and examples specific to role

**E. Remove Prompt Invocation References**:
- Prompts are for users to invoke in Chat, not agents
- No text suggesting agents "run" or "use" prompts
- OK to reference prompts as "available resources for users"

### 2.6 `.github/agent-state/*`
**Current State**: ✅ Correct - operational files only  
**Required Actions**:
- Verify no instructional content in INBOX/HANDOFF/KB files
- Confirm headings match instruction specs
- **No changes needed**

---

## 3. Validation & Enforcement

### 3.1 Automated Duplication Checks

**Search Pattern 1**: Duplicated behavioral phrases in agent files  
Execute grep searches for:
```bash
grep -r "Check INBOX at session start" .github/agents/
grep -r "Only one active handoff" .github/agents/
grep -r "Check ALL acceptance criteria" .github/agents/
grep -r "Move processed messages" .github/agents/
grep -r "acceptance criteria" .github/agents/  # broad check
```
If found → replace with pointer to `AGENTS.md`

**Search Pattern 2**: Tool naming consistency
```bash
grep -r "readFile\|textSearch\|fileSearch\|editFiles\|createFile" .github/agents/
```
If found without `search/` or `edit/` prefix → add namespace

**Search Pattern 3**: Verify all links resolve
- `.github/agent-state/<agent>-INBOX.md`
- `.github/agent-state/<agent>-HANDOFF.md`
- `.github/agent-state/<agent>-KB.md`
- `.github/instructions/*.instructions.md`
- `.github/prompts/*.prompt.md`
- `AGENTS.md`

### 3.2 Governance Rules

**For Future Contributions**:
- ✅ New behavioral/workflow guidance → add to `AGENTS.md` only
- ✅ New format changes → add to corresponding `.github/instructions/*.instructions.md` only
- ✅ New operational prompts → include authority notes, avoid behavioral restatements
- ✅ PR review checklist must include "no duplication across categories" verification

**Monthly Hygiene**:
- Run duplication scan across all files
- Validate all internal links
- Check tool naming consistency

---

## 4. Migration Steps (Execution Order)

### Phase 1: Audit (Deep Analysis)
1. Read each `.github/agents/*.agent.md` file completely
2. Identify all duplicated behavioral/workflow sections
3. Identify all non-namespaced tool references
4. Document exact line numbers and sections to remove/replace

### Phase 2: Agent File Surgery
1. For each agent file:
   - Remove duplicated behavioral content (session init, acceptance criteria, communication protocol)
   - Replace with single pointer to `AGENTS.md`
   - Normalize all tool names to namespaced format
   - Verify standardized blocks (Scope & Authority, Reference Files, Handoff Targets, File Operations)
   - Keep only role-specific responsibilities and guidance

### Phase 3: Validation
1. Run grep searches for duplicated phrases
2. Verify tool naming consistency
3. Validate all file paths and links
4. Check instructions and prompts files for any remaining overlaps

### Phase 4: Commit
1. Stage all modified files
2. Commit with message: "Complete overlap elimination: restrict agent files to role-specific guidance only"

---

## 5. Acceptance Criteria (Must All Pass)

- [ ] `AGENTS.md` is the exclusive source of behavioral/workflow rules
- [ ] `.github/instructions/*.instructions.md` contain format specs only with authority notes
- [ ] `.github/prompts/*` contain operational steps with authority notes, no behavior duplication
- [ ] `.github/agents/*.agent.md` contain role-specific guidance only, with standardized blocks
- [ ] All agent files use correct namespaced tool identifiers
- [ ] All INBOX/HANDOFF/KB paths are correct and referenced consistently
- [ ] Repo-wide grep finds ZERO duplicated behavioral phrases in agent files
- [ ] No agent file contains session init workflows (belongs in `AGENTS.md`)
- [ ] No agent file contains acceptance criteria rules (belongs in `AGENTS.md`)
- [ ] No agent file contains communication protocol details (belongs in `AGENTS.md`)
- [ ] No agent file contains format specifications (belongs in `.github/instructions/*.instructions.md`)

---

## 6. Maintenance Policy

### Ongoing Enforcement
- Any PR that adds behavior/workflows to non-authoritative files will be rejected
- Monthly hygiene: run duplication scan and link validation
- Keep prompts minimal and task-focused; expand only within operational scope
- Zero tolerance for duplicate guidance across files

### Review Checklist Template
For all documentation PRs:
```markdown
- [ ] No behavioral content outside AGENTS.md
- [ ] No format specs outside .github/instructions/*.instructions.md
- [ ] Agent files contain only role-specific guidance
- [ ] All tool names use correct namespaced format
- [ ] All links and paths resolve correctly
- [ ] No duplicated phrases across files
```

---

## 7. Quick Reference: What Goes Where

| Content Type | Authoritative Location | Never Goes In |
|--------------|----------------------|---------------|
| Behavioral rules, workflows, protocols | `AGENTS.md` | Agent files, prompts, instructions |
| File format specifications | `.github/instructions/*.instructions.md` | AGENTS.md, agent files, prompts |
| Operational checklists, how-to steps | `.github/prompts/*` | AGENTS.md, agent files, instructions |
| Role-specific responsibilities, focus areas | `.github/agents/*.agent.md` | AGENTS.md, prompts, instructions |
| Session data (INBOX/HANDOFF/KB content) | `.github/agent-state/*` | All instruction files |

---

**End of Plan**
