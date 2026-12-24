# Permission Model

Permissions work like Android's: declared up front, granted by the user at runtime, and revocable at any time.

## Rules

- Every permission an extension needs is declared in its manifest and shown in its store listing.
- Dangerous permissions are requested at runtime, one by one. The user approves or denies each one; there is no bundled all-or-nothing consent.
- The user can revoke any permission at any time from settings. If an essential permission is revoked, the extension is disabled until it is granted again.
- No permission is implicit. An extension that does not declare a permission cannot use it.
- Permission usage is logged per extension so the user can see what was accessed and when.
- Each `.cto` extension runs in its own isolated sandbox process, separate from other extensions.

## Permission classes

**Normal** — low-risk capabilities, granted on install and listed in the store.

**Dangerous** — requested at runtime with explicit approval, for example:

- access to typed text
- network access
- clipboard access
- file access

If an extension requests typed-text access and the user agrees, that is the user's choice, made per permission and revocable.
