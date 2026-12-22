# Installation

Reel Scroller is available as a signed Firefox add-on. The recommended installation stays installed after browser restarts. Temporary installations are only needed for development or testing unsigned builds.

---

## Requirements

| Browser | Version |
|---------|---------|
| Firefox (desktop) | 140.0 or later |
| LibreWolf | Based on Firefox 140.0 or later |
| Firefox for Android | 142.0 or later (listed by Mozilla) |

## Install from Mozilla Add-ons (recommended)

1. Open [Reel Scroller on Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/reel-scroller/).
2. Select **Add to Firefox** and confirm installation.
3. Refresh any open Instagram tabs, then visit [Instagram Reels](https://www.instagram.com/reels/).

## Install the signed XPI manually (desktop)

Download the Mozilla-signed XPI from the [latest GitHub release](https://github.com/ToxcGang/ReelScroller/releases/latest). Open it in Firefox or LibreWolf and confirm installation. Do not confuse it with the unsigned ZIP intended for temporary testing.

---

## Try an unsigned build (desktop development)

1. Download the packaged unsigned ZIP from [GitHub Releases](https://github.com/ToxcGang/ReelScroller/releases), or clone the repository:

   ```bash
   git clone https://github.com/ToxcGang/ReelScroller.git
   ```

2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and select the packaged ZIP or the checkout's `manifest.json`.
4. Refresh open Instagram tabs.

Temporary add-ons are removed on restart. There is no need to disable extension signing or change privacy settings.

## After editing code

1. Return to `about:debugging#/runtime/this-firefox`.
2. Click **Reload** next to Reel Scroller.
3. Refresh any open Instagram tabs.

See [Usage](Usage) for the player controls and [the README](https://github.com/ToxcGang/ReelScroller#readme) for current troubleshooting guidance.
