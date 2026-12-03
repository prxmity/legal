# Proximity Legal

Public legal-content repository for Proximity clients.

This repository hosts versioned legal documents and a `config.json` entrypoint that clients can fetch directly from GitHub raw URLs.

Current content is draft material intended for integration, staging, and UI verification while final legal review is still pending.

`config.json` is a strict client contract. Every document entry must always include:
`id`, `title`, `version`, `effectiveDate`, `url`, `previousUrl`, `previousVersion`, `requiresReAcceptance`.
If a document has no previous version, set `previousUrl` and `previousVersion` to `null` instead of omitting them.

## Current document update - 2026-12-03

- [Privacy Policy](privacy/v2026-12-03-1/en.md)
- [Terms of Service](terms/v2026-12-03-1/en.md)
- [Community Guidelines](community/v2026-12-03-1/en.md)

These versions cover moderation, evidence retention, account lifecycles, and early activity planning. All three are available in English, German, Spanish, and Dutch (`en`, `de`, `es`, `nl`) and are selected by `config.json`, with links to their previous versions. Imprint and Child Safety retain their existing versions. Local content and config changes still need publication to reach clients; the repository's draft status above remains in place.
