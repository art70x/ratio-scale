# Changelog

## 1.0.1 - 2026-12-06

### Fixed

- Classify negative numeric ratio components as out-of-range values (`RangeError`) instead of malformed ratio strings (`TypeError`).
- Include the production entry point in test coverage collection.
- Reject non-string ratio definitions and invalid runtime options with clear `TypeError`s.

### Tests

- Remove a duplicate precision test.
- Add coverage for zero values, maximum precision, runtime argument validation, and numeric boundaries.

### Documentation and package metadata

- Document the accepted ratio-string syntax and JavaScript floating-point limitations.
- Add the MIT license file.
