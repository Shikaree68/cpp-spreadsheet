<p align="center"><sub><b>Русский</b> · <a href="README.en.md">English</a></sub></p>

# cpp-spreadsheet

[![CI](https://github.com/Shikaree68/cpp-spreadsheet/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/cpp-spreadsheet/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Ядро табличного процессора на **C++17** без GUI: ячейки, формулы, зависимости
между ними и вычисление значений. Парсер формул построен на **ANTLR4**.

## Возможности

- Адресация ячеек от `A1` до `XFD16384`.
- Арифметика `+`, `-`, `*`, `/`, скобки и унарный минус.
- Ссылки на другие ячейки и пересчёт зависимых значений.
- Кэширование результатов и инвалидация кэша при изменении ячеек.
- Обнаружение циклических зависимостей.
- Ошибки `#DIV/0!`, `#REF!`, `#VALUE!`.
- Экранирование текста апострофом: `'=текст` остаётся текстом.
- Вывод значений и исходного текста таблицы, вычисление области печати.
- Собственный набор тестов, который запускается вместе с бинарником.

## Формулы

```text
=1 + 2 * 3
=(A1 + B2) / 2
=-C3 + 10
```

Пустая ячейка трактуется как ноль. Если ячейка содержит текст, который
представляет число, он используется как число.

## Сборка

Требования:

- CMake 3.8+ и компилятор с поддержкой C++17;
- Java (JRE) — для запуска ANTLR-генератора.

JAR-файл ANTLR и runtime уже лежат в репозитории.

```bash
cd spreadsheet
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DANTLR_BUILD_CPP_TESTS=OFF
cmake --build build -j
```

Флаг `ANTLR_BUILD_CPP_TESTS=OFF` отключает тесты самого ANTLR runtime: их
googletest несовместим с CMake 4.

## Запуск

```bash
./build/spreadsheet
```

Сейчас исполняемый файл прогоняет набор тестов ядра; тот же набор зарегистрирован
в CTest:

```bash
ctest --test-dir build --output-on-failure
```

Сами классы `Sheet`, `Cell` и `ParseFormula` можно использовать как библиотеку —
см. [`spreadsheet/sheet.h`](spreadsheet/sheet.h) и
[`spreadsheet/formula.h`](spreadsheet/formula.h).

## Структура

```text
spreadsheet/
  Formula.g4          — грамматика формул для ANTLR
  FormulaAST.*        — построение и обход AST
  formula.*           — парсинг и вычисление формул
  cell.*              — ячейка: текст, формула, кэш, зависимости
  sheet.*             — таблица, печать, проверка циклов
  common.*            — Position, Size, FormulaError, интерфейсы
  main.cpp            — набор тестов
  antlr4_runtime/     — вендорный ANTLR C++ runtime
  design/             — PDF-описания дизайна и инвариантов
```

## Лицензия

MIT. Подробности — в файле [LICENSE](LICENSE).
ANTLR runtime распространяется по лицензии BSD 3-Clause.
