---
layout: default
title: "A scaling law for MoE decode speed across GPU, RAM and SSD"
date: 2026-11-05
description: "Decode speed is the bytes each memory tier serves per token divided by that tier's bandwidth, the slowest tier setting the pace. Checked against thirteen models on one desktop."
---

# A scaling law for MoE decode speed across GPU, RAM and SSD

A mixture-of-experts model reads only a small part of its weights for each token, so it can run from RAM, or partly from an SSD, far beyond what fits on the GPU. Its decode speed follows from where each of its tensors sits and how fast that memory can be read:

```
decode tokens/s = 1 / max over tiers ( bytes read from the tier per token / bandwidth of the tier )
```

Each tier, the GPU, the RAM and the SSD, takes its own bytes divided by its own bandwidth per token, and the slowest one sets the pace. This post checks that rule against thirteen models on one desktop: an RTX 3080 with 10 GB, a Ryzen 9 3900X, 64 GB of DDR4-3000 and a PCIe 3.0 NVMe drive.

## The rule against the measurements

<img src="/assets/blog/moe-decode-speed-memory-tiers/speed-vs-bytes.svg" alt="Decode speed against gigabytes read per token, one point per model, with the RAM bandwidth line" style="max-width:100%;height:auto">

The dashed line is 48 GB/s, the RAM's bandwidth, divided by the bytes read per token. Models whose experts sit in RAM fall on it or a little above it. Llama-3.1-8B, entirely on the GPU, sits nine times above it. Models whose experts are partly read from the SSD fall below it.

To compare models on one scale, take the decode speed times the bytes read per token. That is the bandwidth the model actually got:

| Where the model is read from | Models | Bandwidth it got |
|---|---|---|
| GPU | Llama-3.1-8B Q4, 4.7 GB | 438 GB/s |
| RAM | seven models from 16 to 85 GB | 44 to 63 GB/s |
| RAM and SSD | four models from 99 to 290 GB | 9.5 to 24 GB/s |

The RAM-bound models get a little more than 48 GB/s because part of each token, the attention layers, is read from the GPU.

## Slowing down only the RAM

The cleanest test of the rule is to change one tier and leave the others alone. Running the same RAM at DDR4-2133 instead of DDR4-3000 lowered its measured read bandwidth from 42.4 to 30.6 GB/s, to 72%, and did not touch the GPU. On the same seven prompts, Qwen3-30B-A3B, whose experts are read from RAM, slowed to 85% of its speed, from 35.3 to 30.0 tokens per second. Llama-3.1-8B, entirely on the GPU, stayed at 96%, from 117.5 to 112.5.

<img src="/assets/blog/moe-decode-speed-memory-tiers/ram-speed.svg" alt="Decode speed with the RAM at DDR4-2133 as a share of the speed at DDR4-3000: 96% for the model on the GPU, 85% for the model in RAM, against 72% for the RAM read bandwidth" style="max-width:100%;height:auto">

## Where RAM runs out

A model larger than RAM does not drop straight to SSD speed. The operating system keeps the most used experts in RAM, and the router mostly picks those. GLM-4.5-Air Q4 (73 GB), Qwen3.5-122B Q4 (76.5 GB) and Qwen3-Next-80B Q8 (84.8 GB) all get 44 to 56 GB/s. GLM-4.5-Air Q6_K, at 99 GB, gets 22, a drop of more than half. On this machine the line is between 85 and 99 GB, a quarter to a third of the model past RAM.

The same edge shows on a single model. Capping the memory Qwen3-30B-A3B (an 18.6 GB file) may use, step by step, leaves less and less of its file in RAM:

<img src="/assets/blog/moe-decode-speed-memory-tiers/ram-cap.svg" alt="Decode speed of Qwen3-30B-A3B against the share of its file not in RAM: flat at 30 tokens per second up to 41%, then 27 at 47% and 22 at 53%" style="max-width:100%;height:auto">

With up to 41% of the file out of RAM, it reads almost nothing from the SSD and keeps its 30 tokens per second: the experts left out are the ones the router rarely picks. Past that it starts reading the drive, 1.2 MB per token at 47% and 3.9 MB at 53%, and slows to 27 and then 22 tokens per second.

Quantization can move a model across that line. Qwen3.5-122B decodes at 13.4 tokens per second at Q4 (76.5 GB) and at 3.0 at Q8 (130 GB). Q8 reads 7.9 GB per token instead of 4.2, which alone would bring it to about 7; the rest of the drop is the file no longer fitting in RAM.

## The 122B that looked faster than the rule

Qwen3.5-122B-A10B at Q4 decodes at 13.44 tokens per second. Counted from the tensor shapes in its file, it reads 7.5 billion parameters per token: 3.62 billion in routed experts, 2.75 billion in state-space projections, 0.64 billion in attention and 0.45 billion in the shared feed-forward. At Q4, 0.56 bytes per parameter, that is 4.2 GB per token. Read entirely from RAM at 48 GB/s, the rule gives 11.4 tokens per second, slower than measured.

The run kept the attention and state-space weights on the GPU and only the experts in RAM (llama.cpp's `--cpu-moe`). Of its 48 layers, 36 are state-space layers and 12 are attention.

| Tier | Parameters per token | Bytes per token | Time per token |
|---|---|---|---|
| GPU, 760 GB/s | 3.4 billion, attention and state-space | 1.9 GB | 2.5 ms |
| RAM, 48 GB/s | 4.07 billion, experts and shared feed-forward | 2.3 GB | 48 ms |

<img src="/assets/blog/moe-decode-speed-memory-tiers/qwen122b.svg" alt="Qwen3.5-122B at Q4: speed predicted with all bytes read from RAM, with the GPU share counted, and measured" style="max-width:100%;height:auto">

RAM sets the pace, and the ceiling is 21 tokens per second; the model reaches 64% of it. The extra speed came from where the tensors sat, not from the architecture. State-space layers do not read fewer weight bytes per token: every layer's weights are read for every token. What they save is the KV cache, which keeps decode speed flat as the context grows.

## When the engine sets the speed

Qwen3.8-Flash-Next (UD-Q2_K_XL, 79 GB) reads 0.83 GB of experts per token, which at 48 GB/s would allow about 58 tokens per second. It decodes at 16.7, less than a third of that.

Memory is not what holds it back. Moving two of its expert layers onto the idle GPU, a tier sixteen times faster, changed its speed by 0.2%. Each token gathers ten small experts out of 512, each with a feed-forward width of only 640. Fetching that many small pieces costs the engine more time than reading the bytes, so the rule gives a ceiling this model does not approach.

## Credits

That decoding is limited by memory bandwidth is well known, and reading experts from slower memory is established work: [FlexGen](https://arxiv.org/abs/2303.06865), [PowerInfer](https://arxiv.org/abs/2312.12456), [LLM in a flash](https://arxiv.org/abs/2312.11514), [KTransformers](https://github.com/kvcache-ai/ktransformers) and llama.cpp's `--cpu-moe`. The runs use ikawrakow's [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) and mainline [llama.cpp](https://github.com/ggml-org/llama.cpp). The tier bandwidths of this machine and what to expect for a given model are in [How fast a model runs from your GPU, your RAM and your SSD]({% post_url 2026-11-05-gpu-ram-ssd-decode-speed %}).
