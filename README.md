# Proximity Legal

Public legal-content repository for Proximity clients.

This repository hosts versioned legal documents and a `config.json` entrypoint that clients can fetch directly from GitHub raw URLs.

`config.json` is a strict client contract. Every document entry must always include:
`id`, `title`, `version`, `effectiveDate`, `url`, `previousUrl`, `previousVersion`, `requiresReAcceptance`.
If a document has no previous version, set `previousUrl` and `previousVersion` to `null` instead of omitting them.

## Current document update - 2026-12-19

- [Privacy Policy](privacy/v2026-12-19-1/en.md)
- [Terms of Service](terms/v2026-12-03-1/en.md)
- [Community Guidelines](community/v2026-12-03-1/en.md)

The Privacy Policy covers push notifications and opt-in emails from the developer. It is available in English, German, Spanish and Dutch.
