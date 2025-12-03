## Plan: Deduplicate Agent Instructions

TL;DR: Make `AGENTS.md` the single source for behavior and workflows, keep `.github/instructions/*.instructions.md` as format authorities, trim `.github/copilot-instructions.md` to an overview, and ensure each `*.agent.md` references its INBOX/HANDOFF/KB with precise paths. This removes duplication, prevents divergence, and aligns the repo with `project-overview.md`.

### Steps
1. Establish ownership in `AGENTS.md`: add “Scope & Authority” preface, link to `.github/instructions/*.instructions.md` and `.github/prompts/*`.
2. Trim `.github/copilot-instructions.md`: keep system overview + file map, replace behavior/workflow sections with links to `AGENTS.md`.
3. Normalize agents’ files: update `.github/agents/research.agent.md`, `writing.agent.md`, `review.agent.md` to include “Reference Files” (INBOX/HANDOFF/KB paths), “File Operations”, and “Handoff Targets”; replace any global rules with links to `AGENTS.md`.
4. Lock formats to instructions: ensure `.github/instructions/inbox-format.instructions.md`, `handoff-format.instructions.md`, `kb-format.instructions.md` contain format specs/examples only; add a top “Format Authority” note and link back to `AGENTS.md` for behavior.
5. De-duplicate prompts: in `.github/prompts/*`, add a short header referencing `AGENTS.md` and the relevant format file(s); remove any repeated behavior guidance from prompts.
6. Cross-check and validate: search for duplicated sections (roles, collaboration flow, acceptance criteria rules) and replace with links; verify all paths to `agent-state` files and anchors resolve.

### Further Considerations
1. Session init location: Keep detailed checklist in `prompts/start-session.prompt.md` and add a brief pointer in `AGENTS.md`? Option A: pointer only. Option B: concise checklist in `AGENTS.md` + full prompt in `prompts/`.
2. Agent specificity: Add minimal, role-specific “Focus Areas” to each `*.agent.md` while keeping all generic rules in `AGENTS.md`.
3. Link policy: Prefer relative links (e.g., `../agent-state/writing-INBOX.md`) and section anchors to reduce future drift.
