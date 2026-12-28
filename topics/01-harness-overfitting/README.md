# 01: Do self-improving agent harnesses really improve, or overfit the benchmark?

## The question

A harness is the code around a model that turns it into an agent: the loop, the tools, the prompts, the context handling. Several 2026 papers let an agent rewrite its own harness and report higher benchmark scores afterwards. Other papers find that the gains shrink or vanish on tasks the optimiser never saw.

I want to see for myself which is true, and why the papers disagree.

## Plan

1. **Reproduce.** Run Terminal-Bench 2 with one open harness and match a published score.
2. **Audit.** Read 30 to 50 failed tasks by hand. Sort them into real failures, broken tasks and infrastructure noise. Report scores with error bars.
3. **Optimise.** Write a simple harness optimiser and run it on half the tasks.
4. **Test.** Score the optimised harness on the other half and on a second benchmark.
5. **Write up.** Share the numbers, including what failed.

## Prior work to read

These already study the question. I have not read them in full yet.

- [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/pdf/2603.28052)
- [Self-Harness](https://arxiv.org/html/2606.09498v1)
- [AHE](https://arxiv.org/html/2604.25850v2)
- [Automatic harness evolution on Terminal-Bench 2.1](https://huggingface.co/papers/2607.12227)
- [Do Agent Optimizers Compound? A Continual-Learning Evaluation on Terminal-Bench 2.0](https://arxiv.org/pdf/2607.14004)
- [StarHarness](https://huggingface.co/papers/2608.24804.md)
- [TransHarness: From Benchmark Overfitting to Transferable Harness Evolution](https://arxiv.org/pdf/2611.33757)

## Results

Nothing yet.
