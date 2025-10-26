# AI Dev Kit

A repository for documenting custom commands and best practices for AI-assisted development. This started with creating custom Claude Code commands to streamline development workflows, and will grow as I discover more effective techniques for working with AI development tools.

## What's Here So Far

Currently, this repository contains:
- **Custom Claude Code commands** that implement a spec-driven development workflow
- **Documentation** of how these commands work and why they help
- **Best practices** discovered while using AI-assisted development

## Purpose

This repository serves as a personal knowledge base where I document:
- Custom commands that make AI development more efficient
- Workflows that improve AI collaboration
- Patterns and techniques that work well with different AI tools
- Lessons learned from AI-assisted development

The goal is to build a collection of practical techniques that make AI-assisted development more predictable and reliable.

---

## Custom Claude Code Commands

These commands implement a **spec-driven development workflow** that ensures clear planning, test-driven implementation, and thorough review before integration.

### `/commit`

Commits changes with clean, conventional format messages—no fluff, no co-author signatures, no emojis.

**Usage:**
```
/commit
```

**What it does:**
1. Checks `git status` for changes
2. Generates concise commit message using conventional format
3. Stages and commits all changes

**Message Format:**
```
type: brief description
```

**Common types:** `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`

**Example:**
```
/commit
→ "feat: add user authentication system"
```

---

### `/project:plan`

Creates comprehensive feature specifications through conversational Q&A. The spec becomes the contract for implementation.

**Usage:**
```
/project:plan FEATURE_NAME
```

**What it does:**
1. Asks clarifying questions about:
   - What the feature should do
   - UI/UX requirements and visual design
   - Technical approach and architecture
   - Edge cases and error handling
   - Files to change and how
   - Testing requirements

2. Creates `.claude/specs/FEATURE_NAME/spec.md` with:
   - Feature Overview
   - Detailed Requirements
   - UI/UX Specifications
   - Technical Implementation details
   - Edge Cases & Error Handling
   - Testing Strategy

**Why this helps AI development:**
- Eliminates ambiguity before coding starts
- Gives AI complete context in one document
- Prevents scope creep and feature drift
- Makes implementation deterministic

**Example:**
```
/project:plan auth-system
→ Interactive Q&A → Complete spec saved
```

---

### `/project:implement`

Implements features by reading specifications and following strict TDD. Only implements what's explicitly documented—no guessing, no assumptions.

**Usage:**
```
/project:implement FEATURE_NAME
```

**What it does:**
1. Reads `.claude/specs/FEATURE_NAME/spec.md`
2. Implements using TDD:
   - Writes tests first based on spec
   - Implements exactly what's specified
   - Handles documented edge cases
3. **Stops if spec is unclear** and asks for clarification

**Why this helps AI development:**
- Prevents AI from making assumptions
- Forces clarity before coding
- TDD ensures quality and coverage
- Implementation stays focused on requirements

**Error handling:**
- Missing spec → Prompts to run `/project:plan` first
- Unclear spec → Identifies gaps and requests spec update

**Example:**
```
/project:implement auth-system
→ Reads spec → Writes tests → Implements feature
```

---

### `/project:review`

Reviews completed implementations against their original specifications. Validates what was built versus what was planned.

**Usage:**
```
/project:review FEATURE_NAME
```

**What it does:**
1. Reads specification from `.claude/specs/FEATURE_NAME/spec.md`
2. Analyzes implementation:
   - Files created/modified
   - UI/UX compliance
   - Test coverage
3. Reports:
   - What was built vs. planned
   - Requirements status (met/partial/missing)
   - Test coverage analysis
   - Code quality assessment
   - Discrepancies and recommendations

**Why this helps AI development:**
- Catches drift from original intent
- Validates AI followed the spec
- Ensures nothing was overlooked
- Provides quality gate before commit

**Example:**
```
/project:review auth-system
→ Comprehensive review report
```

---

## The Spec-Driven Workflow

This workflow separates concerns and makes AI collaboration more reliable:

```
1. PLAN      → /project:plan FEATURE_NAME       (Define the contract)
2. IMPLEMENT → /project:implement FEATURE_NAME  (Build to the contract)
3. REVIEW    → /project:review FEATURE_NAME     (Validate the contract)
4. COMMIT    → /commit                          (Clean commit message)
```

### Why This Works Better with AI

**Traditional approach problems:**
- AI makes assumptions about requirements
- Scope creeps during implementation
- No validation against original intent
- Hard to track what was actually requested

**Spec-driven approach benefits:**
- Requirements captured upfront in one place
- AI has complete context from spec document
- Implementation is deterministic and focused
- Built-in review validates against original plan
- No guessing or assumptions allowed
- Clear audit trail of decisions

---

## Complete Workflow Example

```bash
# 1. Plan: Define what we want
/project:plan auth-system
# → Answer questions about requirements
# → Spec created at .claude/specs/auth-system/spec.md

# 2. Implement: Build exactly what's in the spec
/project:implement auth-system
# → Tests written first
# → Feature implemented from spec
# → Edge cases handled

# 3. Review: Validate it matches the spec
/project:review auth-system
# → Requirements checked
# → Test coverage validated
# → Quality assessed

# 4. Commit: Clean git history
/commit
# → "feat: add user authentication system"
```

---

## Current Structure

```
ai-dev-kit/
├── .claude/
│   ├── commands/           # Custom Claude Code commands
│   │   ├── commit.md
│   │   ├── plan.md
│   │   ├── implement.md
│   │   └── review.md
│   └── specs/              # Feature specifications
│       └── FEATURE_NAME/
│           └── spec.md
└── README.md
```

*Note: The commands and specs directories will be created as I implement and use these custom commands.*

---

## Best Practices for AI-Assisted Development

### Planning Phase
- **Be explicit about everything** - AI can't read your mind
- **Document visual requirements** - Describe UI/UX in detail
- **Specify file locations** - Tell AI exactly where code should go
- **List all edge cases** - AI won't guess what could go wrong
- **Define acceptance criteria** - Make success measurable

### Implementation Phase
- **Start with tests** - TDD forces clarity
- **Follow the spec exactly** - Resist adding "nice to have" features
- **Stop if unclear** - Update spec rather than guessing
- **One feature at a time** - Keep scope focused

### Review Phase
- **Check every requirement** - Validate nothing was missed
- **Validate test coverage** - Ensure quality standards met
- **Look for deviations** - Catch scope creep early
- **Document learnings** - Improve future specs

### General Tips
- **Specs are living documents** - Update them as you learn
- **Small, focused features** - Easier for AI to implement correctly
- **Clear commit history** - Makes debugging easier later
- **Review AI output** - Always validate what was built

---

## Philosophy

**Intentional development over improvisation.**

By enforcing structure through planning → implementing → reviewing, we achieve:
-  **Clarity before coding** - No ambiguous requirements
-  **No scope creep** - Spec defines the boundary
-  **Quality by default** - TDD + review ensures standards
-  **Traceable decisions** - Everything documented
-  **Better AI collaboration** - Clear context and constraints

---

## Future Plans

This repository will grow as I discover more effective ways to work with AI development tools. I'll document:

- Additional custom commands for common development tasks
- Effective prompting patterns for different AI tools
- Workflow optimizations discovered through practice
- Integration techniques between different AI development tools
- Debugging strategies for AI-generated code
- Performance tips for AI-assisted development

The focus is on practical, tested techniques that actually improve development productivity when working with AI tools.
