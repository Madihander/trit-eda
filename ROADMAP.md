# Roadmap

This is a plan, not a promise. Stages have no dates; each one is finished when its "done when" condition is met. The scope may change after the review in stage 0.

## Stage 0: Review and scope

- [ ] Try the existing ternary tools listed in the README and record what each can and cannot do
- [ ] Collect the main papers on ternary circuit design and on binary/ternary comparison
- [ ] Decide what to reuse, for example an existing Rust crate for ternary arithmetic
- [ ] Publish the review in `docs/related-work.md`

**Done when:** the review is public and states what this project adds.

## Stage 1: Circuit core and simulator (v0.1)

- [ ] Circuit representation with binary and ternary signals
- [ ] Basic gates: negation, minimum, maximum, and arbitrary truth tables
- [ ] Simulator for combinational circuits
- [ ] First version of the text format, with documentation
- [ ] Examples: half adder, full adder, multi-digit adder
- [ ] Automated tests on every commit

**Done when:** the example adders are described in the text format and pass exhaustive verification.

## Stage 2: Sequential circuits and usability (v0.2)

- [ ] Flip-flops, registers and clocked simulation
- [ ] Waveform output
- [ ] Command-line tool with clear error messages
- [ ] Tutorial for newcomers to ternary logic

**Done when:** a small ternary counter and ALU can be simulated from the command line.

## Stage 3: Synthesis (v0.3)

- [ ] Generate gate-level circuits from truth tables
- [ ] Basic optimization passes
- [ ] Check that optimized circuits are equivalent to the originals

**Done when:** synthesized versions of the stage 1 examples are proven equivalent to their specifications.

## Stage 4: Benchmarks (v0.4)

- [ ] Matched pairs of binary and ternary circuits covering the same numeric range
- [ ] Documented cost models: gate count, wire count, logic depth
- [ ] One command to reproduce every published number

**Done when:** someone outside the project can reproduce the results from the repository alone.

## Longer-term research directions

- Ternary arithmetic units for neural networks with ternary weights
- Cost models based on specific device technologies
- Running ternary designs on FPGAs through binary encoding
- A small ternary processor as an end-to-end demonstration
