# CSS Synopsis: SVG, Resets, Units, Text and Fonts

Foundations for beginners, chosen by the criterion "what actually matters in 2026".
Each chapter has the **essential rules**, an **example**, and a **Go deeper** block with links to open only when you need the detail.

## Contents

1. [SVG](#1-svg)
2. [Default styles and resets](#2-default-styles-and-resets)
3. [CSS units](#3-css-units)
4. [Text and typography](#4-text-and-typography)
5. [Web fonts](#5-web-fonts)
6. [Starter stylesheet](#6-starter-stylesheet)
7. [Source map](#7-source-map)

---

## 1. SVG

### Essential rules

**1. What it is.** SVG (Scalable Vector Graphics) is an image described with formulas rather than pixels. It scales infinitely without losing sharpness and the file stays small. Its code is XML, so it is readable and editable like HTML.

- Good for: icons, logos, charts, simple illustrations, patterns.
- Not good for: photos or complex textures (use JPG/WebP).

**2. Two ways to add it.**

| Method | How | Pros | Cons |
|---|---|---|---|
| Linked | `<img src="icon.svg" alt="...">` or `background-image` | Simple, clean, cacheable | You can't style it from outside with CSS/JS |
| Inline | Paste `<svg>…</svg>` into the HTML | Style it with CSS/JS (hover, colors, animations) | Heavier HTML, no caching |

Rule of thumb: **linked by default, inline only when you need to change it from CSS/JS**.

**3. `viewBox`: the key concept.** It defines an internal coordinate system: `viewBox="x y width height"`. Thanks to it, the SVG scales along with its container. Without a `viewBox`, coordinates are absolute pixels and, if you shrink the SVG, the drawing gets cropped.

- The first two numbers choose *which part* of the canvas you look at.
- The last two choose *how much* of it you see (effectively the zoom).
- In practice you keep these values fixed and set the real size with `width`/`height` or CSS.

```html
<svg viewBox="0 0 300 220" width="300">
  <circle cx="150" cy="110" r="60" fill="none" stroke="gold" stroke-width="10" />
</svg>
```

**4. Basic shapes.**

| Element | Main attributes |
|---|---|
| `<line>` | `x1 y1 x2 y2` (start and end point) |
| `<rect>` | `x y width height` (+ `rx ry` for rounded corners) |
| `<circle>` | `cx cy r` (center and radius) |
| `<ellipse>` | `cx cy rx ry` |
| `<polygon>` | `points="x,y x,y x,y"` (joins the points and closes the shape) |
| `<path>` | `d="..."` (curves and complex shapes, see Go deeper) |
| `<text>` | text inside the SVG |

**5. Color: `fill` and `stroke`.**

- `fill` colors the inside, `stroke` the outline, `stroke-width` the thickness.
- A `<line>` without `stroke` is **invisible**.
- The outline is centered on the shape's edge; you can't make it go only inside or only outside.
- A `<rect>` or `<circle>` with width/radius 0 disappears completely.
- These attributes are also **CSS properties**, so you can change them in CSS and animate them with `transition`:

```css
circle { fill: hotpink; transition: r 400ms; }
button:hover circle { r: 50px; }
```

**6. Small practical tips.**

- Write `points` on multiple lines: it's far more readable and server compression cancels the extra weight.
- For icons use `fill="currentColor"`: the icon takes the color of the surrounding text.
- If the SVG is purely decorative, add `aria-hidden="true"`; if it carries meaning, give it a text alternative.
- Prefer SVG over icon fonts (web.dev recommends this for accessibility and to avoid layout shift).
- Design tools often export everything as a single `<path>`, which is hard to animate piece by piece.

### Go deeper

- Stroke animation (`stroke-dasharray`, `stroke-dashoffset`, the "draws itself" effect): [Josh Comeau, A Friendly Introduction to SVG](https://www.joshwcomeau.com/svg/friendly-introduction-to-svg/)
- The `<path>` element and curves: [Josh Comeau, An Interactive Guide to SVG Paths](https://www.joshwcomeau.com/svg/interactive-guide-to-paths/)
- Full list of elements: [MDN, SVG elements](https://developer.mozilla.org/en-US/docs/Web/SVG/Element)
- Styling SVG with CSS: [CSS-Tricks, SVG properties and CSS](https://css-tricks.com/svg-properties-and-css/)
- SVG icon libraries: [Material icons](https://fonts.google.com/icons), [Feather icons](https://feathericons.com/)

---

## 2. Default styles and resets

### Essential rules

**1. Defaults exist.** Every browser applies a *user-agent stylesheet*: that's why an `<h1>` is big and bold, links are blue and underlined, and `<p>` has margins. Rules can differ slightly between browsers (for example, a
