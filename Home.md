# ReelScroller Wiki

> A lightweight Firefox extension that automatically scrolls Instagram Reels when videos finish and skips ads — giving you a smooth, uninterrupted browsing experience.

**Current version:** `0.2.1` &nbsp;|&nbsp; **License:** MIT &nbsp;|&nbsp; **Platform:** Firefox

---

## Pages

| Page | Description |
|------|-------------|
| [Features](Features) | What the extension does |
| [Installation](Installation) | How to load the extension in Firefox |
| [Usage](Usage) | Using the toolbar toggle and understanding the badge |
| [Architecture](Architecture) | How the background script and content script work together |
| [File Structure](File-Structure) | What each file in the repo does |
| [Manifest & Permissions](Manifest-and-Permissions) | Permission rationale and manifest overview |
| [Ad Detection](Ad-Detection) | How sponsored Reels are identified and skipped |
| [Privacy](Privacy) | What data is and isn't collected |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Changelog](Changelog) | Version history |
| [Contributing](Contributing) | How to contribute |

---

## Quick Start

1. Download or clone the repository.
2. Open Firefox and go to `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and select `manifest.json`.
4. Navigate to `https://www.instagram.com/reels/` — the extension starts enabled.

See the [Installation](Installation) page for full details.
