# Using GitHub Copilot with VS Code (2025-12-03)

This report synthesizes official Visual Studio Code documentation and recent community feedback (last 2 weeks) to provide a practical, actionable overview of using GitHub Copilot in VS Code.

## Executive Summary
- Copilot in VS Code combines inline suggestions, natural language chat, autonomous "Agent" workflows, and smart actions to accelerate development.
- Customization is powerful: use instructions, prompt files, custom agents, MCP tools, and model selection to fit team workflows.
- Recent community feedback highlights: occasional entitlement/model picker issues, interest in privacy/offline/local setups via MCP/local models, governance needs (per-repo disable, shared assets), and some delegation limitations.

## Core Capabilities
- Inline suggestions: context-aware completions and "next edit" suggestions as you type.
- Chat and Inline Chat: natural language Q&A, code edits, test generation, debugging assistance.
- Agents (autonomous coding): plan and execute multi-step tasks using tools and the terminal; supports handoffs and tool sets.
- Smart actions: code review, tests, commit messages, PR descriptions, semantic search.
- Shortcuts: Chat `Ctrl+Alt+I`, Inline Chat `Ctrl+I`, slash commands `/…`, context via `#…`.

## Setup & Requirements
- Enable Copilot; sign in and confirm plan (Free plan available with limits).
- Verify model availability in the model picker; update extensions if empty.
- Customization files and locations:
  - `.github/copilot-instructions.md` — workspace-wide guidance.
  - `.github/instructions/*.instructions.md` — conditional instructions using `applyTo` globs.
  - `.github/prompts/*.prompt.md` — reusable prompts invoked by users with `/`.
  - `.github/agents/*.agent.md` — specialized agents with tools, models, and handoffs.
  - MCP servers via Extensions (registry) or `mcp.json`; manage trust and approvals.

## Customization
- Custom Instructions: encode coding conventions, review rules, commit/PR formats; refine with `applyTo` globs.
- Prompt Files: reusable `/commands` with optional agent/tools/model; standardize repeatable workflows.
- Custom Agents: role-specific personas with curated tools, models, and handoffs for guided flows.
- Language Models: pick speed vs reasoning; BYO model key for chat (with caveats below).
- MCP & Tools: extend with external services; configure trust and approvals; add MCP tools/resources/prompts.

## Recent User Experiences (2025‑11‑19 → 2025‑12‑03)
- Model picker empty / login/403 issues (Negative/Mixed):
  - r/vscode: Model picker shows no models; likely entitlement/network/extension cache. https://www.reddit.com/r/vscode/comments/1pc4mu9 (2025‑12‑02)
  - GitHub Discussions #180505: "Failed to fetch models from CAPI 403" — re-auth, update, clear cache, proxy/firewall checks. https://github.com/orgs/community/discussions/180505 (2025‑11‑26)
  - GitHub Discussions #180895: Login flow fails — clean re-auth + reinstall; verify subscription. https://github.com/orgs/community/discussions/180895 (2025‑12‑02)
- Delegation and prompt file boundaries (Mixed):
  - r/vscode: Prompt files aren’t always inherited during delegation — paste critical constraints inline or attach explicitly. https://www.reddit.com/r/vscode/comments/1p98c1b (2025‑11‑29)
  - GitHub Discussions #180818: Cannot customize branch names via delegation — create/rename branches manually, then instruct the agent. https://github.com/orgs/community/discussions/180818 (2025‑12‑01)
- Privacy/offline/local setups (Positive/Mixed):
  - r/vscode: Copilot operates server-side; local LLMs possible in Insiders with trade-offs. https://www.reddit.com/r/vscode/comments/1p53ulo (2025‑11‑24)
  - r/vscode: Multi-agent presets with local memory + MCP servers for privacy-first workflows. https://www.reddit.com/r/vscode/comments/1p4m2l6 (2025‑11‑23)
- Enterprise governance & sharing (Positive/Neutral):
  - r/vscode: “Agent Hub” centralizes instructions/tools/templates for teams. https://www.reddit.com/r/vscode/comments/1p58tfe (2025‑11‑24)
  - GitHub Discussions #180848: Disable Copilot per-repo via repo settings. https://github.com/orgs/community/discussions/180848 (2025‑12‑01)
  - GitHub Discussions #180725: Request to exclude files/paths from Copilot context. https://github.com/orgs/community/discussions/180725 (2025‑11‑30)
- Productivity tips:
  - r/programming: Copilot CLI complements IDE chat for repeatable terminal flows; be precise. https://www.reddit.com/r/programming/comments/1p6d41o/github_copilot_cli_experience/ (2025‑11‑25)

## Themes (counts)
- Auth/entitlement/network friction: 3 — re-auth, extension hygiene, proxy/firewall allowances.
- Privacy/offline/local setups: 3 — Insiders local LLMs, MCP resources, exclude-path asks.
- Delegation limits and clarity: 2 — prompt inheritance; branch naming control gap.
- Governance/asset sharing: 3 — central hubs, per-repo disable, user-level instructions.
- CLI and workflow productivity: 1 — terminal workflows with Copilot CLI.

## Best Practices
- Prompts & Context
  - Be specific; use `#file`, `#codebase`, editor selections; iterate in small steps.
  - Keep critical constraints in the live delegated prompt; attach files explicitly.
- Customization Hygiene
  - Start with `.github/copilot-instructions.md`; add focused `*.instructions.md` per language/framework.
  - Use prompt files for repeatable flows; reference instructions rather than duplicating.
  - Create custom agents with minimal necessary tools; design clear handoffs.
