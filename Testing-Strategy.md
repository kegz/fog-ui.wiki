# Testing Strategy

fog-ui uses a test-first approach with strong coverage requirements.

## What we test
- Conditional rendering paths
- User interactions
- Error and empty states
- Theme integration

## Coverage targets
- Statements: ≥ 90%
- Lines: ≥ 90%
- Branches: ≥ 70%

Coverage is reported using V8.

## Test utilities
Shared helpers live in `src/test/utils.tsx`.
