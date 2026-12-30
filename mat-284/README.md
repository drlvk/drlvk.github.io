# MAT 284 lecture notes

Static HTML lecture notes. No build step — edit a file, commit, push.

## Files

| File | What it is |
|---|---|
| `notes.css` | Shared stylesheet. Colors, type, and every layout pattern. |
| `notes.js` | Shared behavior: MathJax config, collapsible solutions, print handling. |
| `_template.html` | Starting point for a new lecture, with one example of each pattern. |
| `favicon.svg` | Tab icon: an integral sign in pen red. Carries its own dark-mode variant. |
| `favicon.ico` | Same mark at 16/32/48 px, for browsers that don't take SVG icons. |
| `apple-touch-icon.png` | 180×180, full bleed, for iOS home screens. |
| `index.html` | Grade calculator. As `index.html`, it is also the page at the site root. |
| `style.css` | Calculator stylesheet: the palette and type of `notes.css`, kept separate. |
| `script.js` | Calculator logic. Weights, exam dates, and the letter scale for the semester are in the `COURSE` block at the top; the form is built from it. |

Every `href` in these pages is relative, which is what makes the site work at
`user.github.io/repo/` as well as at a domain root. Don't switch the icon links
to `/favicon.svg` — on a project site that resolves to the wrong place.
| `mat284-aug24-section-1-1-part-1.html` | Aug 24 — Linear equations and interval notation |
| `mat284-aug26-section-1-1-part-2.html` | Aug 26 — Linear inequalities and applications |
| `mat284-aug28-section-1-1-part-3.html` | Aug 28 — More applications of linear equations and inequalities |
| `mat284-aug31-section-a-7.html` | Aug 31 — Quadratic equations (Appendix A.7) |
| `mat284-sep02-section-1-2-part-1.html` | Sep 2 — Graphs and lines |
| `mat284-sep04-section-1-2-part-2.html` | Sep 4 — Applications of linear equations |
| `mat284-sep09-section-2-1.html` | Sep 9 — Functions |
| `mat284-sep11-sections-2-2-and-2-4.html` | Sep 11 — Elementary, polynomial, and rational functions |
| `mat284-sep14-exam-1-review.html` | Sep 14 — Review for Exam 1 |
| `mat284-sep18-section-2-5.html` | Sep 18 — Exponential functions |
| `mat284-sep21-section-2-6-part-1.html` | Sep 21 — Logarithmic functions |
| `mat284-sep23-section-2-6-part-2.html` | Sep 23 — Properties of logarithms |
| `mat284-sep25-section-9-1.html` | Sep 25 — Limits and one-sided limits |
| `mat284-sep28-section-9-2.html` | Sep 28 — Infinite limits and limits at infinity |
| `mat284-sep30-section-9-3.html` | Sep 30 — Continuity |
| `mat284-oct02-exam-2-review.html` | Oct 2 — Review for Exam 2 |
| `mat284-oct07-section-9-4.html` | Oct 7 — The derivative |
| `mat284-oct09-section-9-5.html` | Oct 9 — Basic rules for derivatives |
| `mat284-oct14-section-9-7.html` | Oct 14 — Marginal analysis |
| `mat284-oct16-section-10-2.html` | Oct 16 — Derivatives of exponential and logarithmic functions |
| `mat284-oct19-section-10-3-part-1.html` | Oct 19 — The product rule |
| `mat284-oct21-section-10-3-part-2.html` | Oct 21 — The quotient rule |
| `mat284-oct23-exam-3-review.html` | Oct 23 — Review for Exam 3 |
| `mat284-oct28-section-10-4.html` | Oct 28 — The chain rule |
| `mat284-oct30-section-10-4-part-2.html` | Oct 30 — The chain rule, continued |
| `mat284-nov02-section-10-7.html` | Nov 2 — Elasticity of demand |
| `mat284-nov04-section-11-1.html` | Nov 4 — First derivative and graphs |
| `mat284-nov06-section-11-1-part-2.html` | Nov 6 — First derivative and graphs, continued |
| `mat284-nov09-section-11-2.html` | Nov 9 — Second derivative and graphs |
| `mat284-nov11-section-11-2-part-2.html` | Nov 11 — Second derivative and graphs, continued |
| `mat284-nov13-exam-4-review.html` | Nov 13 — Review for Exam 4 |
| `mat284-nov18-section-11-5.html` | Nov 18 — Second derivative test and absolute extrema |
| `mat284-nov20-section-11-6.html` | Nov 20 — Optimization |
| `mat284-nov30-section-11-6-part-2.html` | Nov 30 — Optimization, part 2 |
| `mat284-dec02-section-12-1-part-1.html` | Dec 2 — Indefinite integrals |
| `mat284-dec04-section-12-1-part-2.html` | Dec 4 — Finding the constant of integration |
| `mat284-dec07-final-exam-review.html` | Dec 7 — Review for the final exam |

