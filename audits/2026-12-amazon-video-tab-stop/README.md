# amazon.com — invisible tab stop on deal videos

**Site:** [amazon.com](https://www.amazon.com/)  
**Section:** Homepage deals carousel  
**Stack:** Video.js / keyboard focus  
**Browser:** Firefox (desktop)  
**Status:** Concept fix. Not sent.

**Before.** Tab lands on the `<video>` between the promo link and Replay. No focus ring, and Enter does nothing.

<video src="./before-fix.mp4" controls playsinline width="720">
  <a href="./before-fix.mp4">Watch the before video</a>
</video>

**After.** Tab moves from the promo link straight to Replay.

<video src="./after-fix.mp4" controls playsinline width="720">
  <a href="./after-fix.mp4">Watch the after video</a>
</video>

## What broke

Each deal card is a Video.js player: a promotional `<a>`, a `<video class="vjs-tech">`, and a custom Replay `<button>`. Native controls are off, so the only real controls are that link and that button.

Firefox still puts a `<video>` in the tab order when `controls` is missing. Chrome and Safari skip it unless `controls` or a non-negative `tabindex` is set. Tabbing the carousel in Firefox therefore stops on the raw video element between the link and Replay.

That stop is a dead control:

1. **No visible focus.** The browser controls are hidden, and nothing draws a ring on `vjs-tech`, so focus moves and the screen does not show where it went.
2. **No action.** Enter and Space do not play, pause, or replay. Those actions live on the custom button, not on the `<video>`.

The same card is fine in Chromium and Safari, which is why this only shows up when the tab sequence is checked in Firefox.

## Fix

`tabindex="-1"` takes the video out of sequential keyboard navigation. Playback is unchanged, and script can still focus the element if it needs to. Focus then goes from the promotional link to Replay, which is the next control that actually does something.

`aria-hidden="true"` is separate from the tab-order bug. It keeps assistive tech from treating the muted promo as its own unlabeled video. The Replay button sits outside the `<video>`, so hiding the media element does not hide that button.

```html
<!-- Before: Firefox includes this <video> in the tab order -->
<video
  class="vjs-tech"
  muted
  playsinline
  src="..."
></video>

<!-- After: out of the tab order, and not exposed as its own control -->
<video
  class="vjs-tech"
  tabindex="-1"
  aria-hidden="true"
  muted
  playsinline
  src="..."
></video>
```

