# JAX Model Inference Benchmark

An educational CPU benchmarking and offline ML-security research-learning project. The benchmark compares NumPy, eager JAX, and JIT-compiled JAX against a reference calculation; a separate toy digits classifier measures bounded adversarial robustness.

## Documentation

| Guide | Purpose |
|---|---|
| [Quick start](https://github.com/Kapilesh-T/jax-model-inference-benchmark#quick-start) | Install locked dependencies on Linux x86_64 and run the benchmark |
| [Methodology](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/METHODOLOGY.md) | Timing, synchronization, correctness and experimental design |
| [CPU results](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/CPU_RESULTS.md) | Recorded measurements and limitations |
| [Robustness experiment](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/ROBUSTNESS.md) | Small-model accuracy under bounded perturbations |
| [Threat model](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/THREAT_MODEL.md) | Scope and assumptions |
| [Reproducibility](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/REPRODUCIBILITY.md) | Locked dependencies and repeatable experiments |
| [Learning guide](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/docs/LEARNING_GUIDE.md) | Concepts and practice exercises |

## Measured robustness results

![Recorded five-seed CPU robustness chart](https://github.com/Kapilesh-T/jax-model-inference-benchmark/raw/main/docs/results/robustness.svg)

The clean mean accuracy is 93.89%; mean PGD accuracy is 60.00% at epsilon 0.10 and 5.22% at epsilon 0.20. These are five-seed results on one small educational model, not general security guarantees or GPU benchmarks.

## Reproduce

```bash
git clone https://github.com/Kapilesh-T/jax-model-inference-benchmark.git
cd jax-model-inference-benchmark
bash scripts/repro.sh
```

Use the documented Python 3.12 CPU environment; inspect scripts before execution. No GPU performance or production readiness is claimed. Development was AI-assisted and independent validation remains a learning milestone.

[Latest release](https://github.com/Kapilesh-T/jax-model-inference-benchmark/releases/latest) · [CI history](https://github.com/Kapilesh-T/jax-model-inference-benchmark/actions) · [Discussions](https://github.com/Kapilesh-T/jax-model-inference-benchmark/discussions) · [Contributing](https://github.com/Kapilesh-T/jax-model-inference-benchmark/blob/main/CONTRIBUTING.md)

## Learner CPU timing exercise

[First-call vs second-call JAX JIT report on DEV](https://dev.to/kapilesh/jax-jit-on-a-cpu-my-first-call-vs-second-call-timing-experiment-4mmf) (20 December 2026): a separate Google Colab CPU matrix exercise recorded first and second timed calls of approximately 13.26 ms and 1.33 ms. Two observations illustrate why first-call and steady-state timing must be distinguished; cache state was not controlled. The article was AI-generated from the learner’s actual notebook output, not a reproduction of the full CI benchmark or a GPU performance claim.
