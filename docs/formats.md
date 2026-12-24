# Package Formats

## `.cro` — themes and data packs

A compressed package containing a manifest and data files only. No executable code is allowed in a `.cro` package.

Contents may include: theme colors and styles, fonts, sticker images, text snippet sets, keyboard layouts, and symbol packs.

## `.cto` — programmatic extensions

A compressed package containing a manifest, executable code, interface resources, and images. A `.cto` extension is a small self-contained mini-app (for example a calculator, a light game, or a quick browser) that runs in its own isolated sandbox process.

## Manifest

Every package carries a manifest declaring at minimum:

- `id` — unique identifier
- `name` and `description`
- `version`
- `type` — `cro` or `cto`
- `permissions` — every permission the extension requests (see [permissions.md](permissions.md))
- `author` and `license`

## Integrity

Each package listed in `index.json` is identified by its SHA-256 fingerprint. Packages are size-limited, unpacked in isolation, and rejected if paths escape the package directory or if declared content does not match the package type (for example executable code inside a `.cro`).
