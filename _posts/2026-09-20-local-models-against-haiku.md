---
layout: default
title: "Local models against Haiku 4.5 on delegated code tasks"
date: 2026-09-20
description: "A 176B model running on a desktop with a 10 GB GPU scores level with Haiku 4.5 on 35 coding-agent tasks, judged blind against Sonnet 4.6."
---

# Local models against Haiku 4.5 on delegated code tasks

On 35 tasks of the kind I hand to a coding agent, Qwen3.8-Flash-Next, running at 2-bit on a desktop with a 10 GB GPU, scores exactly level with Haiku 4.5. Both are judged blind against Sonnet 4.6's answers to the same tasks. The next best local model is half a point behind.

## The tasks

The corpus has 35 prompts in 15 families, taken from work I delegate: writing commit messages, week logs and tracker updates, answering questions about a codebase, compressing documentation, extracting structured data, multi-file refactors, implementing a feature, fixing a deep bug, auditing a codebase, open investigations, synthesis across documents, multi-hop knowledge questions, multi-step reasoning and summarising a repository.

## How each answer is scored

For each prompt, the local model and Sonnet 4.6 answer the same request. A judge, Sonnet 4.6 pinned to one version, sees both answers without knowing which is which and scores each from 1 to 5. A model's score is the mean, over prompts, of its score minus Sonnet's. Zero means as good as Sonnet 4.6, and lower is worse. Haiku 4.5 goes through exactly the same procedure, as if it were one more local model. Each local model answers one request at a time, with its thinking budget capped at 16,384 tokens.

## The results

<img src="/assets/blog/local-models-against-haiku/quality-ex-task20.svg" alt="Score against Sonnet 4.6 on 35 delegated code tasks, for ten models" style="max-width:100%;height:auto">

| Model | Score against Sonnet 4.6 | Decode, tokens per second |
|---|---:|---:|
| Qwen3.8-Flash-Next UD-Q2_K_XL | -1.03 | 14.7 |
| Haiku 4.5 (cloud) | -1.03 | |
| Qwen3.6-35B Q4 | -1.60 | 42.6 |
| GLM-4.5-Air Q4 | -1.83 | 7.4 |
| Qwen3-Coder-30B Q4_K_M | -2.26 | 22.3 |
| Llama-3.1-8B Q4 | -3.20 | 97.3 |

Scores are means over the 35 prompts. The figure has all ten models tried.

Flash-Next is a 176-billion-parameter model in a 79 GB file. It reads only 6 billion parameters per token, which is why it runs at this speed on a machine with 64 GB of RAM.

Qwen3.6-35B is the faster option, at 42.6 tokens per second, for half a point less.

The model made for code does not win. Qwen3-Coder-30B scores -2.26, behind the general Qwen3-30B-A3B of the same size (-1.94). On the four code families alone (codebase questions, refactors, features and deep bug fixes, 11 prompts), it scores -1.55 against -0.91 for Flash-Next.

## Where Flash-Next fails

Flash-Next returned an empty answer on 7 of the 35 prompts. All 7 are in the hardest families: feature implementation, deep bug fixes, audits, investigations and multi-step reasoning. Six of them reached the 16,384-token thinking cap. The empty answers stay in the score; the judge rates them like any other answer. Whether a larger thinking budget would fix them is the open question this corpus leaves.

## Quantization

<img src="/assets/blog/local-models-against-haiku/quality-by-quant.svg" alt="Flash-Next's score against Sonnet 4.6 at 2-bit, 3-bit and 4-bit quantization" style="max-width:100%;height:auto">

Quantization barely matters for Flash-Next. It scores -1.03 at 2-bit, -1.14 at 3-bit and -1.20 at 4-bit, and those differences are within the noise. The 2-bit file is also the smallest and the fastest.
