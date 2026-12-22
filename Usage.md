# Usage

---

## Basic use

1. Open [Instagram Reels](https://www.instagram.com/reels/) in your browser.
2. Look for the small Reel Scroller player at the bottom of the video.
3. **Auto** defaults to on for a new installation. With Auto on, the extension advances after the active Reel ends and attempts to skip ads identified by visible English labels.
4. Turn Auto off to keep Instagram's normal looping behavior.

## Controls

| Control | Action |
|---------|--------|
| On-screen **Auto** switch | Enable or disable automatic scrolling and ad skipping |
| Toolbar button | Toggle the same Auto setting across tabs; the badge indicates when it is enabled |
| `Ctrl+Shift+8` (top row, desktop) | Toggle Auto while viewing a Reel |
| Seek bar | Click or drag to seek, or focus it and use the arrow keys |

The seek bar works even with Auto off and needs a finite video duration. The keyboard shortcut does not override typing in editable fields; browser or OS shortcuts may take priority.

## Scope and limitations

The player and automatic actions operate on visible Instagram Reel pages (`/reels/` and `/reel/`). A standalone Reel without a next video cannot advance. Instagram and browser autoplay settings still determine whether a video plays.

Ad detection relies on English labels associated with the active Reel, not network blocking. Other languages or layout changes may affect detection.

## Preference persistence

Your Auto setting is stored locally in extension storage and shared across tabs. It persists across browser restarts when using the signed installation.

## Troubleshooting

Refresh open Instagram tabs after installing or updating. With Auto on, right-click Auto to display local diagnostics. Right-click again to close them. When reporting a missed ad skip, share only the relevant Now or Previous diagnostic entry, not your entire Instagram page.

See the [README](https://github.com/ToxcGang/ReelScroller#readme) for current detection details and limitations.
