# Extensions Index

A public index of community extensions for a keyboard application.

## Package types

- **`.cro`** — themes and data packs. No executable code: colors, fonts, stickers, text snippets, layouts, and symbol packs.
- **`.cto`** — programmatic extensions: small self-contained mini-apps with their own interface and resources, running in an isolated sandbox.

## How it works

`index.json` is the machine-readable catalog. Each entry describes an extension, its type, version, size, declared permissions, and the SHA-256 fingerprint of its package file. The in-app store reads this index and presents extensions to users; packages are verified against the index before installation.

## For developers

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit an extension, [docs/formats.md](docs/formats.md) for the package formats, and [docs/permissions.md](docs/permissions.md) for the permission model.

This repository contains only the index, documentation, and community-submitted extension packages. It does not contain application source code.
