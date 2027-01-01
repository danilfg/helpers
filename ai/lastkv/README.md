**EN** | [RU](README.ru.md) | [Home](../../README.md)

# LastKV — efficient long-context AI

LastKV is a research architecture led by Zefan Cai and collaborators that reduces the key-value (KV) cache used by attention. It is relevant to long documents, code analysis, AI agents, and research into memory-efficient local inference. The upstream implementation also covers video generation and novel-view synthesis.

## How it works

A conventional Transformer retains keys and values for previous tokens separately at each attention layer to avoid recomputing them during generation.

LastKV processes sequences in chunks. Every layer accesses the final-layer KV history of completed chunks, alongside its own KV for the current chunk. A learned blend retains layer-specific information for the immediately previous chunk. Older tokens are not simply evicted.

For equal KV widths and deduplicated storage, with L layers, T tokens and chunk size C, the ratio of persistent KV entries is approximately `(T + (L - 1) * C) / (L * T)` for completed chunks. As T grows relative to C, this tends toward 1/L.

## Experimental results

Prefill KV allocation at 128K input tokens with 4K chunks on A100 80 GB hardware, as reported on the project page:

| Model | Transformer KV (GiB) | LastKV (GiB) | Reduction |
|---|---:|---:|---:|
| 760M | 18.000 | 1.875 | 9.6× |
| 1.5B | 25.000 | 2.562 | 9.8× |
| 3B | 36.000 | 3.750 | 9.6× |

For 3B, this is a 32.25 GiB (89.6%) saving in **KV cache only**. The reported training time per step rose from 7.12 to 7.81 seconds (~9.7%); the 760M configuration rose from 2.91 to 3.28 seconds (~12.7%). The 1.5B and 3B runtime fixtures were randomly initialized.

In a separate 8B continued-pretraining comparison, the mean of 17 selected benchmarks increased from 46.21 to 48.62. This is not a universal quality gain: the author's discussion notes a baseline formatting failure on MMLU-Redux, evaluation protocol limitations and single-checkpoint comparisons.

## Practical applications

- Long-context analysis of repositories, architecture documents and requirements.
- Assistants that inspect extensive logs, API specifications and test reports.
- Research into concurrent inference for multiple agents when KV memory constrains capacity.
- Local or self-hosted model experiments; benchmark actual throughput, latency, quality and total peak memory before choosing hardware.

## Try it

Use Python 3.10+ and install a suitable PyTorch build first. The official repository provides experimental inference code; the following uses its LLM example and the long-context checkpoint:

```bash
git clone https://github.com/Zefan-Cai/LastKV.git
cd LastKV
pip install -e '.[llm]'
python llm/examples/generate.py --model ZefanCai/LastKV-LLM-8B-Base \
  --revision 256k-step-001209 \
  --prompt "Summarize the supplied document."
```

Omit the revision to use the default 8K checkpoint. The BF16 8B weights alone occupy about 16 GB on disk; actual memory requirements depend on the execution configuration. The project also documents CPU inference, vLLM serving, training and model-specific tests. Consult the upstream instructions before selecting a backend.

## Limitations

- This is an architectural modification, not a universal switch for existing pretrained models.
- Cache savings exclude model weights, activations and temporary workspaces; dense attention still has quadratic computational complexity in sequence length.
- Chunk size trades training speed against feedback frequency; quality gains vary across tasks.
- Production capacity, cost savings and compatibility with other runtimes need independent testing. Do not equate 9.6× cache reduction with 9.6× total VRAM reduction.

## Sources

- [Research project and interactive explanation](https://zefancai.com/LastKV.github.io/)
- [Paper — OpenReview](https://openreview.net/forum?id=7EzHdJarRE)
- [Official code — Zefan-Cai/LastKV](https://github.com/Zefan-Cai/LastKV)
- [Hugging Face model collection](https://huggingface.co/collections/ZefanCai/lastkv)
- [8B base model and checkpoint revisions](https://huggingface.co/ZefanCai/LastKV-LLM-8B-Base)
- [Author's technical discussion and evaluation caveats](https://zefancai.com/en/blog/lastkv/)
