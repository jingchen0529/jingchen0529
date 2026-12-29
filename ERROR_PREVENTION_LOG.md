# Error prevention log

## GitHub mobile table column collapse

On a ~390px viewport GitHub renders README tables as `display: block; overflow-x: auto` and auto-sized the first column to ~62px, so CJK labels such as "界面与桌面" wrapped one character per line. The original Markdown table had this defect on the live profile. GitHub's renderer preserves `width` on `<th>`/`<td>` only in raw HTML tables, so the table was converted to HTML with `<th width="132" align="left">`; the label column now stays readable (measured 159px) and the content column wraps instead of the labels collapsing. `&nbsp;` does not help because line breaking is allowed between CJK characters. After any table change, measure cell widths with `getBoundingClientRect` under mobile emulation; a Markdown table cannot carry a column width.

## GitHub theme-aware picture compatibility

A source combining `(prefers-color-scheme: dark)` with `(max-width: 600px)` was rewritten by GitHub's `themed-picture` element, dropping the viewport constraint and allowing a mobile or dark asset to appear in the wrong view. Use separate, theme-only sources. Verify `img.currentSrc` after changing themes, then await `img.decode()` before taking screenshots; `img.complete` alone can still refer to the previous image. Apply viewport emulation within each browser script because the browser runner resets it between calls.
