---
layout: default
title: "How fast a model runs from your GPU, your RAM and your SSD"
date: 2026-09-04 12:00:00 +0200
description: "Decode speed follows from where a model's weights fit and how fast that memory can be read. Measured on a desktop with a 10 GB GPU, 64 GB of RAM and an NVMe drive."
---

# How fast a model runs from your GPU, your RAM and your SSD

Qwen3-30B-A3B at Q4, a 17.7 GB file, decodes at 37 tokens per second on a desktop with a 10 GB graphics card and 64 GB of RAM. Each token reads about 1.5 GB of weights, so that speed is 55 GB/s of memory reads, which is what the RAM can deliver. How fast a model like this decodes can be worked out before downloading it, from three numbers you can look up for your own machine: how fast its GPU memory, its RAM and its SSD can be read.

All measurements are from one desktop: RTX 3080 10 GB, Ryzen 9 3900X, 64 GB DDR4-3000, one PCIe 3.0 NVMe drive. The rule takes this machine's three bandwidths as inputs; it has not been checked on other hardware.

These measurements date from May to September 2026 and use the models of that time; newer models, and a comparison with Haiku 5.5, still need to be tested.

## Generating a token is a memory read

To generate one token, the weights that token uses are read from memory once. The arithmetic done on them is cheap by comparison, so the speed is roughly the bandwidth of the memory divided by the bytes read per token.

Qwen3-30B-A3B at Q4 reads about 1.5 GB per token. Dual-channel DDR4-3000 delivers at most 48 GB/s, which allows 32 tokens per second, and the model decodes at 37. It is a little faster than the RAM alone allows because the attention layers are read from the GPU.

This is the speed of generating text. Reading the prompt is a different job, limited by compute rather than memory, and the GPU does it best.

## Three memories, three speeds

| Memory | On this machine | Bandwidth |
|---|---|---|
| GPU memory | RTX 3080, 10 GB | 760 GB/s |
| RAM | 64 GB of DDR4-3000, two channels | 48 GB/s at most |
| SSD | PNY CS3030, PCIe 3.0 | 2.9 GB/s measured |

A model is read from the memory it fits in.

<img src="/assets/blog/gpu-ram-ssd-decode-speed/bandwidth-by-size.svg" alt="Memory bandwidth each model gets on one desktop, against the size of its file, with the GPU, RAM and SSD bandwidths drawn as steps" style="max-width:100%;height:auto">

The dashed steps are what each memory can deliver. Each point is one model, placed at the size of its file and at the bandwidth it actually got: its decode speed times the bytes it reads per token.

Up to 10 GB, a model fits on the GPU. Llama-3.1-8B reads its 4.5 GB per token at 438 GB/s.

From 10 to 64 GB, it fits in RAM, and the models here get about 50 GB/s. That is a little above the RAM's 48 because part of each token, the attention layers, is still read from the GPU.

Past 64 GB, a dense model would be read from the SSD and crawl. A mixture-of-experts model reads only the few experts its router picks for each token, and the operating system keeps the most used ones in RAM, so it slows down gradually. [A bandwidth rule for MoE decode speed, checked on one desktop]({% post_url 2026-09-05-moe-decode-speed-memory-tiers %}) shows where that starts on this machine, by capping the RAM one model may use. The largest model tried, 290 GB, gets 9.5 GB/s.

## What to expect for a given model

The speed is the bandwidth of the memory the model is read from, divided by the bytes it reads per token. The bytes per token come from the model's active parameters and its quantization: about 0.56 bytes per parameter at Q4 and 1.06 at Q8.

| Model | File | Per token | From | Tokens/s |
|---|---:|---:|---|---:|
| Llama-3.1-8B Q4 | 4.7 GB | 4.5 GB | GPU | 97 |
| Qwen3-30B-A3B Q4 | 17.7 GB | 1.5 GB | RAM | 37 |
| Qwen3-Next-80B Q4 | 46.3 GB | 1.6 GB | RAM | 33 |
| Qwen3.8-Flash-Next Q2 | 79 GB | 0.83 GB | RAM | 17 |
| GLM-4.5-Air Q6_K | 99 GB | 9.0 GB | RAM and SSD | 2.4 |
| Qwen3.5-122B Q8 | 130 GB | 7.9 GB | mostly SSD | 3.0 |

Tokens/s for Qwen3.8-Flash-Next is 17.42, measured on a 7-prompt run with the RAM at 3000 MT/s, with the same engine; the other rows are means over the full set of prompts.

Quantization can move a model from one row to another. The same Qwen3.5-122B decodes at 13.4 tokens per second at Q4 (76.5 GB) and at 3.0 at Q8 (130 GB). Q8 reads 7.9 GB per token instead of 4.2, which alone would bring it to about 7. The rest of the drop comes from the 130 GB file no longer fitting in RAM, so more of each token is read from the SSD.

## A lookup table on the SSD costs almost nothing

Qwen3.8-Flash-Next has 125 billion parameters in its experts and attention, with 6 billion read per token, plus an n-gram lookup table of 51 billion parameters. At Q2_K_XL the table is 28.8 GB of the 79 GB file. Each token does sixteen lookups in it, a few kilobytes, while the experts take 0.83 GB. Leaving the table on the SSD (94% of it stayed there) cost 1.5% of decode speed. Left alone, the operating system settled on keeping all of Flash-Next's experts and 6% of its table in RAM.

## How close the estimate comes

Bandwidth divided by bytes per token is a ceiling. Models read from RAM come close to it. Llama-3.1-8B on the GPU reaches 58% of its ceiling, and Flash-Next less than a third of it: its ten experts per token are small, and gathering them costs the engine more time than reading them. [A bandwidth rule for MoE decode speed, checked on one desktop]({% post_url 2026-09-05-moe-decode-speed-memory-tiers %}) works through these cases and the one model that looked faster than its ceiling.

How good these models' answers are, measured on the same machine against Haiku 4.5, is in [Local models against Haiku 4.5 on delegated code tasks]({% post_url 2026-09-10-local-models-against-haiku %}).

## Where this comes from

That decoding is limited by memory bandwidth is well known, and so is reading a model's experts from slower memory: [FlexGen](https://arxiv.org/abs/2303.06865), [PowerInfer](https://arxiv.org/abs/2312.12456), [LLM in a flash](https://arxiv.org/abs/2312.11514), [KTransformers](https://github.com/kvcache-ai/ktransformers) and llama.cpp's own `--cpu-moe` option all do it. The runs use ikawrakow's [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp), and Flash-Next uses mainline [llama.cpp](https://github.com/ggml-org/llama.cpp).

Updated in November 2026 with a re-measure of the RAM tier at 3000 MT/s.
