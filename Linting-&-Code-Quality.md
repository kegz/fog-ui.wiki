# Linting & Code Quality

fog-ui uses ESLint 9 with flat config.

## Philosophy
- Strict for library code
- Relaxed for tests
- No linting of build artifacts

## Temporary relaxations
Some rules may be temporarily disabled during migrations:
- `no-explicit-any`
- `no-unused-vars`

These should not be considered permanent.
