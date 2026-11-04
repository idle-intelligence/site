---
layout: card
title: nordcoop-bench
kind: code
task_group: Benchmarking
repo: ""
hf: ""
demo: ""
demo_pages: ""
original_model: ""
dataset: ""
perf_highlight: 14.7 t/s decode for Qwen3.8-Flash-Next (176B, 79 GB file) on an RTX 3080 10GB + Ryzen 9 3900X + 64GB DDR4-3000
card_proof: "176B model at 14.7 t/s on a 10 GB GPU"
what_is: Decode speed and answer quality of large local models on one desktop, against Haiku 4.5.
runs: native
license: ""
status: experiment
blurb: >-
  Measures how fast large mixture-of-experts models decode when their weights
  sit on the GPU, in RAM or on the SSD of one desktop, gives a rule that
  predicts that speed from the bandwidth of each tier, and scores the answers
  of the local models against Haiku 4.5 on delegated code tasks.
posts:
  - title: How fast a model runs from your GPU, your RAM and your SSD
    url: /blog/2026/11/05/gpu-ram-ssd-decode-speed/
  - title: A scaling law for MoE decode speed across GPU, RAM and SSD
    url: /blog/2026/11/05/moe-decode-speed-memory-tiers/
  - title: Local models against Haiku 4.5 on delegated code tasks
    url: /blog/2026/09/20/local-models-against-haiku/
---

{{ page.blurb }}
