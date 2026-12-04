# Error prevention log

## GitHub theme-aware picture compatibility

A source combining `(prefers-color-scheme: dark)` with `(max-width: 600px)` was rewritten by GitHub's `themed-picture` element, dropping the viewport constraint and allowing a mobile or dark asset to appear in the wrong view. Use separate, theme-only sources. Verify `img.currentSrc` after changing themes, then await `img.decode()` before taking screenshots; `img.complete` alone can still refer to the previous image. Apply viewport emulation within each browser script because the browser runner resets it between calls.
