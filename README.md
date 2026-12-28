# trit-eda

An open toolkit for describing, simulating and comparing ternary (three-valued) digital circuits.

> **Status: planning.** There is no usable code yet. This repository currently holds the project's goals, scope and [roadmap](ROADMAP.md). Feedback on the design is welcome.

## Why ternary

Balanced ternary represents numbers with the digits −1, 0 and +1. Negative numbers need no separate sign bit, and negating a number means inverting each digit. The idea has been built in hardware before: the Setun computer, developed at Moscow State University in the late 1950s, used balanced ternary.

Ternary values have also returned to attention through neural networks whose weights are limited to −1, 0 and +1.

Whether ternary circuits can beat binary ones in practice is still an open question. The answer depends on the device technology, on the circuit, and on how the comparison is made. This project aims to make such comparisons easier to run and to repeat.

## Goals

1. **Describe** ternary and mixed binary/ternary circuits in a simple, documented text format.
2. **Simulate** them and check them against a specification.
3. **Synthesize** gate-level circuits from truth tables and higher-level descriptions.
4. **Compare** equivalent binary and ternary designs using published, repeatable benchmarks with every assumption stated.

The fourth goal is the main focus. The first three exist to support it.

## Non-goals

- Replacing binary EDA tools such as Yosys or OpenROAD.
- Physical layout or manufacturing, at least in the early versions.
- Another general-purpose ternary arithmetic library. Good ones exist already.

## Related work

This project is not the first in the area, and it should reuse or interoperate with existing work where possible.

| Project | What it does |
| --- | --- |
| [Bos, Risto and Gundersen, ISCAS 2022](https://hdl.handle.net/11250/3051315) | Web-based open-source EDA tool for ternary and mixed-radix CNTFET circuits, with HSPICE export |
| [Takahe](https://github.com/Zaneham/Takahe) | Hardware synthesis tool with a balanced ternary mode |
| [Ternary Verilog](https://louis-dr.github.io/ternaryverilog.html) | Ternary circuit compiler and simulator |
| [gates](https://github.com/MarquisdeGeek/gates) | C++ simulation library for binary and ternary logic |
| [balanced-ternary](https://docs.rs/crate/balanced-ternary) | Rust library for balanced ternary numbers and three-valued logic |
| [tritlib](https://pypi.org/project/tritlib/) | Python library for balanced ternary arithmetic and multi-valued logic |

A detailed review of these tools is the first item on the roadmap. Its results may change the scope of this project.

## Example: a balanced ternary half adder

This is the kind of circuit the first version should describe, simulate and verify. The inputs and outputs satisfy `a + b = 3 * carry + sum`.

| a | b | carry | sum |
| :-: | :-: | :-: | :-: |
| − | − | − | + |
| − | 0 | 0 | − |
| − | + | 0 | 0 |
| 0 | − | 0 | − |
| 0 | 0 | 0 | 0 |
| 0 | + | 0 | + |
| + | − | 0 | 0 |
| + | 0 | 0 | + |
| + | + | + | − |

## Planned design

- **Language:** Rust, as a library with a command-line tool on top.
- **Core:** a circuit representation in which every signal has an explicit radix, so binary and ternary parts can be mixed.
- **Verification:** exhaustive checks for small circuits and randomized checks for larger ones.
- **Benchmarks:** circuits, cost models and results kept in this repository.

## Contributing

The most useful contributions at this stage are:

- pointers to papers or tools missing from the list above;
- suggestions for benchmark circuits and fair cost models;
- criticism of the scope or the roadmap.

Please open an issue for any of these.

## Background

The project is started by Madi Kazhibekov, a software developer from Kazakhstan, as groundwork for planned doctoral research on ternary computing.

## License

[MIT](LICENSE)
