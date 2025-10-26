# /commit Command

## Purpose
Checks for changes with git status and commits them with a concise commit message. No co-author signatures or emojis.

## Usage
```
/commit
```

## Behavior
1. Run `git status` to check for changes
2. Generate concise commit message using conventional format
3. Stage and commit changes
4. Ensure no co-author signature is added

## Message Format
`type: brief description`

Common types: `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`

## Example
```
/commit
```
