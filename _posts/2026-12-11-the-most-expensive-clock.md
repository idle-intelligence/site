---
layout: default
title: "The most expensive clock in the world"
date: 2026-12-11
description: "Asking a neural network what time it is costs billions of operations. It is absurd today, and the absurdity shrinks every month. A note on language computing."
---

# The most expensive clock in the world

<p class="tagline">Note.</p>

Here is a stupid idea. A swarm of small language models, running in browser tabs, that asks itself what time it is every minute. Any tab could call `Date.now()` and get the answer in a fraction of a microsecond. Instead, the question goes to a model, which reasons about it, and another model checks the answer. Billions of floating point operations to learn what a quartz crystal already knows.

It's completely stupid. It's also a little beautiful, because the cost is a countdown.

## The curves cross

Inference gets faster and cheaper every month. Fetching the time from a clock doesn't. At some point, the difference between asking the clock and asking a model that looked at the clock stops mattering. Not because the model got cleverer, but because the inference got so cheap that nobody counts it anymore.

Today, that clock is a joke. It's a working argument frozen at one point on a curve.

## What is on the other side

The question I keep coming back to: what happens when you can generate a trillion tokens per second?

Every crossing like this has happened before. Nobody counts the instructions it takes to render a web page, and they used to. When generating becomes as cheap as fetching, a lot of things that are looked up today get generated instead: an interface, an answer, a piece of code written for one person and thrown away.

That's what we mean by **language computing**. It's still computing, but the substrate is language and the operations are inference. Text becomes executable, and execution becomes conversational.

## The challenge

If language is the substrate, what is the instruction set? A classic computer has opcodes. A language computer has tokens, and nobody designed them for that. Tokenizers were built to compress text, not to compute with it. Whether that's the right primitive, or an accident we'll grow out of, is an open question.

## The catch

Cheap is not free. Even when every token costs nothing, generating the same answer a million times is a million times the work. [Software is cheap, credit isn't]({% post_url 2026-12-11-software-is-cheap-credit-is-not %}): attention, taste, compute and tokens still run out, and reusing what someone already solved is still the smart move.

So the clock will stay a joke for a while. A useful one: it tells you where we are on the curve.
