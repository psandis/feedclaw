# Changelog

## 0.1.4 — 2026-12-08

- Updated all dependencies to latest major versions (Anthropic SDK 0.120.0 to 1.18.0, OpenAI SDK 7.5.0 to 7.71.0, tsup 8.5.1 to 9.0.0, Vitest 4.1.11 to 5.1.2, Biome 2.5.10 to 2.6.10, better-sqlite3, commander, chalk, feed-extractor, tsx, @types/node)
- Added `vite` as a direct dev dependency so Vitest no longer resolves an old vulnerable version; `pnpm audit` reports no known vulnerabilities (was 25)
- Removed `better-sqlite3` from `onlyBuiltDependencies` because version 13 ships prebuilt binaries
- Default Anthropic model is now `claude-sonnet-5-5` (was `claude-sonnet-4-20250514`), also in the README config example
- Biome schema address updated to 2.6.10; README table formatted by Biome

## 0.1.3 — 2026-08-23

- Updated all dependencies to latest major versions (Anthropic SDK, OpenAI SDK, better-sqlite3, commander, chalk, feed-extractor, Biome, TypeScript, Vitest, tsx, @types/node)
- Migrated `biome.json` to Biome 2.x config format
- Removed Simon Willison's feed from default `ai` bundle (unreachable)

## 0.1.0 — 2026-03-20

Initial release.

### Features

- Subscribe to RSS and Atom feeds with `add`, `remove`, `list`
- Fetch and store articles in local SQLite with deduplication
- AI-powered digest generation via Anthropic or OpenAI (`digest`)
- Output formats: terminal (colored), markdown, HTML, JSON
- Curated default feeds in `feeds/default.json` — bundles: ai, dev, openclaw, news
- `init` command with bundle selection and custom feed file support (`--from`)
- OPML import and export for feed migration
- `--json` flag on every command for agent and script integration
- Conditional fetch with etag/last-modified (304 support)
- Configurable via `~/.feedclaw/config.json` and environment variables
