# /project:implement Command

## Purpose
Implements a feature by reading its specification and following strict TDD approach. Only implements what's explicitly documented in the spec.

## Usage
```
/project:implement FEATURE_NAME
```

## Behavior
1. **Check if spec exists**: `.claude/specs/FEATURE_NAME/spec.md`
   - If missing: Show error to run `/project:plan FEATURE_NAME` first
   - If exists: Parse and analyze the spec

2. **Implement using TDD**:
   - Write tests first based on spec requirements
   - Implement exactly what's specified in the spec
   - Follow "Technical Implementation" section precisely
   - Handle edge cases as documented

3. **No Guessing Policy**:
   - If spec is unclear or missing info: STOP
   - Ask user to re-run `/project:plan FEATURE_NAME` with specific details needed
   - Never make assumptions beyond what's documented

## Error Handling
- **Missing Spec**: "No specification found for 'FEATURE_NAME'. Please run: /project:plan FEATURE_NAME"
- **Unclear Spec**: "The specification is missing details about: [SPECIFIC_DETAILS]. Please run: /project:plan FEATURE_NAME"

## Example
```
/project:implement auth-system
```
