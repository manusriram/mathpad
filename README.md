# Mathpad

A LaTeX scratchpad calculator with a live graph beside it. Type LaTeX or plain math on each line and it renders as you type.

## Features

- **Exact algebra with steps**: expand, factor, simplify, solve, integrals, limits, series and differential equations, powered by SymPy running in the browser through Pyodide
- **Linear algebra**: matrices, determinants, inverses, RREF, eigenvalues and animated linear transformations
- **Data**: lists, tables, statistics, regression (`y ~ m x + b`), Fourier transforms and CSV import
- **Units**: quantities with SI and imperial units, plus conversions (`5 mi to km`)
- **Percentages**: `50%` is 0.5, and `20\% \cdot 80` is 16
- **Keypad** with three pages: numbers and basic operations, functions and calculus, and letters (with capitals and Greek)
- **Code blocks**: Python-like code with recursion, events and frame-by-frame physics
- **Graphing**: 2D (Cartesian, polar, log grids), 3D surfaces, complex domain coloring, vector and slope fields, and heat and wave equations
- **Sliders** for any free variable, with play/animate
- **Tables** you can move through with the keyboard: Tab and Shift+Tab move between cells, and Backspace in an empty cell steps back (or deletes an empty row)
- **Export**: LaTeX, TikZ, SVG, GIF, video and standalone interactive pages

## Running it

Mathpad is a single self-contained HTML file with no build step.

- Open `index.html` in a modern browser, or
- Serve the folder locally:

  ```bash
  python3 -m http.server 8000
  ```

  then visit http://localhost:8000.

It needs an internet connection to load [KaTeX](https://katex.org) and [Pyodide](https://pyodide.org) from the jsDelivr CDN. Sheets and the snippet library are saved in the browser's `localStorage`.

## License

[MIT](LICENSE)
