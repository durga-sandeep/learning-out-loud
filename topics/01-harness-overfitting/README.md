# 01: How do agent harnesses and their benchmarks work?

A harness is the code around a model that turns it into an agent: the loop, the tools, the prompts and the context handling. A benchmark scores how well an agent does a set of tasks.

Several 2026 papers let an agent rewrite its own harness and report higher scores. Others report that the gains shrink on tasks the optimiser never saw. I want to understand enough to judge those claims for myself.

## Questions, in order

Each one is finished when I can explain the answer, not when a run completes.

1. What is a benchmark task, and how is its score produced?
2. What does a harness do, step by step?
3. How much does a score move by chance between identical runs?
4. Why do tasks fail?
5. What does one hand-made change to a harness do to the score?
6. Can that change be automated, and what happens on tasks the optimiser did not see?

## Setup

Terminal-Bench 2, run with Harbor.

## Findings

None yet.

## Papers to read

Not read in full yet.

- [Meta-Harness](https://arxiv.org/pdf/2603.28052)
- [Self-Harness](https://arxiv.org/html/2606.09498v1)
- [AHE](https://arxiv.org/html/2604.25850v2)
- [Automatic harness evolution on Terminal-Bench 2.1](https://huggingface.co/papers/2607.12227)
- [Do Agent Optimizers Compound?](https://arxiv.org/pdf/2607.14004)
- [StarHarness](https://huggingface.co/papers/2608.24804.md)
- [TransHarness](https://arxiv.org/pdf/2611.33757)
