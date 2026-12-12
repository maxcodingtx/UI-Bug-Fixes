# itsanurag.in — Toolkit label collision

**Site:** [itsanurag.in](https://itsanurag.in/)  
**Section:** Toolkit  
**Stack:** CSS Grid / typography  
**Status:** Concept fix. Not sent — no clear way to reach the owner.

![Before and after: Toolkit rows on a narrow viewport, with two separate fixes](./before-after-tsanurag.png)

## What broke

Each Toolkit row is a label plus the tools for that job: Languages, Backend, Data, Infrastructure, Frontend, Practice. The row is a Tailwind grid that keeps an 88px track for the label:

```css
.grid-cols-\[88px_minmax\(0\,1fr\)\] {
  grid-template-columns: 88px minmax(0, 1fr);
}
```

The label is an `.eyebrow`: uppercase, `0.6875rem`, and tracked out.

```css
.eyebrow {
  font-family: var(--font-instrument-sans), ui-sans-serif, system-ui, sans-serif;
  letter-spacing: .11em;
  text-transform: uppercase;
  color: var(--muted);
  font-size: .6875rem;
  font-weight: 600;
  line-height: 1.25;
}
```

`88px` is enough for Data or Frontend. It is not enough for Infrastructure once `.11em` is added between every letter. The label track does not shrink, so the word paints into the tools column and crashes into Docker. Shorter labels still fit, which is why the collision only shows up on the long ones.

## Two ways to fix it

The screenshot shows these as separate fixes, not one combined patch.

**Remove the grid on small screens.** Turning off `88px minmax(0, 1fr)` lets the label take the full row and the tools wrap underneath it. Infrastructure no longer shares a line with Docker, so the tracking can stay. The cost is the side-by-side layout.

**Keep the grid and drop the tracking.** Setting `letter-spacing` from `.11em` to `0` lets Infrastructure fit inside the 88px track. The row stays label-beside-tools, and Docker is no longer covered. The cost is the wide uppercase look on small screens.

Either change is enough on its own. The desktop grid and the `.11em` tracking only fail together, once the viewport is too narrow for an 88px tracked label.
