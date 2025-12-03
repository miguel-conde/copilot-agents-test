# Writing Agent Knowledge Base

## Learned Lessons

_Document lessons learned here after completing writing/implementation tasks._

---

### Example Entry

```markdown
### 2025-12-03: API Documentation Structure

Best structure for API endpoint documentation:
1. **Brief description** (1-2 sentences)
2. **Authentication** requirements
3. **Request details** (method, path, params, body)
4. **Response format** (success cases with schemas)
5. **Error cases** (all possible error codes)
6. **Examples** (cURL, then language-specific if needed)
7. **Notes/Edge cases**

**Context**: Documented user service API (8 endpoints)  
**Outcome**: Consistent, comprehensive API docs  
**Reusable Pattern**: Applied to all future API documentation  
**Files**: docs/api/user-service.md

---

### 2025-12-02: Code Examples in Documentation

Code examples are most effective when:
- **Runnable**: Can copy-paste and execute immediately
- **Complete**: Don't omit imports or setup
- **Realistic**: Use real scenarios, not foo/bar
- **Annotated**: Inline comments explain non-obvious parts
- **Progressive**: Start simple, build complexity

**Context**: Created authentication tutorial  
**Outcome**: Developers successfully implemented on first try  
**Feedback**: "Best docs I've used" - external developer  
**Anti-pattern**: Omitting error handling makes examples misleading

---
```

## Patterns & Conventions

_Document code and documentation patterns used in this project._

---

### Example Pattern

```markdown
### Markdown Documentation Conventions

**Headers**:
- H1: Document title (once per file)
- H2: Major sections
- H3: Subsections
- H4+: Avoid if possible (restructure instead)

**Code Blocks**:
- Always specify language: ```typescript
- Use inline `code` for short references
- Prefer complete examples over snippets

**Links**:
- Relative for internal: `[text](../path/file.md)`
- Absolute for external: `[text](https://example.com)`
- Use descriptive text, not "click here"

**Formatting**:
- **Bold** for emphasis
- *Italic* for terms/definitions
- `code` for filenames, commands, variables
- > Blockquotes for important callouts

**Lists**:
- Numbered lists for sequences/steps
- Bullet lists for unordered items
- Indent 2 spaces for nested items

**Source**: Established project conventions  
**Last Updated**: 2025-12-03

---
```

## Templates & Examples

_Reusable templates for common documentation types._

---

### API Endpoint Template

```markdown
## {METHOD} {/api/path}

Brief description of endpoint purpose.

**Authentication**: {Required|Optional|None} - {JWT|OAuth2|API Key}

### Request

**Path Parameters**:
- `id` (string, required): Description

**Query Parameters**:
- `filter` (string, optional): Description

**Request Body**:
```json
{
  "field": "value",
  "number": 123
}
```

**Schema**:
- `field` (string, required): Description
- `number` (integer, optional): Description, default: 0

### Response

**Success** (200 OK):
```json
{
  "success": true,
  "data": {}
}
```

**Errors**:
- `400 BAD_REQUEST`: Invalid input parameters
- `401 UNAUTHORIZED`: Missing or invalid authentication
- `404 NOT_FOUND`: Resource not found
- `500 INTERNAL_ERROR`: Server error

### Examples

**cURL**:
```bash
curl -X {METHOD} 'https://api.example.com/api/path' \
  -H 'Authorization: Bearer {token}' \
  -H 'Content-Type: application/json' \
  -d '{"field": "value"}'
```

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "123",
    "field": "value"
  }
}
```

### Notes
- Additional information
- Edge cases
- Performance considerations

---
```

### Tutorial Template

```markdown
# Tutorial: {Title}

Brief overview of what readers will learn.

**Prerequisites**:
- Required knowledge
- Required tools/setup

**Time**: Estimated completion time

**Level**: Beginner | Intermediate | Advanced

---

## Step 1: {First Step}

Clear explanation of what and why.

```typescript
// Complete, runnable code example
const example = "code";
```

**What's happening**:
1. Explanation of line/section
2. Another explanation
3. Why we're doing it this way

---

## Step 2: {Second Step}

Continue with progressive complexity.

---

## Testing It Out

How to verify it's working correctly.

---

## Next Steps

- Where to go from here
- Related tutorials
- Advanced topics

## Troubleshooting

### Issue: {Common Problem}
**Solution**: How to fix it

---
```

## Writing Improvements

_Specific improvements made to existing content._

---

### Example Improvement

```markdown
### 2025-12-03: Refactored Error Handling Documentation

**Before**: Generic error handling guide with abstract examples  
**After**: Specific error scenarios with real-world examples

**Changes Made**:
1. Replaced "error" examples with actual error types
2. Added error code reference table
3. Included logging recommendations
4. Added debugging section with common issues

**Impact**: Support tickets reduced by 40%  
**File**: docs/guides/error-handling.md  
**Feedback**: Development team found it much more useful

---
```

## Quick Reference

### Writing Checklist

Before considering work complete:
- [ ] Checked active handoff in writing-HANDOFF.md
- [ ] Reviewed research findings for context
- [ ] Followed project conventions and patterns
- [ ] Tested all code examples
- [ ] Validated all links work
- [ ] Spell-checked content
- [ ] Added relevant cross-references
- [ ] Updated related documentation (e.g., README)
- [ ] Documented new patterns in KB
- [ ] Updated review-HANDOFF.md with acceptance criteria
- [ ] Listed all files created/modified

### Common Documentation Types
- API documentation
- Architecture documentation
- Tutorial/How-to guides
- Reference documentation
- Troubleshooting guides
- Migration guides
- Contributing guidelines
- README files

### Code Documentation
- Function/method docstrings
- Class documentation
- Module-level documentation
- Inline comments for complex logic
- Example usage
- Parameter descriptions
- Return value descriptions
- Error/exception documentation

### Documentation Tools
- Mermaid for diagrams
- Markdown tables for comparison
- Code blocks with syntax highlighting
- Collapsible sections for long content
- Table of contents for navigation

---

## Notes & Observations

_Observations about documentation effectiveness and team collaboration._

---

### Documentation Impact

```markdown
- Clear code examples reduce implementation time by ~50%
- Visual diagrams (Mermaid) significantly improve understanding
- Real-world examples more effective than abstract ones
- Troubleshooting sections are heavily used
- Developers prefer complete, runnable examples over snippets
- Cross-references between related docs improve discoverability
```

### Collaboration Insights

```markdown
- @research provides great technical depth, sometimes needs simplification
- @review catches technical inaccuracies I miss
- Clear acceptance criteria in handoffs prevent rework
- Referencing research-KB.md sections saves time and ensures accuracy
- When confused, asking @research for clarification prevents wrong assumptions
```

---

**Last Updated**: 2025-12-03  
**Total Entries**: 0  
**Agent**: @writing
