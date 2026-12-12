---
layout: default
title: "Software is cheap. Credit isn't."
date: 2026-12-11
description: "When code is generated per user, the thing worth sharing moves down a layer: the solved problems that code calls into. A note on attention, taste, compute, tokens, and the credit they leave behind."
---

# Software is cheap. Credit isn't.

<p class="tagline">Note.</p>

Within a year, a lot of software will be generated for one user, at the moment they need it. Custom, disposable, in real time. The common reading is that software is becoming cheap, with an unspoken corollary: that it is becoming infinite.

It isn't. Four things still run out.

- **Attention.** Someone has to look at the problem long enough to make progress on it.
- **Taste.** Someone has to decide which of the many plausible answers is the right one.
- **Compute.** Hardware, in a data center, paid for by someone.
- **Tokens.** The metered unit. Spent on every call, right answer or wrong.

Those are flows. Spent well, they leave a stock behind, and the best word we have for it is **credit**. Both senses apply. Credit as in a balance you can draw on, and credit as in a name attached to the work.

## The reusable layer moves down

If every user gets their own code, the code stops being worth sharing. What stays worth sharing is what the code calls into: an index someone crawled, weights someone trained, a list someone curated, a benchmark someone actually ran. Regenerating the code does not regenerate any of that. "Software is cheap" is true of the thin generated layer on top, and false of everything underneath it.

## An import is borrowed credit

`import numpy` means: I am not spending my attention on linear algebra. Package registries have always been credit ledgers. Not everybody wants to rebuild everything, and they shouldn't have to.

With code generated per user, the import changes shape. It becomes: call whoever already solved this. If someone has solved finding agents, use their credit and don't spend yours. Programs written in language: not files of instructions, but descriptions of intent. Their dependencies are not packages you install, but problems other people have already solved, named the same way you would name the program itself. That is roughly what we mean by [language computing]({% post_url 2026-02-10-the-most-expensive-clock %}), and it is also where it meets networked cognition: agents calling agents.

## Generating from scratch is the expensive path

Generation with no reuse spends the same tokens on the same solved problems, millions of times over. Credit is a cache of human attention. The hard part is the lookup: how does a generator find out that a problem is already solved, by whom, and whether to trust them?

That makes trust the product. A list anyone could re-crawl is worth little. A ranking with someone's taste and verification behind it is worth calling.

## Where this lab sits

The name says idle: spare compute, in browser tabs that volunteer for duty. Each of the four inputs has a place here.

| Input | Here |
|---|---|
| Compute | volunteered browser tabs |
| Tokens | local inference, so the marginal token is free |
| Attention | spent once, on problems worth solving, then shared |
| Taste | human; the reason anyone reuses the work |

## The open question

Credit concentrates. Whoever solved a problem first collects all the reuse, which is the platform problem again. And there is a worse outcome: the credit gets absorbed. If a model has memorized your solution, nobody calls your index; it regenerates a weaker copy from memory, and the name falls off.

Whether credit stays traceable to its source, or dissolves into weights, is the question that decides what cheap software ends up costing.
