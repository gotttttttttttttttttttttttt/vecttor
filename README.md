# Vector Operations — A Visual Guide

A single-page, interactive reference for the vectors unit, built with plain HTML, CSS
and JavaScript. No build step, no dependencies, no framework.

## Running it

**Easiest:** double-click `index.html` — it opens straight in any browser.

**In VS Code:** install the *Live Server* extension, right-click `index.html`
→ "Open with Live Server". (Live Server just gives you auto-reload while you edit;
the page works fine opened directly too.)

**Or from a terminal:**
```
python3 -m http.server 8000
```
then visit http://localhost:8000

## Contents

| Section | Topic |
|---|---|
| 01 | Vector representation & direction |
| 02 | Vector addition — parallelogram, polygon, sine/cosine laws, component method |
| 03 | Vector subtraction |
| 04 | Vector multiplication — scalar multiple, dot product, cross product |
| 05 | Vectors in space (3D) |
| — | Self-check quiz and one-page formula summary |

## How the file is organised

Everything lives in `index.html`:

1. `<style>` block — design tokens are CSS custom properties in `:root`
   (`--rg-900` … `--rg-050` are the royal greens, `--gold` is the accent).
   Change those variables to re-theme the whole page.
2. The page markup, one `<section class="sec">` per topic.
3. Two `<script>` blocks:
   - **Script 1** — the shared canvas library (`stage()` for 2D diagrams,
     `stage3d()` for the rotatable 3D ones, plus arrow/grid/label helpers),
     exported on `window.__VG`, followed by demos 1–3.
   - **Script 2** — demos 4–10, the tab logic, scrollspy, bottom navigation
     and the quiz.

Every diagram is drawn live on `<canvas>` — there are no image files to keep
track of. To add a new 2D diagram, call `stage('your-canvas-id', {layout, draw,
handles, onDrag})`.

## Internet access

The page only reaches the network for the Google Fonts stylesheet
(Fraunces, Inter, JetBrains Mono). Offline it falls back to system fonts and
everything else still works.
