<p align="center"><sub><a href="README.md">Русский</a> · <b>English</b></sub></p>

# cpp-spreadsheet

[![CI](https://github.com/Shikaree68/cpp-spreadsheet/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/cpp-spreadsheet/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A GUI-less spreadsheet core in **C++17**: cells, formulas, dependencies and
value evaluation. The formula parser is built with **ANTLR4**.

## Features

- Cell addressing from `A1` to `XFD16384`.
- Arithmetic `+`, `-`, `*`, `/`, parentheses and unary minus.
- References to other cells with recalculation of dependants.
- Cached results with cache invalidation when cells change.
- Circular dependency detection.
- `#DIV/0!`, `#REF!`, `#VALUE!` error values.
- Text escaping with an apostrophe: `'=text` stays text.
- Printing cell values or source text, plus printable-area calculation.
- A bundled test suite executed by the binary.

## Formulas

```text
=1 + 2 * 3
=(A1 + B2) / 2
=-C3 + 10
```

An empty cell is treated as zero. A text cell containing a number is used as a
number.

## Build

Requirements:

- CMake 3.8+ and a C++17 compiler;
- Java (JRE) to run the ANTLR generator.

The ANTLR JAR and runtime are already vendored in the repository.

```bash
cd spreadsheet
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DANTLR_BUILD_CPP_TESTS=OFF
cmake --build build -j
```

`ANTLR_BUILD_CPP_TESTS=OFF` disables the ANTLR runtime's own tests, whose
googletest is incompatible with CMake 4.

## Run

```bash
./build/spreadsheet
```

The executable currently runs the core test suite; the same suite is registered
with CTest:

```bash
ctest --test-dir build --output-on-failure
```

The `Sheet`, `Cell` and `ParseFormula` APIs can also be used as a library — see
[`spreadsheet/sheet.h`](spreadsheet/sheet.h) and
[`spreadsheet/formula.h`](spreadsheet/formula.h).

## Project layout

```text
spreadsheet/
  Formula.g4          — ANTLR formula grammar
  FormulaAST.*        — AST construction and traversal
  formula.*           — formula parsing and evaluation
  cell.*              — cell: text, formula, cache, dependencies
  sheet.*             — sheet, printing, cycle detection
  common.*            — Position, Size, FormulaError, interfaces
  main.cpp            — test suite
  antlr4_runtime/     — vendored ANTLR C++ runtime
  design/             — design and invariant documents (PDF)
```

## License

MIT. See [LICENSE](LICENSE) for details.
The ANTLR runtime is distributed under the BSD 3-Clause license.
