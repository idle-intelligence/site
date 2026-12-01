---
layout: default
title: "Local models against Haiku 4.5 on delegated code tasks"
date: 2026-09-10 12:00:00 +0200
description: "A 176B model running on a desktop with a 10 GB GPU scores level with Haiku 4.5 on 35 coding-agent tasks, judged blind against Sonnet 4.6."
---

# Local models against Haiku 4.5 on delegated code tasks

On 35 tasks of the kind delegated to a coding agent, Qwen3.8-Flash-Next, running at 2-bit on a desktop with a 10 GB GPU, scores the same as Haiku 4.5, -1.03 each. Both are judged blind against Sonnet 4.6's answers to the same tasks. The next best local model is 0.57 behind.

All measurements are from one desktop: RTX 3080 10 GB, Ryzen 9 3900X, 64 GB DDR4-3000, one PCIe 3.0 NVMe drive.

These measurements date from May to September 2026 and use the models of that time. Haiku 4.5 was the current model when they ran; newer models, and a comparison with Haiku 5.5, still need to be tested.

## The tasks

The set has 65 prompts. 30 are one easy family, classifying step reports; they are left out of the scores here, which use the other 35, in 15 families: writing commit messages, week logs and tracker updates, answering questions about a codebase, compressing documentation, extracting structured data, multi-file refactors, implementing a feature, fixing a deep bug, auditing a codebase, open investigations, synthesis across documents, multi-hop knowledge questions, multi-step reasoning and summarising a repository. The prompts come from delegated work.

## How each answer is scored

For each prompt, the local model and Sonnet 4.6 answer the same request. A judge, Sonnet 4.6 pinned to one version, sees both answers without knowing which is which and scores each from 1 to 5. The judge and the reference are both Sonnet 4.6. A model's score is the mean, over prompts, of its score minus Sonnet's. Zero means as good as Sonnet 4.6, and lower is worse. Haiku 4.5 goes through exactly the same procedure, as if it were one more local model. Each local model answers one request at a time, with its thinking budget capped at 16,384 tokens.

## The results

<img src="/assets/blog/local-models-against-haiku/quality-ex-task20.svg" alt="Score against Sonnet 4.6 on 35 delegated code tasks, for ten models" style="max-width:100%;height:auto">

| Model | Score | Tokens/s |
|---|---:|---:|
| Qwen3.8-Flash-Next Q2 | -1.03 | 17 |
| Haiku 4.5 (cloud) | -1.03 | |
| Qwen3.6-35B Q4 | -1.60 | 42.6 |
| Qwen3-Coder-30B Q4_K_M | -2.26 | 30 |
| Llama-3.1-8B Q4 | -3.20 | 97.3 |

Score: mean over the 35 prompts of the local score minus Sonnet 4.6's, so 0 is as good as Sonnet. Tokens/s: decode speed on the desktop. Tokens/s for Qwen3.8-Flash-Next and Qwen3-Coder-30B come from a 7-prompt run with the RAM at 3000 MT/s; the other rows are means over the full set. The figure has all ten models tried.

7 of Flash-Next's 35 answers were empty because the 16,384-token limit ran out during thinking; they are scored as written. With the classification prompts included, Flash-Next scores -0.68 and Haiku 4.5 -1.15. Weighting the 16 families equally, -1.26 and -1.06.

Flash-Next is a 176-billion-parameter model in a 79 GB file. It reads only 6 billion parameters per token, which is why it runs at this speed on a machine with 64 GB of RAM. Qwen3.6-35B decodes at 42.6 tokens per second and scores 0.57 below it.

Qwen3-Coder-30B scores -2.26, behind Qwen3-30B-A3B Instruct of the same size (-1.94). On the 11 prompts from the four code families (codebase questions, refactors, features and deep bug fixes) it scores -1.55, against -2.09 for Qwen3-30B-A3B, -0.91 for Flash-Next and -0.73 for Qwen3.6-35B.

## Quantization

<img src="/assets/blog/local-models-against-haiku/quality-by-quant.svg" alt="Flash-Next's score against Sonnet 4.6 at 2-bit, 3-bit and 4-bit quantization" style="max-width:100%;height:auto">

Quantization barely matters for Flash-Next. It scores -1.03 at 2-bit, -1.14 at 3-bit and -1.20 at 4-bit, and those differences are within the noise. The 2-bit file is also the smallest and the fastest.

Updated in November 2026 with a re-measure of the RAM tier at 3000 MT/s.
