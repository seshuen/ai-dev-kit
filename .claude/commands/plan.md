# /project:plan Command

## Purpose
Creates a comprehensive specification for a feature through conversational Q&A, saves to `.claude/specs/FEATURE_NAME/spec.md`.

## Usage
```
/project:plan FEATURE_NAME
```

## Behavior
1. **Start with clarifying questions** (user may not have clear requirements initially):
   - What the feature should do
   - UI/UX requirements and visual design
   - Technical approach and architecture
   - Edge cases and error handling
   - What files need to be changed and how
   - Testing requirements

2. **Create folder**: `.claude/specs/FEATURE_NAME/`

3. **Generate comprehensive `spec.md`** with:
   - Feature Overview
   - Detailed Requirements
   - UI/UX Specifications (visual layout, components, styling)
   - Technical Implementation (files to modify, code changes, architecture)
   - Edge Cases & Error Handling
   - Testing Strategy

## Key Requirements
- Spec must contain all information needed for implementation
- Include specific file paths and code changes
- Cover UI/UX requirements thoroughly
- Address edge cases and error handling
- No ambiguous requirements

## Example
```
/project:plan auth-system
```
