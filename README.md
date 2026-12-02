<div align="center">

# troydavis.me

**A terminal interface, set on paper.**

The personal site of Troy Davis, a CS + math student at UT Austin.

[![Live site](https://img.shields.io/badge/live-troydavis.me-bf5700?style=flat-square)](https://troydavis.me)
![HTML](https://img.shields.io/badge/HTML-plain-333?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-one_stylesheet-333?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JS-no_framework-333?style=flat-square&logo=javascript&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/deployed_on-Vercel-000?style=flat-square&logo=vercel&logoColor=white)

<a href="https://troydavis.me"><img src="assets/og.png" alt="troydavis.me preview" width="720"></a>

</div>

---

## Overview

A small personal site built like a terminal app, using plain HTML, CSS and JavaScript.
It has **no framework, no build step and no dependencies**: one stylesheet, one
script and IBM Plex Mono. Vercel serves the repo root as-is.

- **Keyboard first, never keyboard only.** Use `j`/`k` to move, `enter` to open, `1`–`4` to jump between sections and `?` for help. Mouse, touch, Tab and screen readers can reach everything too.
- **A real command prompt.** Press `:` for a shell with `cd`, `open`, `ls`, `theme` and `help`, plus tab completion, a completion menu and history.
- **Light and dark themes** that load with no flash of the wrong theme, and a fully styled page without JS.
- **Everything on a character grid.** Every aligned element sits on `ch`-based CSS grids.

## Quick start

```sh
git clone https://github.com/Troydavis06/troydavis.me.git
cd troydavis.me
python -m http.server 8000      # open http://localhost:8000
```

You can also open `index.html` directly. `site.js` is a classic script rather
than a module, so `file://` keeps working.

### Tests

```sh
node test/keys.test.js          # behaviour tests, zero dependencies
```

## Keyboard

| Key | Action | | Command | Action |
| --- | --- | --- | --- | --- |
| `j` / `k` | move down / up | | `cd <section>` | go to about, log, work, contact, `~` |
| `enter` | open selected | | `open <project>` | open a project |
| `g` / `G` | top / bottom | | `ls` | list what you can `cd` into |
| `1` – `4` | jump to section | | `theme [light\|dark]` | toggle or set the theme |
| `t` | toggle theme | | `help` | show the key list |
| `c` | copy email | | `tab` | complete the current word |
| `?` | key list | | `↑` / `↓` | menu selection, or history |
| `:` | focus the prompt | | `esc` | close the menu, then clear the line |

The prompt is hidden on coarse pointers, where there's no physical keyboard.
Everything it does can also be done by clicking.

## Project structure

```
.
├── index.html          the site
├── css/main.css        every style: tokens, both themes, all components
├── js/site.js          theme, scroll-spy, clipboard, help dialog, key nav, prompt
├── test/keys.test.js   behaviour tests for site.js
├── writing/            finished articles, not yet linked from the front page
├── resume.html         placeholder
├── assets/             favicon, apple touch icon, og card
├── albums.html         older page, unlinked but still reachable by URL
└── instacleanser/      separate hosted site (do not touch)
```

## Contributing to the site

### Adding a project

1. Copy an existing `<article class="work">` in `index.html`.
2. Keep `data-nav tabindex="-1"` so it joins the `j`/`k` cycle.
3. Set `data-nav-href` to a URL that one of the card's visible links also uses.
4. Add a `work__meta` line (`year · tech · status`) and a `work__lead` span for the dotted leader.
5. Add it to `PROJECTS` in `js/site.js` so `open <name>` finds it.

### Adding a section

Adding a section touches **five places**:

1. `index.html`
2. the topbar nav
3. `SECTIONS` in `site.js` (which also drives the `1`–`4` keys)
4. `DESTS` / `DEST_NAMES`
5. the help dialog

`test/keys.test.js` will catch the `site.js` half if you forget.

## Design constraints

<details>
<summary><b>Things that will bite you</b> (click to expand)</summary>

<br>

Most of these look like arbitrary style choices until they break.

#### The font has no box-drawing characters
IBM Plex Mono's latin subset covers `U+0000–00FF`, `U+2000–206F` and a short
list of singletons. It does **not** cover `U+2500–257F` (`┌ ─ │`), `U+2580–259F`
(block elements) or `→` (`U+2192`). Those characters fall back per glyph to
another font with a different advance width, which breaks the grid and renders
as tofu on Android. Because of that:

- the panes are drawn with CSS borders,
- the corner ticks are gradient slivers on a pseudo-element,
- the blinking cursor is a styled box,
- and arrows are written `->` in ASCII.

`↑` and `↓` are safe, since they're explicit singletons in the subset. Check
new copy against that range.

#### `1ch` is exactly `0.6em`
This was checked against the TTF and in the browser, and it holds at every
weight. Every aligned element is a CSS grid with `ch` tracks, and the grid only
lines up if you:

- set `font-size` on the grid *container*, never on individual cells;
- use a **length** for `line-height` (`1.5rem`), never a ratio. A ratio
  multiplies again by each cell's own font-size, so a 13px cell in a 15px block
  gets a 20.8px line and drifts off the baseline;
- never use `letter-spacing` inside a `ch` grid, because `1ch` is the advance
  *without* tracking;
- use `minmax(0, 1fr)` for any value track. A bare `1fr` has
  `min-width: auto`, so one long unbreakable token (an email, a URL) can push
  the grid past the viewport.

#### Sections must not have `padding-top`
`scrollIntoView` targets the border box, so top padding becomes dead space above
the heading after a jump. Uneven padding also lands each section at a different
height. Spacing comes from the preceding block's `padding-bottom`.

#### Selecting a section is a keyboard-only concept
Sections carry `tabindex="-1"` so a screen reader announces a jump to one. That
also means a click anywhere inside a section focuses it. So sections paint no
focus style at all, and `site.js` sets `[data-selected]` on them only while it
is moving focus itself (the `programmaticFocus` flag). Cards and log rows are
small, deliberate targets, so they still show focus normally.

#### Burnt orange fails contrast at text size
`#bf5700` is 4.07:1 on paper. It's kept as `--brand` for large type and
non-text marks, where it clears the 3:1 threshold. Anything at text size
(links, labels, focus rings) uses `--accent` (`#a34700`, 5.38:1).

#### Themes never appear in the CSS
An inline script in `<head>` picks a concrete `data-theme` before first paint,
checking `localStorage` first and then the system preference. The stylesheet
holds exactly two color blocks and no `prefers-color-scheme`. The script must
stay synchronous and inline, because deferring it causes a visible flash of the
wrong theme.

#### The keyboard layer is an enhancement
Mouse, touch, Tab and screen readers can reach everything the keyboard layer
reaches. In particular, a card's `data-nav-href` must always point to a place
that a visible link inside that card also goes.

#### `--radius` is `0` and stays `0`

</details>

## History

The previous hero was a WebGL "hook 'em horns" hand: a signed distance field of
smooth-min blended capsules, meshed with marching tetrahedra and rendered as a
drifting plexus of 860 points. It never shipped. It's preserved at a tag:

```sh
git show sphere-hand-v1:js/sphere.js
```

---

<div align="center">
<sub>Set in IBM Plex Mono · no framework · © 2026 Troy Davis</sub>
</div>
