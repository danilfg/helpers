**EN** | [RU](README.ru.md) | [Home](../../README.md)

# GLM-5.4 — GSQ-RCO GGUF

[Standard GGUF](https://huggingface.co/AtomicChat/GLM-5.4-GSQ-RCO-GGUF) · [Experimental edited variant](https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF) · [Base model](https://huggingface.co/zai-org/GLM-5.4-BF16)

AtomicChat's experimental text-only GGUF quantization of Z.ai's 743B-parameter mixture-of-experts (MoE) model explores the trade-off between weight storage and quality. GSQ-RCO distributes precision across expert matrices rather than using one uniform bit rate.

| Build | Weight download | GGUF parts |
| --- | ---: | ---: |
| IQ1_M | 185.00 GB | 5 |
| IQ2_XXS | 211.42 GB | 6 |

These sizes apply to both the standard and edited releases. The edited model alters refusal behavior; this is not proof of improved reasoning, truthfulness or reliability. Prefer the standard build for ordinary applications. The publisher's short-answer tests are limited, and the edited variants may still generate incorrect or unsafe responses.

## Does it work on a 16 GB GPU?

The social post claims attention weights fit in 16 GB VRAM with experts stored in RAM/SSD. This describes a proposed offloading strategy, not an independently measured consumer-GPU configuration. AtomicChat reports GPU generation tests on eight A100 40 GB cards. Its own card labels a proposed 12 GB GPU / 32–64 GB RAM / NVMe-offload setup, long contexts and tool use as unverified. Therefore no usable token rate or guaranteed compatibility with a 16 GB card can be inferred.

- Weight storage alone requires at least 185 GB or 211.42 GB; budget additional disk space for downloads and runtime.
- RAM/VRAM usage also depends on active weights, KV cache, runtime buffers and context length.
- SSD offloading can be much slower than memory-resident inference.
- Use only a compatible version of llama.cpp with GLM Loop support, as specified by the publisher. Review the [upstream standard model card](https://huggingface.co/AtomicChat/GLM-5.4-GSQ-RCO-GGUF) and checksum instructions before downloading.

## Practical applications

- Evaluate low-bit MoE compression on a research workstation.
- Compare text summarization and code review quality with smaller local models using anonymized inputs.
- Benchmark throughput, time to first token, memory and disk usage at fixed context lengths; track correctness on a representative dataset.

## Sources and limitations

- [AtomicChat standard model card](https://huggingface.co/AtomicChat/GLM-5.4-GSQ-RCO-GGUF)
- [AtomicChat edited variant and evaluation caveats](https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF)
- [Z.ai base model and GLM-5.4 license](https://huggingface.co/zai-org/GLM-5.4-BF16)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)

Discovery: Threads @makasinkin (user screenshot). Reviewed 2026-12-31; no downloads or hardware benchmarks performed. Check the GLM-5.4 license before redistribution or deployment.
