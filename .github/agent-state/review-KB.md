# Review Agent Knowledge Base

## Learned Lessons

_Document lessons learned about quality patterns and common issues._

---

### 2025-12-03: Provisional Definitions in External Docs

When an official definition is unavailable or internal-only, a clear provisional disclaimer plus authoritative adjacent sources (e.g., ATLAS overview, Rucio, PanDA, WLCG) keeps documentation useful without over-claiming.

**Pattern (Do)**:
- Place a prominent disclaimer near the top
- Ground claims in public, authoritative sources with brief quotes
- Provide practical operational examples and figure suggestions
- Add a README-summary snippet for visibility

**Anti-pattern (Avoid)**:
- Implicit or buried disclaimers
- Fabricated citations or unverifiable claims
- Overly speculative examples disconnected from cited systems

**Context**: 3I/ATLAS report review (2025-12-03)  
**Outcome**: Approved with minor non-blocking suggestions

---

### Example Entry

```markdown
### 2025-12-03: API Documentation Quality Patterns

Common issues found in API documentation:
1. **Status code mismatches**: Example response shows different code than text describes
2. **Missing required fields**: Examples omit fields that API actually requires
3. **Broken internal links**: Not updated when files are moved or renamed
4. **Inconsistent response formats**: Different endpoints use different structures
5. **Rate limiting omitted**: Especially on authentication/sensitive endpoints

**Context**: Reviewed multiple API documentation sets  
**Prevention**:
- Test all code examples against actual API
- Use link validation tools
- Maintain response format templates
- Review rate limiting on all sensitive endpoints

**Checklist Created**: Added to "API Documentation Review" section  
**Impact**: Catching these issues 80% faster

---
```

## Quality Patterns

_Patterns that indicate high-quality work._

---

### Example Pattern

```markdown
### High-Quality Documentation Indicators

**Structure**:
- Clear hierarchy with logical sections
- Table of contents for docs > 2 pages
- Consistent heading levels
- Summary/overview at the top

**Content**:
- Code examples that are complete and runnable
- Error scenarios documented, not just happy path
- Visual aids (diagrams) for complex concepts
- Cross-references to related documentation

**Technical**:
- All links work and point to correct locations
- Examples match current API/code version
- Security considerations mentioned where relevant
- Performance notes for operations that might be slow

**Accessibility**:
- Code examples have explanatory text
- Acronyms defined on first use
- Clear, simple language (not overly technical)
- Multiple ways to understand (text + diagrams + examples)

**Source**: Pattern recognition across reviews  
**Last Updated**: 2025-12-03

---
```

## Anti-Patterns

_Patterns that indicate potential quality issues._

---

### Example Anti-Pattern

```markdown
### Documentation Anti-Patterns

**Red Flags**:
- ❌ "TODO" or "FIXME" comments left in production docs
- ❌ Placeholder text like "Lorem ipsum" or "example.com"
- ❌ Broken links or 404s
- ❌ Code examples with syntax errors
- ❌ No error handling in examples
- ❌ Inconsistent formatting within same document
- ❌ Missing timestamps or version information
- ❌ Copy-pasted examples that don't match context

**Action When Found**:
- Mark as CRITICAL if affects functionality
- Mark as IMPORTANT if affects understanding
- Document in feedback with specific locations

**Context**: Observed across multiple reviews  
**Prevention**: Add to pre-submission checklist for @writing

---
```

## Review Checklists

_Comprehensive checklists for different review types._

---

### Code Review Checklist

```markdown
### Code Quality Review

**Functionality**:
- [ ] Code compiles/runs without errors
- [ ] Meets stated requirements
- [ ] Edge cases handled appropriately
- [ ] Error handling present and appropriate

**Code Quality**:
- [ ] Follows project conventions and style
- [ ] Variable/function names are descriptive
- [ ] No commented-out code left in
- [ ] No debug statements (console.log, etc.)
- [ ] Complex logic has explanatory comments
- [ ] Functions are appropriately sized

**Security**:
- [ ] Input validation present
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] Secrets not hardcoded
- [ ] Authentication/authorization appropriate
- [ ] Rate limiting on sensitive operations

**Performance**:
- [ ] No obvious performance issues
- [ ] Appropriate caching if needed
- [ ] Database queries optimized
- [ ] No N+1 query problems
- [ ] Async operations where appropriate

**Testing**:
- [ ] Tests exist and pass
- [ ] Test coverage is adequate
- [ ] Tests are meaningful, not just for coverage

**Documentation**:
- [ ] Public functions have docstrings
- [ ] Complex logic is commented
- [ ] README updated if needed

---
```

### Documentation Review Checklist

```markdown
### Documentation Quality Review

**Technical Accuracy**:
- [ ] Information is technically correct
- [ ] Code examples compile and run
- [ ] API signatures match implementation
- [ ] Version information is current

**Completeness**:
- [ ] All required sections present
- [ ] Use cases covered
- [ ] Error scenarios documented
- [ ] Edge cases mentioned
- [ ] Prerequisites listed

**Clarity**:
- [ ] Writing is clear and understandable
- [ ] Appropriate detail level for audience
- [ ] Technical terms defined
- [ ] Acronyms spelled out on first use
- [ ] Examples are realistic and helpful

**Structure**:
- [ ] Logical organization
- [ ] Consistent heading hierarchy
- [ ] Table of contents (if needed)
- [ ] Related docs linked
- [ ] Navigation is clear

**Quality**:
- [ ] Grammar and spelling correct
- [ ] Consistent formatting
- [ ] Code blocks have language specified
- [ ] Images/diagrams are clear and load
- [ ] All links work correctly

**Standards Compliance**:
- [ ] Follows project style guide
- [ ] Uses standard templates
- [ ] Consistent with other documentation
- [ ] Accessible (headers, alt text, etc.)

---
```

