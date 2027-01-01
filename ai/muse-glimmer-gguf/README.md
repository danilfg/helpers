**EN** | [RU](README.ru.md) | [Home](../../README.md)

# Muse Glimmer 1.5 30B — Ora GGUF and 1.9bpw OR

[Download GGUF weights](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) · [Original Meta model](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) · [llama.cpp](https://github.com/ggml-org/llama.cpp)

Ora Computing provides compressed variants of Meta's multimodal model for local inference. GGUF quantization reduces the storage and memory occupied by the language weights, making experimentation on consumer hardware more practical.

## Model comparison

| Variant | Language weights | Actual bits/weight | Relative benchmark score |
| --- | ---: | ---: | ---: |
| Original BF16 | 55.71 GB | 16.00 | 100% |
| Ora 3.1bpw (v2) | 10.74 GB | 3.08 | 99.5% |
| Ora 2.5bpw (v2) | 8.88 GB | 2.55 | 98.9% |

The smallest GGUF variant is approximately 6.27× smaller (84% less weight storage). The score is Ora's mean of eight text benchmark results normalized to the original, not an absolute accuracy or an assurance of identical quality. The earlier 3.1bpw release reported 100.1%; the current v2 card reports 99.5%. Image understanding was not evaluated in this comparison.

## New: Ora 1.9bpw OR (2026-12-31)

[Model card and checkpoints](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-1.9bpw-OR) · [Ora Computing](https://huggingface.co/oracomputing)

This experimental text-only release uses mixed-rate EXL3 trellis compression rather than the GGUF distribution above. Its 6.61 GB main checkpoint contains 27.9B language parameters, about 8.4× smaller than the 55.71 GB BF16 language weights.

| Checkpoint | Size | Runtime |
| --- | ---: | --- |
| OR (main directory) | 6.61 GB | ora-vllm on compatible NVIDIA CUDA GPUs |
| EXL3 (`exllamav3/`) | 6.94 GB | ExLlamaV3 1.5.4+ / TabbyAPI |

Ora reports 97.3% mean relative score over ten benchmarks for the main checkpoint. Its 2.5bpw v2 comparator scores 99.4% on that same ten-test suite (not directly comparable with the eight-test GGUF table). Larger losses appear on agentic coding: DeepSWE 57.5% vs. 66.4% BF16; Terminal-Bench 68.5% vs. 74.2%. Evaluation reconstructed weights to BF16 before inference; actual quantized kernels, speed, VRAM and separate EXL3 checkpoint quality were not established by these tests.

### Deployment considerations

The main checkpoint needs Linux, Python 3.11+, a compatible NVIDIA CUDA GPU, compiler and CUDA headers; consult the upstream requirements and version pins. The model card documents an OpenAI-compatible server using ora-vllm:

```bash
pip install "vllm>=0.36.0,<0.37" "humming-kernels>=0.1.19,<0.2"
pip install ora-vllm
ora-vllm serve oracomputing/Muse-Glimmer-1.5-30B-Ora-1.9bpw-OR \
  --language-model-only --enable-auto-tool-choice \
  --tool-call-parser muse_glimmer --reasoning-parser muse_glimmer --port 8000
```

For TabbyAPI, use the separate EXL3 checkpoint and explicitly limit cache size to avoid allocating the full model context. See the [upstream instructions](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-1.9bpw-OR#usage-exllamav3). Neither format is a drop-in GGUF file for llama.cpp, nor is iPhone/MLX compatibility established. The checkpoint omits the vision encoder; model size is not total VRAM. Apache 2.0; consult the base model's usage policy.

Use the 1.9bpw release for experiments with local text assistants and structured data where memory is constrained; compare the 2.5bpw GGUF release for complex code tasks, and evaluate against representative Russian/English prompts before choosing.

Discovery: Threads @neuralmyth (user screenshot); specifications checked against the model card on 2026-12-31. Commands and inference have not been tested locally.

## Local deployment (GGUF)

Install a compatible release of [llama.cpp](https://github.com/ggml-org/llama.cpp). Ora tested the following configuration with version 1.2.0. This starts a local OpenAI-compatible endpoint for text inference:

```bash
llama-server -hf oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF:2.5bpw \
  -ngl 999 -fa on -c 65536 -ctk q8_0 -ctv q8_0 \
  --temp 1.0 --top-p 0.95 --top-k 64 --port 8080
```

Use `:3.1bpw` to try the larger variant. For lower available memory, reduce context length and adjust GPU offload for your hardware. Model size is not total RAM/VRAM usage. Ora reports about 9.5 GB GPU memory for 2.5bpw on an RTX 5060 Ti with a 65,536-token context in its text-only configuration without speculative decoding. A separate 1.9 GB DFlash-2 drafter can improve text throughput at additional memory cost.

For image input, the upstream instructions specify a separate 3.9 GB vision encoder, `mmproj-Muse-Glimmer-1.5-30B-BF16.gguf`, from the [Unsloth GGUF repository](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF), passed with `--mmproj`. Check the combined memory requirements before enabling it. This NVIDIA benchmark does not establish performance on Apple Silicon.

## Practical applications

- Local coding and documentation assistant.
- Draft structured JSON data or summarize anonymized logs.
- Review architectural documentation and generate draft acceptance criteria.
- Analyze authorized screenshots with the separate vision encoder.

## Sources and limitations

- [Ora model card: benchmarks, installation and files](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF)
- [Original Meta checkpoint and license](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [llama.cpp runtime](https://github.com/ggml-org/llama.cpp)

Source of discovery: user-provided Threads screenshot from @abdul.arabp. Reviewed 2026-12-28. Figures are publisher-reported; this catalog does not independently benchmark the model or test the command. Check model and runtime licenses before deployment.
