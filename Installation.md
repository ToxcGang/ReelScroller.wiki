# Installation

ReelScroller is currently distributed as a **temporary developer add-on**. Temporary add-ons are removed when Firefox closes and must be reloaded each session.

---

## Requirements

| Requirement | Version |
|-------------|---------|
| Firefox (desktop) | 140.0 or later |
| Firefox for Android | 142.0 or later |

---

## Steps

### 1. Get the source code

Download or clone the repository:

```bash
git clone https://github.com/ToxcGang/ReelScroller.git
```

Or download the ZIP from the [GitHub releases page](https://github.com/ToxcGang/ReelScroller/releases) and extract it.

### 2. Open the Firefox debugging page

In your Firefox address bar, navigate to:

```
about:debugging#/runtime/this-firefox
```

### 3. Load the temporary add-on

1. Click **Load Temporary Add-on…**
2. In the file picker, navigate to the project folder.
3. Select **`manifest.json`** and click Open.

The extension will appear in the list with a **Reload** and **Remove** button.

### 4. Open Instagram Reels

Navigate to `https://www.instagram.com/reels/`. The extension starts enabled by default and the **ON** badge will appear on the toolbar icon.

---

## After editing code

Temporary add-ons are not hot-reloaded. After changing any source file:

1. Return to `about:debugging#/runtime/this-firefox`.
2. Click **Reload** next to Reel Scroller.
3. Refresh any Instagram tabs that were already open.

> **Tip:** Tabs opened before the extension was loaded will not have the content script injected. Always refresh them after (re)loading the extension.