- Reliability/Ops
  - Re-auth + reinstall + clear extension/auth storage to fix model/auth issues.
  - Ensure proxy/firewall permits Copilot endpoints; confirm entitlements.
  - Limit active tools to avoid the 128-tools cap; use tool sets.
- Privacy/Governance
  - Use repo-level disable for sensitive code; prefer local tools/MCP when needed.
  - Document data handling, model usage, and tool trust; review MCP publishers/configs.

## Actionable Recommendations
- Standardize: Keep `.github/copilot-instructions.md` concise; add language/framework `*.instructions.md`.
- Reusable flows: Promote `/start-session`, `/handoff-to-writing`, `/handoff-to-review`, `/update-kb`.
- Agents: Maintain @research, @writing, @review with correct tool scopes and handoffs.
- MCP: Pilot a small set (e.g., GitHub, filesystem); define trust and approval policies.
- Models: Use fast models for edits; higher-reasoning for planning/reviews; consider Auto where allowed.
- Governance: Publish a re-auth/runbook; define per-repo disable guidance.
- Delegation: Paste non-negotiables into delegated prompts; attach files explicitly.

## How to Use in This Workspace
- Prompts: Run reusable prompts from `.github/prompts/` with `/` in chat:
  - `/start-session` – session checklist (INBOX, HANDOFF, KB)
  - `/handoff-to-writing` – guide to hand off research to writing
  - `/handoff-to-review` – guide to hand off implementation to review
  - `/send-inbox-message` – format for inter-agent messages
  - `/update-kb` – template for documenting lessons learned
- Agents: Use our custom agents in `.github/agents/` (`@research`, `@writing`, `@review`) and follow handoff buttons to move work between them.
- Instructions: Workspace guidance lives in `.github/copilot-instructions.md` and format specs in `.github/instructions/*.instructions.md` (INBOX, HANDOFF, KB).
- Communication files: Check `.github/agent-state/<agent>-INBOX.md`, `-HANDOFF.md`, and `-KB.md` to track work and knowledge.
- Docs: `README.md`, `docs/QUICK-START.md`, and `docs/WORKFLOWS.md` explain flows and examples.

## Quick Tips
- Shortcuts: Chat `Ctrl+Alt+I`, Inline Chat `Ctrl+I`, `/` commands.
- Context: Use `#codebase` to auto-find relevant files; drag/drop files/folders into Chat.
- Edits: Prefer small, verifiable steps; approve tool/terminal calls consciously.
- Testing: Use `/tests`, `/fixTestFailure` and Code Review to tighten loops.

## Sources (Official)
- Overview: https://code.visualstudio.com/docs/copilot/overview
- Features Cheatsheet: https://code.visualstudio.com/docs/copilot/reference/copilot-vscode-features
- Customization Overview: https://code.visualstudio.com/docs/copilot/customization/overview
- Custom Instructions: https://code.visualstudio.com/docs/copilot/customization/custom-instructions
- Prompt Files: https://code.visualstudio.com/docs/copilot/customization/prompt-files
- Custom Agents: https://code.visualstudio.com/docs/copilot/customization/custom-agents
- MCP Servers/Tools: https://code.visualstudio.com/docs/copilot/customization/mcp-servers
- Language Models: https://code.visualstudio.com/docs/copilot/customization/language-models
- Prompt Engineering Guide: https://code.visualstudio.com/docs/copilot/guides/prompt-engineering-guide
- Context Engineering Guide: https://code.visualstudio.com/docs/copilot/guides/context-engineering-guide

## Sources (Community, last 2 weeks)
- Model picker empty (r/vscode): https://www.reddit.com/r/vscode/comments/1pc4mu9 (2025‑12‑02)
- Prompt files & delegation (r/vscode): https://www.reddit.com/r/vscode/comments/1p98c1b (2025‑11‑29)
- Agent Hub extension (r/vscode): https://www.reddit.com/r/vscode/comments/1p58tfe (2025‑11‑24)
- Local vs server-side (r/vscode): https://www.reddit.com/r/vscode/comments/1p53ulo (2025‑11‑24)
- Local memory + MCP (r/vscode): https://www.reddit.com/r/vscode/comments/1p4m2l6 (2025‑11‑23)
- 403 CAPI models fetch (GH Discussions #180505): https://github.com/orgs/community/discussions/180505 (2025‑11‑26)
- Login failures (GH Discussions #180895): https://github.com/orgs/community/discussions/180895 (2025‑12‑02)
- Global instructions (GH Discussions #180523): https://github.com/orgs/community/discussions/180523 (2025‑11‑27)
- Disable per-repo (GH Discussions #180848): https://github.com/orgs/community/discussions/180848 (2025‑12‑01)
- Exclude paths feature request (GH Discussions #180725): https://github.com/orgs/community/discussions/180725 (2025‑11‑30)
- Branch naming in delegation (GH Discussions #180818): https://github.com/orgs/community/discussions/180818 (2025‑12‑01)
- Copilot CLI experience (r/programming): https://www.reddit.com/r/programming/comments/1p6d41o/github_copilot_cli_experience/ (2025‑11‑25)

---

Prepared by @research. For editing and publication, see the handoff to @writing.

---

Summary for README (optional)
- Copilot in VS Code accelerates development with inline suggestions, chat, and autonomous agents.
- Customize with instructions, prompt files, custom agents, MCP tools, and model selection.
- Our workspace adds file-based handoffs (INBOX/HANDOFF/KB) and reusable `/` prompts to standardize workflows.
- See the report for best practices, recent community insights, and actionable recommendations.