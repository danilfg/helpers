**EN** | [RU](README.ru.md) | [Home](../../README.md)

# Marrow — local model training and inference in Blood

[Marrow](https://github.com/codepawl/marrow) is an MIT-licensed machine learning framework written in the Blood programming language. It offers CPU, NVIDIA CUDA and Apple Metal backends, native inference and training tools, and an HTTP model server.

## Native model format

The native `.marrow` (MRW1) container prepares compatible GGUF models for faster loading. It includes the tokenizer, aligns GPU weights to 4 KiB pages and preserves selected quantized projections. Both current loaders map host-side MoE expert weights from disk; therefore memory mapping is not exclusive to MRW1. Not all weights have to reside in VRAM.

## Reported benchmarks

### Updated same-runner comparison (January 1, 2027)

Qwen3.5-35B-A3B Q4_K_M; Windows 11, Core i7-14700KF, 64 GB host RAM, RTX 3060 12 GB and Samsung 980 PRO NVMe. The benchmark reports medians of three trials per format using the same build, a five-token input and 12 generated tokens with matching IDs.

| Scenario | Model load (GGUF → MRW1) | Full process (GGUF → MRW1) |
|---|---:|---:|
| Fresh file copy | 2.25 → 1.27 s (~1.77×) | 4.56 → 3.62 s (~1.26×) |
| Immediate rerun | 1.65 → 0.94 s (~1.76×) | 3.14 → 2.41 s (~1.30×) |

No system cache flush was performed; packing and file preparation were excluded. The updated 35B container is approximately 22.02 GB, only 3.1 MB larger than the source. On a SATA HDD, the reported median from command entry to token 12 was 83.74 → 74.55 s; both formats won individual trials.

### Original results referenced in the social-media post

| Model | Loading (GGUF → MRW1) | File size (GGUF → MRW1) | Output parity |
|---|---:|---:|---:|
| Qwen3.5-9B | Best samples: 5.53 → 2.45 s; median: 6.13 → 9.01 s | 5.68 → 6.21 GB | 16/16 |
| Qwen3.5-35B-A3B | Warm: 114.60 → 0.99 s; cold: 189.01 → 18.63 s | 22.02 → 22.26 GB | 12/12 |

The original 116× claim covers **warm loading only**, with one trial per condition for 35B. Adding prefill and decode yields 116.68 → 2.01 s warm and 189.87 → 170.00 s cold, excluding process overhead. The cold MRW1 case deferred substantial disk access into inference. These results should not be generalized to other prompts, hardware or current implementations.

The original 35B test reported 4.43 GB of VRAM usage, not a 4.43 GB model file. Hybrid inference uses host-side expert weights; system RAM, storage and context length still matter. The new parity check is similarly limited to a short output.

The revised 9B packing benchmark (not inference) reports a median packing time of 10.25 → 4.54 s between builds, and a reduction in packed size from 6.21 to 5.69 GB.

## Example workflow

Use the upstream installation guide for a build supporting MRW1 and hybrid inference. The current README offers Windows x64, Linux x64 and macOS Apple Silicon release bundles; NVIDIA acceleration requires a compatible driver and cuBLASLt. Confirm that the installed build supports the commands below.

```bash
marrow_run doctor --json
marrow_run pack model.gguf -o model.marrow
marrow_run inspect model.marrow --json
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
- The core Blood packages report no `unsafe` blocks and no capabilities; optional GPU, native-library and host interoperability code is separate. This does not constitute a security audit of the full runtime.
- These results are project-reported, not independently reproduced here. Verify features and reproducibility against the selected release or source revision.

## Sources

- [Official repository and documentation](https://github.com/codepawl/marrow)
- [Updated 35B same-runner NVMe measurements](https://github.com/codepawl/marrow/blob/main/results/marrow_startup_qwen35_pc.json)
- [Updated 35B HDD measurements](https://github.com/codepawl/marrow/blob/main/results/marrow_startup_qwen35_hdd.json)
- [Updated 9B packing measurements](https://github.com/codepawl/marrow/blob/main/results/marrow_pack_qwen35_9b_pc.json)
- [Installation and requirements](https://github.com/codepawl/marrow/blob/main/docs/getting-started.md)
- [Original benchmark data for the Qwen3.5 format conversion](https://github.com/codepawl/marrow/blob/main/results/marrow_pack_qwen35_pc.json)
- [Marrow releases](https://github.com/codepawl/marrow/releases)
- [Blood language](https://github.com/anomalyco/blood)
