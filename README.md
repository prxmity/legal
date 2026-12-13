# Proximity Legal

Public legal-content repository for Proximity clients.

This repository hosts versioned legal documents and a `config.json` entrypoint that clients can fetch directly from GitHub raw URLs.

Current content is draft material intended for integration, staging, and UI verification while final legal review is still pending.

`config.json` is a strict client contract. Every document entry must always include:
`id`, `title`, `version`, `effectiveDate`, `url`, `previousUrl`, `previousVersion`, `requiresReAcceptance`.
If a document has no previous version, set `previousUrl` and `previousVersion` to `null` instead of omitting them.

## Current document update - 2026-12-13

- [Privacy Policy](privacy/v2026-12-13-1/en.md)
- [Terms of Service](terms/v2026-12-03-1/en.md)
- [Community Guidelines](community/v2026-12-03-1/en.md)

The Privacy Policy adds service-area membership, aggregate area counts, recent app-use processing, and their retention and access limits. Its version is available in English, German, Spanish, and Dutch (`en`, `de`, `es`, `nl`) and is selected by `config.json`, with the prior Privacy version linked. Terms and Community Guidelines remain at their 2026-12-03 versions. Imprint and Child Safety retain their existing versions. Local content and config changes still need publication to reach clients; the repository's draft status above remains in place.
