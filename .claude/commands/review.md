# /project:review Command

## Purpose
Reviews a completed feature implementation by comparing it against its original specification. Provides analysis of what was built versus what was planned.

## Usage
```
/project:review FEATURE_NAME
```

## Behavior
1. **Read specification** from `.claude/specs/FEATURE_NAME/spec.md`
2. **Analyze implementation**:
   - Identify files created/modified
   - Check UI/UX against specifications
   - Review test coverage and quality
3. **Compare and report**:
   - What was actually built vs. what was planned
   - Requirements fully/partially/not implemented
   - Test coverage analysis
   - Code quality assessment
   - Any discrepancies found

## Output Format
- Implementation summary
- Specification compliance status
- Test coverage analysis
- Code quality review
- Recommendations for improvements

## Example
```
/project:review auth-system
```
