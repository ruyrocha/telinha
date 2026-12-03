# telinha

A browser engine that fits in a tab :)

## What?

`telinha` is an HTML and CSS layout engine written from scratch in Rust,
compiled to WebAssembly, that renders pages into a `<canvas>` inside a real
browser. It has its own spec-compliant HTML parser, CSS parser and cascade,
layout, font parsing and text shaping, and painting.

The host app is written in TypeScript: an address bar for saved pages, and a
devtools panel that shows the DOM, the computed styles and the box tree, and
highlights which rule put each box where it is.

## Why?

`tab-lab` and `weebsd` put whole systems inside a browser tab. `telinha` puts a
browser inside a browser tab, and lets you step through exactly why a box ended
up where it did.

## Hardcore feature

Layout, for real:

- Block and inline formatting contexts with line breaking, floats, margin
  collapsing and positioned elements
- Flexbox and CSS Grid, including auto-placement and intrinsic sizing
- Its own OpenType font parser and a shaper for Latin text with kerning and
  ligatures
- Incremental relayout: changing one style recomputes only the boxes that depend
  on it

## Verifiable

- 100% of html5lib-tests tree-construction tests pass.
- At least 80% of web-platform-tests reftests in `css-flexbox` and `css-grid`
  pass, and at least 70% in `CSS2`, with the run published per commit.
- A fixed set of 50 real pages, saved offline, renders within a 2% pixel
  difference of headless Chrome at the same viewport.
- Changing one element's width on a 10,000-node page relays out in under 16 ms
  in the browser.

## Scope

About 6 weeks: HTML and CSS parsing; cascade and box tree; block and inline
layout; fonts and text; flexbox and grid; painting, incremental layout and WPT
runs; devtools panel.
