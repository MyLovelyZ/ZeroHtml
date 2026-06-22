# Portfolio — one file of vanilla JavaScript

A fully responsive, feature-rich portfolio site built with **no HTML markup and no CSS**.
Everything ships in a single `main.js` (~10,100 lines).

## The constraints

- `index.html` contains only `<head>`, `<body>`, and one `<script src="main.js">`.
- **Every** DOM node is created with `document.createElement` — no HTML markup.
- **Every** style is applied through the `element.style` CSSOM from JS — no `.css` file, no `<style>` block, no classes.
- Even `<meta>` tags, `<title>`, and the favicon are generated in JS.
- Responsiveness is a **JS breakpoint engine** (resize-driven), not `@media` queries.
- Interactions/animation use JS event listeners, `IntersectionObserver`, `requestAnimationFrame`, and `<canvas>` — no `:hover`, no `@keyframes`.

## Run it

Open `index.html` in a browser. No build step, no dependencies.

```bash
npx serve .   # or just double-click index.html
```

## What's inside `main.js`

It's authored as self-contained modules (IIFEs) concatenated in dependency order,
all hanging off one global, `App`:

| Module | Responsibility |
|--------|----------------|
| `core` | DOM factory, CSSOM helpers, reactive state/signals, event bus, breakpoint engine, storage |
| `easing` | Easing functions, cubic-bezier solver, spring physics |
| `animate` | rAF ticker, tween engine, timelines, scroll/reveal, count-up, typewriter |
| `icons` | SVG icon library (180+ icons, built as real DOM) |
| `theme` | Design tokens + 5 switchable themes (dark + light) |
| `data` | All site content (profile, projects, posts, experience, etc.) |
| `components` | Buttons, cards, modals, toasts, tabs, accordion, carousel, forms… (37) |
| `charts` | SVG donut, bars, line, radar, heatmap, gauge |
| `widgets` | Code window, terminal, dashboards, comparison slider |
| `backgrounds` | 8 animated canvas backgrounds (particles, blobs, flow field…) |
| `effects` | Confetti, text scramble, split reveal, odometer, pointer trail |
| `sound` | Optional synthesized UI sounds (Web Audio, off by default) |
| `a11y` | Skip link, focus rings, keyboard shortcuts, command palette (⌘K) |
| `perf` | FPS meter, reduced-motion + connection awareness |
| `sections` | All 25 page sections |
| `router` | Hash routing + scroll sync |
| `app` | Boot & orchestration |

## Sections

Hero · Tech marquee · About · Stats · Skills · Services · Process · Dashboard ·
Projects (filterable, with detail modals) · Open-source activity · Experience ·
Recognition · Now · Testimonials · Pricing · Clients · Blog · Interests · FAQ · Contact · Footer

## Keyboard shortcuts

`⌘/Ctrl+K` command palette · `T` theme panel · `D` dark/light · `B` cycle background ·
`F` FPS meter · `G then H/W/C` jump to section · `?` shortcut help

## Customize

Open `main.js` and edit the **`data`** module near the top (profile, projects, posts,
socials, email) and the **`theme`** module (colors, type scale, spacing). Nothing else
needs to change.