## Adding a lecture

Copy `_template.html`, rename it `mat284-MONTHDAY-topic.html`, and fill in the
masthead, the `<nav>` links, and the sections. The six lines in the `<head>` —
three icon links, the stylesheet, and the two scripts — stay as they are.

Three rules that are easy to break:

1. **Every `<details class="sol">` needs the `open` attribute in the markup.**
   `notes.js` collapses them after MathJax typesets. Solutions that start
   closed get measured while hidden, and the math can render at the wrong size.
2. **Don't use `$` as a math delimiter.** These notes are full of dollar
   amounts. Inline math is `\( ... \)`, display math is `\[ ... \]`.
3. **A `<li>` in a `.ledger` holds exactly two spans, `.step` and `.work`.**
   The ledger is a CSS grid, so a stray word or a third element becomes its own
   grid item and wraps into the narrow step column. Anything extra goes inside
   `.work`. (`.checklist` used to have the same trap and no longer does.)

## Figures

Diagrams are inline SVG inside a `<figure class="fig">`, with a `<figcaption>`:

```html
<figure class="fig">
  <svg viewBox="0 0 380 270" role="img" aria-label="Describe the picture">
    <path class="axis" d="..."/>
    <path class="curve" d="..."/>
    <circle class="dot" cx="270" cy="95" r="4.2"/>
    <text class="label-key" x="280" y="86">(5, 2)</text>
  </svg>
  <figcaption>What the picture shows.</figcaption>
</figure>
```

Two rules here as well:

1. **Never put a `fill` or `stroke` attribute in the markup.** Use the classes
   in section 9 of `notes.css` — `axis`, `grid`, `curve`, `curve-2`, `helper`,
   `dot`, `hole`, `band`, `box`, `mark`, `label`, `label-soft`, `label-key`.
   That is what keeps figures on the palette and working in dark mode.
   `dot` and `hole` are the filled and open endpoints of an interval, `band` is
   the shaded stretch between them, and `box` is a labeled node in a diagram.
   Text inside a flowchart node is `node`; an outcome node's text is `node-key`,
   which prints in the answer color. `box` works on `<polygon>` too, for the
   decision diamonds.
   For an exponent or a log base in a label, set a second `<text>` just after
   the base text, with class `sup` (above the baseline) or `sub` (below it).
   Don't use `<tspan>`: the flow positioning is right per spec but renders
   inconsistently outside browsers, so it can't be checked.
2. **Give the `<svg>` a `viewBox` and no `width` or `height`.** It scales to the
   text column. A portrait figure also wants `class="fig fig-narrow"`, or a tall
   viewBox will stretch to the full column width.

Stroke widths are in user units, so keep every figure's `viewBox` on roughly
the same scale or the line weights won't match between figures.

Inside a `<text>` element, write special characters as literal UTF-8 — `−`
(U+2212), `≤`, `∞` — not as HTML entities like `&minus;`. The entity does work
in the browser, because inline SVG is parsed by the HTML parser, but it breaks
the moment a figure is opened as a standalone `.svg` file, where only the five
XML entities exist. The prose outside the figures can use entities freely.

An `aria-label` on the `<svg>` is not optional. It is the only thing a screen
reader gets, and the `figcaption` should carry the point of the picture rather
than just naming it.

## Changing the design

Edit `notes.css`. The palette and type scale are in the `:root` block at the
top; nothing below it hardcodes a color.

Every text color clears WCAG AAA (7:1) against both the page background and the
white cards. If you swap a color, check the new ratio before committing —
students read this on phones in bad light.

## Cache

GitHub Pages serves CSS with a long cache lifetime, so students who have
already loaded a page may keep the old stylesheet after you edit it. If a
design change needs to reach them immediately, bump a version string in every
page:

```html
<link rel="stylesheet" href="notes.css?v=2">
```

## External dependencies

MathJax loads from cdnjs and the fonts from Google Fonts, both over https. On a
network that blocks either, the page still reads — the math falls back to raw
TeX and the type falls back to Georgia and Arial Narrow.