## Common Issues

_Frequently encountered issues and how to address them._

---

### Example Issue

```markdown
### Issue: Code Examples Don't Match Text

**Symptom**: Documentation describes one behavior, but code example shows something different.

**Common Causes**:
1. Code was updated but documentation wasn't
2. Copy-paste from different version
3. Example was simplified but text wasn't updated

**How to Catch**:
- Run every code example
- Compare example output to described behavior
- Check version compatibility

**Feedback Template**:
```
**Code/Documentation Mismatch** - [file.md, line XX]
- Description says: [what text says]
- Example shows: [what code does]
- Fix: [update text to match code | update code to match text]
Priority: CRITICAL
```

**Prevention**: Always test code examples before submitting for review

---
```

## Review Metrics

_Track review effectiveness and patterns._

---

### Example Metrics

```markdown
### Review Statistics (December 2025)

**Reviews Completed**: 12
- 5 approved on first review
- 7 required revisions

**Average Issues Found**:
- Critical: 1.2 per review
- Important: 3.5 per review  
- Nice-to-have: 2.1 per review

**Most Common Issues**:
1. Broken or incorrect links (8 instances)
2. Code example errors (6 instances)
3. Missing error handling (5 instances)
4. Inconsistent formatting (5 instances)

**Average Review Time**:
- Documentation: 30 minutes
- Code: 45 minutes
- Full features: 90 minutes

**Insights**:
- Issues found correlate with handoff clarity
- Better acceptance criteria = fewer revisions needed
- Testing code examples before handoff reduces review time 50%

---
```

## Feedback Templates

_Reusable templates for common review feedback scenarios._

---

### Quick Approval Template

```markdown
✅ APPROVED - [Item Name]

All acceptance criteria met. [Brief positive comment about quality]

**Highlights**:
- [Something done particularly well]
- [Another positive aspect]

**Status**: Ready for production/use  
**Files Reviewed**: [List key files]

[Optional: Minor suggestions for future improvements]
```

### Revision Request Template

```markdown
⚠️ REVISIONS NEEDED - [Item Name]

Reviewed and found issues that need addressing before approval.

**CRITICAL Issues** (must fix):
1. **[file.ext, line XX]**
   - Issue: [Description]
   - Fix: [Specific correction needed]
   - Example: [Show correct way if helpful]

**IMPORTANT Issues** (should fix):
1. **[file.ext, line XX]**
   - Issue: [Description]
   - Fix: [Specific correction needed]

**NICE-TO-HAVE** (optional improvements):
- [Suggestion 1]
- [Suggestion 2]

**What Looks Good**:
- [Positive feedback 1]
- [Positive feedback 2]

**Next Steps**: 
Fix critical and important issues, then ping for re-review.
Nice-to-haves can be addressed in follow-up if time-constrained.

**Estimated Time to Fix**: [XX minutes/hours]
```

---

## Quick Reference

### Review Priority Levels

**CRITICAL** - Blocks approval:
- Security vulnerabilities
- Incorrect technical information
- Broken functionality
- Data loss/corruption risks
- Legal/compliance issues

**IMPORTANT** - Should be fixed:
- Inconsistencies
- Missing error handling
- Broken links
- Poor user experience
- Style guide violations

**NICE-TO-HAVE** - Optional improvements:
- Additional examples
- Better naming
- Performance optimizations
- Enhanced formatting
- Extra documentation

### Review Time Guidelines

- **Quick scan**: 10-15 min (minor updates)
- **Documentation review**: 20-45 min
- **Code review**: 30-60 min
- **Full feature review**: 1-2 hours
- **Architecture review**: 2-4 hours

### When to Request Research Clarification

- Technical inconsistency between research and implementation
- Missing key information needed to validate work
- Conflicting information in different parts of work
- Security concern not addressed in research
- Performance consideration not evaluated

### When to Approve Quickly

- All acceptance criteria clearly met
- No security concerns
- Code examples tested and work
- Documentation clear and accurate
- Only minor style suggestions remain
- Work quality is high

---

## Notes & Observations

_Observations about review process and agent collaboration._

---

### Collaboration Insights

```markdown
- Clear acceptance criteria from @writing reduce review time significantly
- @research documentation quality directly affects review accuracy
- Quick approvals encourage quality work
- Specific feedback (file:line) reduces back-and-forth iterations
- Positive feedback alongside criticism maintains good collaboration
- Testing code examples during review catches 90% of issues
- Re-review after revisions is usually much faster
```

### Process Improvements

```markdown
**Effective**:
- Structured handoff with acceptance criteria
- File lists with descriptions
- Focus areas specified
- Reference to original research

**Less Effective**:
- Vague "please review this" requests
- No acceptance criteria provided
- Missing context about why work was done
- No indication of what testing was performed

**Recommendation**: Update handoff templates to require these elements
```

---

**Last Updated**: 2025-12-03  
**Total Reviews**: 0  
**Agent**: @review
