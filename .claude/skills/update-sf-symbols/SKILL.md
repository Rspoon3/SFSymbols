---
name: update-sf-symbols
description: Update the SFSymbols library for a new SF Symbols app / OS release — regenerate all symbol sources (new symbols, refreshed metadata, use-restrictions) via the sfsym-gen CLI. Use when bumping to a new SF Symbols version (e.g. "update for SF Symbols 8 / iOS 27") or refreshing symbol metadata.
---

# Update SF Symbols

Regenerates `Sources/SFSymbols/**` from the installed SF Symbols app using the
`sfsym-gen` maintainer CLI (backed by `Tools/Sources/SFSymbolsGenKit`). Run all
commands from the repository root.

## 0. Prerequisites
- Install the target **SF Symbols app** (or the beta) at `/Applications/SF Symbols.app` or `/Applications/SF Symbols Beta.app`.
- Run on the **latest macOS** — only the system CoreGlyphs bundle is OS-tied (it
  supplies deprecation aliases, availability, and category mappings). Restrictions,
  Unicode points, and the Draw category come from the app itself (OS-independent), so
  this is purely about keeping CoreGlyphs' deprecation/availability data current.
- Confirm the version you're targeting: `defaults read "/Applications/SF Symbols.app/Contents/Info.plist" CFBundleShortVersionString` (and `CFBundleVersion`).

## 1. Draw category (copy from the app, every release)
Draw membership is in **no** metadata file; the app reads it from stored per-layer draw
data in the font. The reliable source is the app's own list. In SF Symbols, select
**Draw** in the sidebar, press ⌘A, then ⌘⇧C, and either save the clipboard to
`draw.txt` in the repo root or let `sfsym-gen update` prompt for it. The copy has one
name per **base symbol** (774 in SF Symbols 27.3). The tool adds every variant from
`base_symbols_map.json` (`.fill`, `.circle`, `.slash`, …), giving the sidebar total
(1,654 in 27.3), so check that the printed total matches the count the app shows next
to Draw. A list with fewer than 100 names is rejected so a stale clipboard cannot wipe
the category. `draw.txt` is deleted after the run.


There is no automatic extraction: the app offers no way to read the list, and the
stored per-layer draw data over-includes about 24 base symbols, so the copied list is
the source of truth. Repeat this step every release.

## 2. Run the update
```bash
swift run --package-path Tools sfsym-gen update --app "/Applications/SF Symbols.app"
```
This reads the Draw list (step 1: `draw.txt` if staged, otherwise the clipboard prompt),
decrypts use-restrictions from the font, merges CoreGlyphs ∪ app metadata (so symbols
for an unreleased OS are included), applies Draw + restrictions, writes the generated
sources, and cleans up temp files. The decrypt step **soft-fails** to CoreGlyphs-only
restrictions if the private symbol is unavailable. If `draw.txt` is absent it prompts
for the Draw list (step 1).

## 3. Verify
```bash
swift build
git status --short            # review which version files changed / were added
git diff --stat -- Sources
```
- A new OS adds `SFSymbol+StaticVariables<version>.swift` + `SFSymbol+All<version>.swift`,
  and the unified `SFSymbol+All.swift` gains an `#available` block.
- Spot-check counts, e.g. new-version symbols and restrictions:
  ```bash
  swift run --package-path Tools sfsym-gen --help   # (sanity) the CLI built
  grep -c "static let" Sources/SFSymbols/SFSymbol+StaticVariables/SFSymbol+StaticVariables<version>.swift
  ```

## 4. Version + changelog
- Bump the README version badge.
- Add a `CHANGELOG.md` entry. The package uses its own sequential versioning (a new
  OS's symbols are normally a minor bump, e.g. `3.2.1` → `3.3`); it does **not** track
  the SF Symbols app number (Apple now versions the app by year, e.g. `27.3 (157)`).
  Record the app version/build the data was generated from in the changelog body.
- Note new symbol counts, metadata refreshes, and any Draw/restriction deltas.

## Notes
- The update is **idempotent**: re-running against the same app yields a zero `Sources`
  diff. A non-empty diff after a re-run signals a tooling problem.
- Do **not** commit `draw.txt`, `font_restrictions.tsv`, or `symbols.json` — they're
  temp inputs/intermediates the pipeline cleans up.
- See `Tools/Sources/SFSymbolsGenKit/README.md` for the architecture and the decryptor
  details.
