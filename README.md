# Bailey

Tailstory's mascot, a border collie, as small SVG files that link to each other.

| Folder | Holds |
| --- | --- |
| `parts/` | The only drawn art. |
| `type/` | The wordmark and single letters, outlined. |
| `marks/` | The peek mark and the monograms. |
| `tiles/` | App tiles: a rounded square plus one mark. |
| `lockups/` | A part beside the word. |
| `reference/` | Pairings kept for reference only. |
| `dist/` | Generated, never edited. [`sheet.svg`](dist/sheet.svg) shows everything. |

## Links

Everything outside `parts/` and `type/` only places other files:

```xml
<use href="../parts/tail.svg#art" x="312" y="149" width="935" height="576"/>
```

Design apps and GitHub's preview do not follow these links, so those files look empty there. Chrome follows them when the repo is served (`python -m http.server`).

## Themes

A file that draws sets `fill="currentColor"` once, on its root. A tile's square is `class="ground"`. A theme in `bailey.toml` sets those two colours, and a new theme is a new table.

## Build

```
uv run build.py
```

Rebuilds `dist/`: every file in every theme as a self-contained SVG, plus the PNG sizes in `bailey.toml`. Commit `dist/` with the change that caused it.

## Rules

- One tail: `parts/tail.svg`. Never draw another.
- Each island of ink is one `<path>` with an id. A hole stays in the path it cuts. Left and right are as seen.
- View boxes and placements are whole numbers.
- Cut one shape out of another with a `<mask>` on a `<g>` around the art, as in `marks/t-peek.svg`.
- The letters are Inter Tight ExtraBold outlines (SIL Open Font License, `type/OFL.txt`).
- Never set `color` on a source file's root. It would override the theme.
- No two file names differ only by case (`upper-t.svg`, `lower-t.svg`).

## Adding art

- Trace the drawing, then refit it with as few cubics as hold the shape: a tolerance of 0.3% of each subpath's diagonal, never under 0.25 or over 0.6 units. A looser fit visibly changes the eyes and brows.
- Force a node at each extreme near the edge of the frame. A linked `<use>` clips at the view box.
- Keep new art at the same top left in its frame as the art it replaces, so placements never move.
- A quarter turn is `transform="translate(x y+h) rotate(-90)"` on the `<use>`, with its width and height swapped.
- Give the white rect of a knock-out mask a margin past the art it covers.
- Outline type with kerning on and ligatures off, at -0.04em.
- Before committing, compare the built files with the page Chrome draws from the sources.
