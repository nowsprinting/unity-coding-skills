# Troubleshooting uGUI Layout

Covers uGUI elements that render nothing, jitter, or fail to size or scroll.

## Legacy Text Renders Nothing

Legacy Text with `verticalOverflow: Truncate` + a vertically-centered alignment (`MiddleCenter`, `MiddleLeft`, `MiddleRight`) silently produces an **empty mesh** — no text rendered, no error — when `fontLineHeight > rectHeight`.
The mechanism: MiddleCenter shifts the text block upward so the first line starts above `y = 0`; Unity's TextGenerator then excludes that line as "out of bounds", leaving no lines at all.
`HorizontalOverflow: Wrap` compounds this by increasing the block height whenever text wraps.

Fix: set `verticalOverflow` to `Overflow`.

If `Truncate` is genuinely required: switch alignment to `UpperLeft` (first line always starts at `y = 0`) and ensure `rectHeight ≥ fontSize × 1.4` to accommodate the font's actual line height.

**Don't trust a single test resolution to rule this out.**
The exact `rectHeight` threshold where the mesh goes empty shifts with the Canvas's `CanvasScaler.scaleFactor` — confirmed empirically to be **non-monotonic** (a `rectHeight` that renders fine at `scaleFactor` 0.5 and 2.0 produced an empty mesh at 1.0 and 0.25 for the same font/fontSize), an artifact of integer-pixel rounding inside `TextGenerator`.
A screenshot or manual check at one GameView size proves nothing about other sizes; `Overflow` is the only reliable fix, not a `rectHeight` bumped just enough to pass one check.

## Layout Jitters or ContentSizeFitter Is Ignored

- **ContentSizeFitter under a size-controlling Layout Group parent conflicts.**
  A ContentSizeFitter on a child whose parent Layout Group has Control Child Size enabled for that axis has both components driving the same RectTransform — causing jitter or a silently ignored fitter.
  Disable Control Child Size on the parent for that axis, or remove the fitter.
- **ContentSizeFitter + Layout Group on the same object is fine** — that is the supported auto-size pattern (see Scroll View in `ugui.md`): the Layout Group computes the preferred size from the children and controls them; the fitter applies that size to the object itself.

## Scroll View Fails to Scroll or Duplicates Items

- Content doesn't scroll → no ContentSizeFitter on Content (height never exceeds the viewport), or Mask missing on Viewport.
- Items duplicated each time a panel reopens → runtime population code must clear Content's children before repopulating.
