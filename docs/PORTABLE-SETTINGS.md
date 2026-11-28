# Portable Settings Contract — Proposal v1

**Status:** Proposal only. No synchronization service or client implementation exists.

## Example

```json
{
  "schemaVersion": 1,
  "preferences": {
    "language": "en",
    "theme": "dark",
    "accent": "cyan",
    "showSnapshots": false
  }
}
```

## Rules

- `schemaVersion` is an integer. Version 1 is defined here.
- `language` is a BCP 47 language tag.
- `theme` is one of `dark`, `light`, or `system`.
- `accent` is one of `cyan`, `blue`, or `violet`.
- `showSnapshots` is a boolean.
- Older clients ignore unknown fields; unknown schema versions must not be overwritten automatically.
- Sync must be opt-in, explain exactly what is synchronized, and allow disabling it.

## Never synchronize

Passwords, OAuth access/refresh tokens, Xbox tokens, Minecraft session tokens, device identifiers, private filesystem paths, game directories, Java runtimes, native libraries, or mod files.

This format is not an authentication format and does not prove Minecraft ownership. Conflict resolution and account identity must be designed before implementation.
