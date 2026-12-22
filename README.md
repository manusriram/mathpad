# Mathpad

A LaTeX scratchpad calculator with a live graph beside it. Type LaTeX or plain math on each line and it renders as you type.

## Features

- **Exact algebra with steps**: expand, factor, simplify, solve, integrals, limits, series and differential equations, powered by SymPy running in the browser through Pyodide
- **Numeric tools**: `N(\pi, 50)` for up to 1,000 digits, `findroot(f, x0)` for a root near a guess, and `nintegrate(f, a, b)` for a decimal integral with its estimated error
- **Linear algebra**: matrices, determinants, inverses, RREF, eigenvalues, `lu`, `qr`, `svd`, `gramschmidt`, and animated linear transformations that show the eigenvectors. In the visual editor, drag the dot on a matrix's corner (or press Ctrl+Shift+arrow) to add or remove rows and columns; empty entries count as 0
- **Data**: lists, tables, statistics, regression (`y ~ m x + b`) with residuals, box, dot and histogram plots, Fourier transforms and CSV import
- **Probability**: `X = normal(0,1)`, `tdist`, `binomial` and `poisson`, with `P(a < X < b)` shaded on the graph and draggable
- **Units**: quantities with SI and imperial units, plus conversions (`5 mi to km`)
- **Percentages**: `50%` is 0.5, and `20\% \cdot 80` is 16
- **Keypad** with three pages: numbers and basic operations, functions and calculus (with the RAD/DEG switch), and letters (with capitals and Greek)
- **Code blocks**: Python-like code with recursion, events and frame-by-frame physics
- **Graphing**: 2D (Cartesian, polar, log grids), 3D surfaces, complex domain coloring, vector and slope fields, and heat and wave equations
- **Sliders** for any free variable, with play/animate, and draggable points: dragging `P = (a, b)` moves the sliders `a` and `b`
- **Line styles**: the gear above the lines turns on colors mode, where clicking a line's dot picks its color, dashes, thickness, opacity and label. The « button hides the lines to show only the graph
- **Graph settings**: Fit shows everything at once; the wrench sets exact ranges, axis names, π ticks, grid, axes and aspect ratio
- **Folders**, drag-to-reorder and multi-select for lines, an Undo button after deleting, and the last 20 versions of each sheet
- **Search**: Ctrl+K (⌘K) finds actions, functions, sheets, examples and help. Function names complete as you type, and misspelled ones get a suggested fix
- **Tables** you can move through with the keyboard: Tab and Shift+Tab move between cells, and Backspace in an empty cell steps back (or deletes an empty row)
- **Export**: LaTeX, TikZ, SVG, GIF, video and standalone interactive pages, plus any line as a PNG
- **Phones**: the lines are a sheet you drag up or down over the graph, and the keypad pages swipe

## Typing: Visual or LaTeX

The button at the top switches how you type, and **Edit LaTeX** / **Edit visually** under a line switches just that line. Every line is stored as LaTeX either way, so switching loses nothing.

- **Visual** (the default, like Desmos), built on [MathLive](https://mathlive.io): `/` makes a fraction, `^` a power and `_` a subscript, and brackets close themselves. Words turn into math as you type: Greek letters (`theta`, `Omega`), functions (`sin`, `solve`), `sqrt`, `int`, `sum`, `prod`, `lim`, and `>=` or `!=` into ≥ and ≠. A backslash starts a LaTeX command.
- **LaTeX**: you edit each line's source directly.

## Running it

Mathpad is a single self-contained HTML file with no build step.

- Open `index.html` in a modern browser, or
- Serve the folder locally:

  ```bash
  python3 -m http.server 8000
  ```

  then visit http://localhost:8000.

It needs an internet connection to load [KaTeX](https://katex.org), [MathLive](https://mathlive.io) and [Pyodide](https://pyodide.org) from the jsDelivr CDN. Without MathLive it falls back to LaTeX typing. Sheets and the snippet library are saved in the browser's `localStorage`.

## License

[MIT](LICENSE)
