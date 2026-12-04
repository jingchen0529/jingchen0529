# Profile design

The profile uses native GitHub Markdown with a single repository-hosted banner. The banner's warm orange and deep blue echo the existing avatar. Content follows identity → selected projects → practical tools → attributed open-source exploration.

## Visual tokens

| Token | Light | Dark |
| --- | --- | --- |
| Banner surface | `#f4f0e9` | `#142132` |
| Banner text | `#213349` | `#f4eee4` |
| Flow line | `#b84c2c` | `#f2a077` |

The banner is a 1120 × 360 SVG with Manrope lettering converted to paths (font license in `assets/OFL-Manrope.txt`). GitHub owns body typography, links, spacing and tables. SVGs contain no script, animation or external resource dependency.

Use a `<picture>` with separate `prefers-color-scheme: dark` and `prefers-color-scheme: light` sources and a light fallback. GitHub's `themed-picture` element rewrites these media attributes; do not combine theme and viewport conditions. The same compact composition scales to mobile.

## Content

- Lead with verifiable work, not badges or externally rendered statistics.
- Explain each featured project's purpose, core capabilities and stack.
- Keep product name `ticket-lens` and repository name `showVisit` discoverable together.
- Identify forks and link their upstream authors.
- Preserve GitHub's native contribution graph below the profile.

## References

- https://github.com/stefanjudis — one distinctive banner and a clear introduction.
- https://github.com/t3dotgg — projects described by what they do.
- https://github.com/antfu — restrained navigation and hierarchy.
- https://github.com/jbranchaud — repository-hosted assets and theme-aware pictures.
