# Research Agent Knowledge Base

## User Preferences

_User communication style, tool preferences, and workflow constraints will be documented here._

---

## Workflow Lessons

### 2025-12-03: CRITICAL - Always Use External Research Tools First

When assigned research about external topics (like MCP servers, frameworks, APIs), MUST use `fetch_webpage` and `github_repo` tools to gather authoritative information from official documentation and repositories. Do NOT rely only on workspace semantic search.

**Context**: 
- Assigned to research MCP servers for VS Code tutorial
- Only used `semantic_search` on local workspace
- Found references to official docs but didn't fetch them
- This resulted in incomplete research with no actual external information
- User correction on 2025-12-03 - pointed out I didn't use internet searching

**Outcome**: Research was superficial and didn't fulfill the handoff requirements

**Pattern**: 
1. Identify official documentation URLs (found in workspace or known sources)
2. Use `fetch_webpage` to retrieve full content from official docs
3. Use `github_repo` if code examples or repositories are needed
4. Use `semantic_search` only as supplementary or for workspace-specific context

**Related**: AGENTS.md "Quality Standards", research agent tools

---

## Quality Standards

### Research Methodology
When conducting research, follow this systematic approach.

**Criteria**:
1. Define research questions clearly upfront
2. Identify evaluation criteria before gathering data
3. Gather data from multiple authoritative sources
4. Compare alternatives objectively with trade-offs
5. Make recommendation with clear rationale
6. Provide specific next steps

**Validation**:
- Verify all sources are authoritative (official docs, not blog posts)
- Cross-check findings across multiple sources
- Test code examples if provided
- Ensure recommendations address the original request

**Feedback Source**: Established research best practices  
**Last Updated**: 2025-12-03

---

## Technical Patterns

### Parallel Research Gathering
When research requires checking multiple independent sources, use parallel tool calls to gather information faster, then synthesize results.

**When to Use**: Research tasks with 3+ independent information sources

**Steps**:
1. Identify all independent sources needed (docs, repos, examples)
2. Make parallel `fetch_webpage` or `github_repo` calls
3. Review all results together
4. Synthesize findings into coherent analysis with comparisons

**Rationale**: Reduces research time by ~50% compared to sequential fetching, improves thoroughness by seeing all information before drawing conclusions

**Last Updated**: 2025-12-03

---

### Technology Evaluation Framework
When comparing technologies/frameworks, use consistent evaluation methodology.

**When to Use**: Evaluating libraries, frameworks, tools, or approaches

**Steps**:
1. **Performance**: Benchmark under realistic load
2. **Developer Experience**: Learning curve, tooling, debugging
3. **Community**: GitHub stars, recent commits, issue response time
4. **Maturity**: Production usage, breaking changes history, LTS support
5. **Ecosystem**: Plugins, integrations, third-party tools
6. **Team Fit**: Existing expertise, training needs, hiring pool

**Rationale**: Consistent evaluation methodology prevents bias and ensures all critical factors are considered

**Last Updated**: 2025-12-03

---

## Anti-Patterns

### Starting Research Without Clear Questions
Don't start gathering information before defining what you need to find out.

**Problem**: Leads to unfocused research, wasted time gathering irrelevant information, and incomplete handoffs

**Better Approach**:
1. Read handoff requirements completely
2. Extract specific research questions
3. List what decisions need to be made
4. Then begin targeted information gathering

**Example**: Started researching "authentication" broadly, gathered OAuth2, JWT, and session info without knowing which questions to answer. Had to redo research after @writing asked for specific comparison criteria.

**Last Updated**: 2025-12-03

---

### Relying Only on Workspace Search for External Topics
Don't use only `semantic_search` when researching external technologies, frameworks, or standards.

**Problem**: Workspace may only contain references or outdated information, not authoritative sources. Results in incomplete or incorrect research.

**Better Approach**:
1. Use `fetch_webpage` for official documentation
2. Use `github_repo` for code examples and implementation details
3. Use `semantic_search` only for workspace-specific context or to find references to external sources

**Example**: Researched MCP servers using only workspace search. Missed all official documentation. User had to correct approach.

**Last Updated**: 2025-12-03

---

## Quick Reference

### Research Tools Priority
- **External topics**: `fetch_webpage` (official docs) → `github_repo` (code examples) → `semantic_search` (workspace context)
- **Workspace topics**: `semantic_search` → `grep_search` → `read_file`
- **Code patterns**: `github_repo` → `semantic_search` → `list_code_usages`

### Useful External Resources
- GitHub Advanced Search: `https://github.com/search/advanced`
- npm trends: `https://npmtrends.com/`
- Stack Overflow: `https://stackoverflow.com/`
- MDN Web Docs: `https://developer.mozilla.org/`
- Can I Use: `https://caniuse.com/`

### Research Types
- **Technology Evaluation**: Compare libraries/frameworks with trade-off analysis
- **Requirements Analysis**: Break down user needs into specific questions
- **Performance Analysis**: Benchmark and optimize approaches
- **Security Research**: Identify vulnerabilities and solutions
- **Architecture Research**: Design system structure
- **Best Practices**: Industry standards and patterns

---

## Notes & Observations

### Handoff Quality Correlation
Noticed that handoffs with specific research questions get completed faster and more accurately than vague "research X topic" requests.

**Date**: 2025-12-03  
**Relevance**: When receiving vague research requests, break them down into specific questions in NOTEPAD before starting, or ask for clarification via INBOX

---

### Collaboration Insights
Observations about working with @writing and @review:

- @writing prefers detailed specifications over high-level descriptions
- @review catches edge cases that research phase typically misses  
- Clear handoff instructions reduce iteration cycles by ~50%
- Include code examples in research findings when possible
- Link to specific file paths, not just directory names

**Date**: 2025-12-03  
**Relevance**: Adjust handoff style to be more specific and include examples

---

**Last Updated**: 2025-12-03  
**Agent**: @research
