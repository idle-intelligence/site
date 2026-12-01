---
layout: default
title: "A bandwidth rule for MoE decode speed, checked on one desktop"
date: 2026-09-05 12:00:00 +0200
description: "Decode speed is the bytes each memory tier serves per token divided by that tier's bandwidth, the slowest tier setting the pace. Checked against twelve models on one desktop."
---

# A bandwidth rule for MoE decode speed, checked on one desktop

A mixture-of-experts model reads only a small part of its weights for each token, so it can run from RAM, or partly from an SSD, far beyond what fits on the GPU. Its decode speed follows from where each of its tensors sits and how fast that memory can be read:

```
decode tokens/s = 1 / max over tiers ( bytes read from the tier per token / bandwidth of the tier )
```

Each tier, the GPU, the RAM and the SSD, takes its own bytes divided by its own bandwidth per token, and the slowest one sets the pace. This post checks that rule against twelve models.

All measurements are from one desktop: RTX 3080 10 GB, Ryzen 9 3900X, 64 GB DDR4-3000, one PCIe 3.0 NVMe drive. The rule takes this machine's three bandwidths as inputs; it has not been checked on other hardware.

These measurements date from May to September 2026 and use the models of that time; newer models, and a comparison with Haiku 5.5, still need to be tested.

## The rule against the measurements

<img src="/assets/blog/moe-decode-speed-memory-tiers/speed-vs-bytes.svg" alt="Decode speed against gigabytes read per token, one point per model, with the RAM bandwidth line" style="max-width:100%;height:auto">

The dashed line is 48 GB/s, the RAM's bandwidth, divided by the bytes read per token. Models whose experts sit in RAM fall on it or a little above it. Llama-3.1-8B, entirely on the GPU, sits nine times above it. Models whose experts are partly read from the SSD fall below it.

To compare models on one scale, take the decode speed times the bytes read per token. That is the bandwidth the model actually got:

| Read from | Models | Bandwidth |
|---|---|---|
| GPU | Llama-3.1-8B Q4, 4.7 GB | 438 GB/s |
| RAM | six models from 16 to 85 GB | 51 to 63 GB/s |
| RAM and SSD | four models from 99 to 290 GB | 9.5 to 24 GB/s |

The RAM-bound models get a little more than 48 GB/s because part of each token, the attention layers, is read from the GPU.

## The same machine with slower RAM

The cleanest test of the rule is to change one tier and leave the others alone, and the machine measured at two RAM speeds does that. In September the RAM read at 30.6 GB/s, the level of DDR4-2133; the clock was set back to 3000 MT/s after that. At 3000 MT/s the same test read between 37.9 and 44.8 GB/s depending on the run and thread count, so at the lower clock the RAM read between 68% and 81% as fast. On the same seven prompts at both clocks, Qwen3-30B-A3B, whose experts are read from RAM, decoded at 85% of its speed at 3000 MT/s. Llama-3.1-8B, entirely on the GPU, stayed at 96%.

<img src="/assets/blog/moe-decode-speed-memory-tiers/ram-speed.svg" alt="Decode speed with the RAM at DDR4-2133 as a share of the speed at DDR4-3000: 96% for the model on the GPU, 85% for the model in RAM, against 68 to 81% for the RAM read bandwidth" style="max-width:100%;height:auto">

## Where RAM runs out

A model larger than RAM does not drop straight to SSD speed. The operating system keeps the most used experts in RAM, and the router mostly picks those. Capping the memory Qwen3-30B-A3B (an 18.6 GB file) may use, step by step, leaves less and less of its file in RAM:

<img src="/assets/blog/moe-decode-speed-memory-tiers/ram-cap.svg" alt="Decode speed of Qwen3-30B-A3B against the share of its file not in RAM: flat at 30 tokens per second up to 41%, then 27 at 47% and 22 at 53%" style="max-width:100%;height:auto">

With up to 41% of the file out of RAM, it reads almost nothing from the SSD and keeps its 30 tokens per second: the experts left out are the ones the router rarely picks. Past that it starts reading the drive, 1.2 MB per token at 47% and 3.9 MB at 53%, and slows to 27 and then 22 tokens per second.

Quantization can move a model across that line. Qwen3.5-122B decodes at 13.4 tokens per second at Q4 (76.5 GB) and at 3.0 at Q8 (130 GB). Q8 reads 7.9 GB per token instead of 4.2, which alone would bring it to about 7; the rest of the drop is the file no longer fitting in RAM.

## The 122B that looked faster than the rule

Qwen3.5-122B-A10B at Q4 decodes at 13.44 tokens per second. Counted from the tensor shapes in its file, it reads 7.5 billion parameters per token: 3.62 billion in routed experts, 2.75 billion in state-space projections, 0.64 billion in attention and 0.45 billion in the shared feed-forward. At Q4, 0.56 bytes per parameter, that is 4.2 GB per token. Read entirely from RAM at 48 GB/s, the rule gives 11.4 tokens per second, slower than measured.

The run kept the attention and state-space weights on the GPU and only the experts in RAM (llama.cpp's `--cpu-moe`). Of its 48 layers, 36 are state-space layers and 12 are attention.

| Tier | Parameters | Bytes | Time per token |
|---|---|---|---|
| GPU, 760 GB/s | 3.4 B, attention and state-space | 1.9 GB | 2.5 ms |
| RAM, 48 GB/s | 4.07 B, experts and shared feed-forward | 2.3 GB | 48 ms |

<img src="/assets/blog/moe-decode-speed-memory-tiers/qwen122b.svg" alt="Qwen3.5-122B at Q4: speed predicted with all bytes read from RAM, with the GPU share counted, and measured" style="max-width:100%;height:auto">

RAM sets the pace, and the ceiling is 21 tokens per second; the model reaches 64% of it. The extra speed came from where the tensors sat, not from the architecture. State-space layers do not read fewer weight bytes per token: every layer's weights are read for every token. What they save is the KV cache, which keeps decode speed flat as the context grows.

## When the engine sets the speed

Qwen3.8-Flash-Next (UD-Q2_K_XL, 79 GB) reads 0.83 GB of experts per token, which at 48 GB/s would allow about 58 tokens per second. It decodes at about 17 (17.42 on a 7-prompt run with the RAM at 3000 MT/s), less than a third of that.

Memory is not what holds it back. Moving two of its expert layers onto the idle GPU, a tier sixteen times faster, changed its speed by 0.2%. Each token gathers ten small experts out of 512, each with a feed-forward width of only 640. Fetching that many small pieces costs the engine more time than reading the bytes, so the rule gives a ceiling this model does not approach.

## Credits

That decoding is limited by memory bandwidth is well known, and reading experts from slower memory is established work: [FlexGen](https://arxiv.org/abs/2303.06865), [PowerInfer](https://arxiv.org/abs/2312.12456), [LLM in a flash](https://arxiv.org/abs/2312.11514), [KTransformers](https://github.com/kvcache-ai/ktransformers) and llama.cpp's `--cpu-moe`. The runs use ikawrakow's [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) and mainline [llama.cpp](https://github.com/ggml-org/llama.cpp). The tier bandwidths of this machine and what to expect for a given model are in [How fast a model runs from your GPU, your RAM and your SSD]({% post_url 2026-09-04-gpu-ram-ssd-decode-speed %}).

Updated in November 2026 with a re-measure of the RAM tier at 3000 MT/s.
