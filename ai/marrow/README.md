**EN** | [RU](README.ru.md) | [Home](../../README.md)

# Marrow — local model training and inference in Blood

[Marrow](https://github.com/codepawl/marrow) is an MIT-licensed machine learning framework written in the Blood programming language. It offers CPU, NVIDIA CUDA and Apple Metal backends, native inference and training tools, and an HTTP model server.

## Native model format

The native `.marrow` (MRW1) container prepares compatible GGUF models for faster loading. It stores a tokenizer, preconverts frequently accessed weights to FP16 and aligns tensor offsets to 4 KiB memory pages. In hybrid mixture-of-experts (MoE) execution, host-side weights can be accessed via memory mapping rather than copied into another host buffer. Not all weights have to reside in VRAM.

## Reported benchmarks

Upstream measurements on an RTX 3060 with 12 GB VRAM, using Q4_K_M models:

| Model | Warm load: GGUF → MRW1 | Cold load: GGUF → MRW1 | File size: GGUF → MRW1 | Matching output tokens |
|---|---:|---:|---:|---:|
| Qwen3.5-9B | 5.53 → 2.45 s (2.25×) | Not reported | 5.68 → 6.21 GB | 16/16 |
| Qwen3.5-35B-A3B | 114.6 → 0.99 s (~116×) | 189.0 → 18.6 s (~10.1×) | 22.02 → 22.26 GB | 12/12 |

For the 35B model, the reported GPU allocation was 4.43 GB. This is a hybrid execution result, not a 4.43 GB model file. The storage requirement actually increased slightly. The small token-parity checks do not establish equivalence for all prompts.

## Example workflow

Install a build supporting MRW1 and hybrid inference; these features are documented on the development branch. Follow the upstream setup for the required platform, Blood version and GPU dependencies.

```bash
marrow_run doctor --json
marrow_run pack model.gguf -o model.marrow
marrow_run hybrid model.marrow --prompt "Explain memory mapping in simple terms." --max-tokens 64
```

Replace `model.gguf` with a supported local model checkpoint. A small synthetic CPU training example can be run separately:

```bash
marrow_run train --demo --device cpu --steps 1 --save-ckpt first-run --json
marrow_run inspect first-run --json
```

## Use cases

- Experiment with local quantized MoE inference when GPU memory is limited.
- Reduce model initialization time for short-lived worker processes or development sessions.
- Compare model loading strategies with identical checkpoints, prompts and hardware.
- Explore native CPU/GPU model training and self-hosted inference.

## Limitations

- A warm load can benefit from the OS file cache; a fresh start is a different benchmark.
- Loading latency is not generation throughput or time to first token. Measure these separately alongside host RAM, disk activity, GPU memory and output quality.
- The reported VRAM measurement is not a minimum GPU requirement. Context length, batching, caching and model architecture affect memory demand.
- The claim in a social-media post about a 1.39 MB program was not established by the upstream README; it must not be interpreted as the total model or installation size.
- These results are project-reported, not independently reproduced here. Verify features and reproducibility against the selected release or source revision.

## Sources

- [Official repository and documentation](https://github.com/codepawl/marrow)
- [Benchmark data for the Qwen3.5 format conversion](https://github.com/codepawl/marrow/blob/main/results/marrow_pack_qwen35_pc.json)
- [Marrow releases](https://github.com/codepawl/marrow/releases)
- [Blood language](https://github.com/anomalyco/blood)
