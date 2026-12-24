# Contributing Extensions

Community developers can submit extensions for listing in the index.

## Submitting

1. Build your package as `.cro` (theme/data, no code) or `.cto` (mini-app with code). See [docs/formats.md](docs/formats.md).
2. Declare every permission in the manifest. See [docs/permissions.md](docs/permissions.md).
3. Open a pull request adding your package, its icon and screenshots, a description, and an entry proposal for `index.json` including the package SHA-256 fingerprint.

## Review

Every submission is checked before listing:

- automated checks: package structure, size limits, declared permissions, fingerprint match, and type rules (no executable code in `.cro`)
- human review for `.cto` programmatic extensions
- license and source must be stated; only submit work you have the right to distribute

Accepted extensions are added to `index.json`. Submissions that hide permissions, misrepresent their type, or bundle unrelated content are rejected.
