<h1 align="center">Maxima - Symbolic Math and Graphing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Maxima - computer algebra system, symbolic calculus, wxMaxima notebook, Windows math software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Maxima on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows Install Guide</h2>

<p align="center">
  <a href="https://andrew-liang7300.github.io/maxima/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Maxima

Maxima is a computer algebra system derived from MIT's Macsyma, maintained as free software by the Maxima project. It handles symbolic algebra, calculus, equation solving, and 2D/3D plotting through a command line and the wxMaxima notebook front end.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core |
| RAM | 2 GB | 8 GB |
| GPU | Integrated graphics | DirectX 11 capable GPU |
| Storage | 500 MB free | 2 GB free |
| Lisp runtime | Bundled GCL/CLISP build | SBCL build for large workloads |

## Recipes

### Recipe 1: Differentiate and simplify an expression

Start with a derivative and reduce it in one session.

1. Launch wxMaxima and open a new worksheet.
2. Type `f: x^3*sin(x);` and press Shift+Enter.
3. Enter `diff(f, x);` to differentiate.
4. Run `trigsimp(%);` to reduce the result.

**Gotcha:** `%` refers only to the last output, so re-run the previous line if you insert commands in between.

### Recipe 2: Solve a system of equations numerically

Find roots for equations that resist exact solving.

1. Enter `eq1: x^2 + y^2 = 25;` and `eq2: x - y = 1;`.
2. Call `find_root(x^2 - 4, x, 0, 5);` for a single numeric root.
3. Or use `numer: true; solve([eq1, eq2], [x, y]);` for decimal results.
4. Verify each answer with `subst(`, then `float(`.
​
**Gotcha:** `find_root` needs a bracket where the function changes sign, otherwise it returns an error or misses the root.

### Recipe 3: Plot a function and export the figure

Produce a PNG or PDF of a curve for a report.

1. Enter `plot2d(sin(x)/x, [x, -10, 10]);` to draw the curve.
2. Right-click the plot window and choose Save Image As.
3. Pick PNG or PDF in the file type dropdown.
4. Confirm the export folder and file name.

**Gotcha:** The interactive plot window must stay open during export, closing it discards the rendered image.

### Recipe 4: Expand and factor a polynomial

Use algebra commands to restructure expressions for inspection.

1. Type `p: (x + 1)^5;`.
2. Run `expand(p);` to see all terms.
3. Apply `factor(%);` to return to the compact form.
4. Use `ratsimp` on rational expressions to combine fractions.

**Gotcha:** Factoring over integers differs from factoring over reals, so set `algebraic: true;` when needed.

### Recipe 5: Compute a definite integral step by step

Get both the symbolic antiderivative and the numeric value.

1. Enter `integrate(exp(-x^2), x);` for the antiderivative.
2. Run `integrate(exp(-x^2), x, 0, 1);` for the bounded result.
3. Force a decimal with `float(%);`.
4. Use `quad_qags(exp(-x^2), x, 0, 1);` for numerical quadrature.

**Gotcha:** Maxima returns `sqrt(%pi)/2` style constants symbolically, so apply `float` explicitly for decimals.

### Recipe 6: Save a session as a batch script

Rerun a set of calculations without retyping.
​
1. In wxMaxima choose File > Save As and pick the `.wxm` worksheet type.
2. Alternatively enter `batch("mycalc.mac");` to load a plain script.
3. Use `stringout("out.mac", %);` to write results to a file.
4. Reopen the `.wxm` file later to resume the same notebook.

**Gotcha:** `.mac` scripts run on the command-line `maxima` binary, while `.wxm` files need the wxMaxima GUI front end.

## FAQ

### How do I switch Maxima to a different Lisp backend?
​
Install the SBCL build from the official Windows package if you need faster numerics, then relaunch the executable; the GCL build remains the default.

### Can wxMaxima export equations to LaTeX?
​
Yes. Select the cell or output, then use Edit > Copy as LaTeX, or run `tex(%)` to print LaTeX source for the last result.

### Why does my plot appear blank?

Check that the plotting variable range is valid and that gnuplot is installed with the Windows package, since plot rendering depends on it.

### How do I stop a long-running computation?

Press Ctrl+G in wxMaxima or Ctrl+C in the command line to interrupt the current evaluation without closing the session.

## Notes

Maxima is distributed by the Maxima project under the GNU GPL. Windows installers include wxMaxima and gnuplot. Macsyma is a historical name owned by its respective holders; this page acknowledges the Maxima project and its contributors.

<!-- m:984b848d0f -->
