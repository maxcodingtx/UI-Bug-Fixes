# getplinth.dev — mobile grid alignment

**Site:** [getplinth.dev](https://getplinth.dev/)  
**Section:** Points & Levels  
**Stack:** CSS Grid  
**Status:** Concept fix. Not sent — no clear way to reach the creator.

![Before and after: the Points & Levels card on a phone-width viewport](./getplinth-before-after.png)

## What broke

On a phone-width viewport, the Points & Levels card still used a two-column grid written for desktop:

```css
.lv-body {
  grid-template-columns: 190px 1fr;
}
```

`190px` is a sidebar-sized track. Inside a narrow card it is most of the available width, so the `1fr` track had almost nothing left and sat empty beside the content.

That one rule produced both problems in the screenshot:

1. **Broken, non-centered UI.** The level badge, point total, and progress copy were forced into the 190px track. “1,560 points” and “1,440 points to Cornerstone” wrapped one or two words per line, and level names such as “Keystone · Midnight” broke in the middle. The card read as a squeezed left column rather than a centered row.
2. **Unused space from the misalignment.** The empty `1fr` track showed up as a large gap to the right of the current-level card and the levels list. The extra wrapping also made the first card taller, so the “Six app icons, six accents” section was pushed out of the same viewport.

## Fix

The desktop column template was turned off at smaller widths, so `.lv-body` no longer reserved a 190px track. Content could use the full card width: the current level sits on one row, each level name stays on one line, and the freed height brings the icon section back into view.

The desktop rule itself was left alone. It only needed to stop applying once the card was too narrow for `190px` plus a second column.

