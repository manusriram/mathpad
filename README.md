# Mathpad

A LaTeX scratchpad calculator with a live graph beside it. Type LaTeX, plain math or plain English (limited support) on each line.

## Features

- **Exact algebra**: expand, factor, simplify, solve, integrals, derivatives, limits, series and differential equations, powered by SymPy and Pyodide.
- **Worked steps** for integrals, derivatives, limits, and solutions.
- **Plain English**: `plot sin x from 0 to 2pi`, `20% of 80` or `tangent line to x^2 at x = 1` (limited rule-based understanding).
- **Geometry**: segments, lines, circles, polygons, midpoints, perpendiculars, intersections, tangents, reflections and rotations built on named points; angle, length and area measures.
- **Numeric tools**: $N(\pi, 50)$ for up to 1,000 digits, $\mathrm{findroot}(f, x_0)$ for a root near a guess, and $\mathrm{nintegrate}(f, a, b)$ for a decimal integral with its estimated error.
- **Linear algebra**: matrices, determinants, inverses, RREF, eigenvalues, `lu`, `qr`, `svd`, `gramschmidt`, and animated linear transformations that show eigenvectors.
- **Data**: lists, tables, statistics, regression ($y \sim f(x)$) with residuals, box, dot and histogram plots, Fourier transforms and CSV import
- **Probability**: $X = \mathrm{normal}(0,1)$, $\mathrm{tdist}$, $\mathrm{binomial}$ and $\mathrm{poisson}$, with $P(a < X < b)$ shaded on the graph and draggable
- **Units**: quantities with SI and imperial units, and conversions (`5 mi to km`)
- **Keypad** with three pages: numbers and basic operations, functions and calculus, and letters (lowercase, capitals and Greek)
- **Code blocks**: Python-like code with recursion, events and frame-by-frame physics
- **3D** drawn with WebGL: surfaces, implicit surfaces such as $x^2+y^2+z^2=4$, curves, points and vector fields, with lighting and transparency.
- **Graphing**: 2D (Cartesian, polar, log grids), complex domain coloring, vector and slope fields, and heat and wave equations
- **Sliders** for any free variable, with play/animate and draggable points
- **Line styles**: the gear above the lines allows choice of color, dashes, thickness, opacity and label.
- **Graph settings**: Fit shows everything at once; the graph settings set the range, label and step of each axis, the type of grid (Cartesian, polar or log), minor gridlines, axis numbers, arrows, aspect ratio and reverse contrast.
- **Lines and sheets**: folders, drag-to-reorder and multi-select for lines, an Undo button after deleting, and version history for the last 20 versions of each sheet.
- **Search**: Ctrl+K (⌘K) finds actions, functions, sheets, examples and help. Function names are also suggested through autocomplete and autocorrect.
- **Tables** you can navigate through with the keyboard
- **Export**: LaTeX, TikZ, SVG, GIF, video, standalone pages, PNG
- **Phones**: the lines are a sheet you drag up or down over the graph; keypad pages swipe

## Typing: Visual or LaTeX

The button at the top switches how you type. **Edit `<LaTeX>`** / **Edit visually** under a line switches that line. Each line is stored as LaTeX regardless.

- **Visual** built on [MathLive](https://mathlive.io). `/` makes a fraction, `^` a power and `_` a subscript, and brackets close themselves. Typed words turn into math: Greek letters (`theta`, `Omega`), functions (`sin`, `solve`), `sqrt`, `int`, `sum`, `prod`, `lim`, and `>=` or `!=` into $\ge$ and $\ne$. A backslash begins a LaTeX command.
- **LaTeX**: the line's source is edited directly.

## Run

Mathpad is a single self-contained HTML file with no build step.

- Open `index.html` in a modern browser, or
- Serve the folder locally:

  ```bash
  python3 -m http.server 8000
  ```

  then visit http://localhost:8000.

Mathpad requires an internet connection to load [KaTeX](https://katex.org), [MathLive](https://mathlive.io) and [Pyodide](https://pyodide.org) from the jsDelivr CDN. Without MathLive, LaTeX typing is used. Sheets and the snippet library are saved in the browser's `localStorage`.

## License

[MIT](LICENSE)
