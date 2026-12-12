# glomz.com — mobile card overflow

**Site:** [glomz.com](https://glomz.com/)  
**Section:** The Chart, and In the room  
**Stack:** Flexbox / spacing  
**Status:** Sent to the owner.

![Before and after: chart and room rows on a phone-width viewport](./before-after-glomz.png)

## What broke

Each track is an `<a class="row">`: rank, artwork, title, and a trailing mark, laid out in one flex line.

```css
.row {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  padding: 0.6rem 0.3rem;
  border-radius: 12px;
  text-decoration: none;
  transition: background 0.15s;
}
```

`gap: .9rem` is set between every item, and the horizontal padding adds more on both sides. On a phone that is more width than the card has. Flex items also refuse to shrink below their content, so the title block keeps its width and the row grows past the card instead of wrapping inside it.

That showed up as two symptoms of the same overflow:

1. **Clipped on the right.** In The Chart and In the room, the trailing mark sat on or past the card edge. The left side still looked inset, so the spill only read as a right-edge bug.
2. **Uneven padding.** Because the row was wider than its container, the right padding was pushed out of view. The left kept its inset, so the two sides no longer matched.

## Fix

On small screens the row was tightened to `gap: .25rem` and `padding: .6rem 0`. Vertical padding stayed; the horizontal padding and most of the gap did not. The card's own inset then becomes the space on both sides, the trailing mark stays inside the border, and the left and right edges match.
