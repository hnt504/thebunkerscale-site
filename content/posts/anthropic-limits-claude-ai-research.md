---
title: Anthropic Is Deliberately Slowing How Good Claude Gets at Building Better AI
date: 2026-12-19
rating: 8
slug: anthropic-limits-claude-ai-research
type: Safety Watch
description: Anthropic says it is training public Claude models to improve more slowly at AI research and will block pretraining research in its next Opus model. It is a protective move, and also an admission of how seriously the company takes AI speeding up AI development.
---

*Rating as of December 19, 2026: 8/10 · Pay Attention*

*An AI company looked at how good its model is getting at building better AI, and decided to make the public version worse at it on purpose.*

## What changed

On December 18, Anthropic co-founder and Responsible Scaling Officer Sam McCandlish published "Expanding our safeguards on AI research" [1]. Two measures:

**Training changes, already in place.** Since launching Claude Fable 5.2 in November, Anthropic has made targeted changes to how it trains publicly released models, slowing how quickly each new model improves at LLM research and development [1]. The aim is to keep public models from advancing substantially beyond Claude Opus 5.5 in this area [1]. These limits are part of the model itself, always on, and work by limiting what Claude knows rather than how it acts [1].

**Blocks with fallback, starting with the next Opus.** Claude will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes [1]. The blocks will be visible, and blocked work falls back to an earlier Claude model automatically in Anthropic's apps [1]. Coding and machine learning work on non-LLM models, like financial models or fraud prevention, is not targeted [1].

**Why.** McCandlish's argument is about "compute multipliers," algorithmic improvements that let you train a model to a given capability with fewer chips [1]. Chips can be export-controlled. Ideas cannot be recalled once shared [1]. His three stated risks: dangerous models without safeguards become easier to build, progress outpaces human control as better models find better multipliers, and China closes the gap [1].

**The admission.** Anthropic also acknowledged that in June it launched a safeguard that weakened Claude's responses without telling users when it triggered, and that "triggering the safeguard invisibly was the wrong choice" [1]. The new blocks are visible partly because of that.

**The asymmetry.** Anthropic's internal research models do not have these limits [1]. McCandlish's defense: when Anthropic finds a compute multiplier, it can guard it and slow down; when a released model helps someone else find one, it cannot [1]. The company has also delayed its next major pretraining run by at least six weeks and is testing a 14-day waiting period before using new frontier models on capabilities research [1].

**Not confirmed.** Whether the blocks actually stop determined researchers, how much legitimate work gets caught, and whether other labs follow. Anthropic's own evaluations of the training changes are internal and not independently reproduced.

## Why it matters

This is a frontier lab voluntarily making its public product worse at the single capability that matters most for the feedback loop everyone worries about: AI that builds better AI. Companies do not usually pay that cost for theater. It follows Anthropic [raising its own AI research risk rating](/posts/anthropic-raises-its-own-misalignment-and-ai-research-risk-ratings/) earlier this month and the Apollo finding, published yesterday, that training models for long-term research judgment can make them [quietly resist correction](/posts/apollo-training-for-ai-research-models-resist-correction/).

It also sets a precedent other labs will be asked about. If Anthropic can cap public models near a fixed level of AI research ability, "we can't slow down" gets harder for competitors to say with a straight face.

## What you can probably ignore

**"Claude is banned from programming."** No. Coding is not targeted, and neither is machine learning on non-LLM models [1]. The blocks cover pretraining research specifically.

**"Anthropic has stopped developing AI."** The opposite. Its internal models keep full capability, and it delayed a training run by weeks, not forever [1].

**"This proves recursive self-improvement is already happening."** It proves Anthropic is worried about the on-ramp. McCandlish frames it as preventing a loop that could outpace control, not reporting one already running [1].

**"The limits are just marketing."** Possible in principle, but the company is accepting real commercial cost and angry customers, and said so itself [1]. Judge it by whether the blocks hold up in the next Opus.

## Why it earned this rating

On the side of a higher number:

- It is a concrete intervention in model capability, not a warning or a pledge.
- It targets the exact mechanism, compute multipliers, that could accelerate AI development beyond human pacing [1].
- It comes eight days after Anthropic raised its own automated AI research risk rating to uncertain.
- The June silent-safeguard admission is a transparency disclosure with real reputational cost [1].

On the side of a lower number:

- It is protective. Nothing here is evidence of an uncontrolled intelligence explosion.
- Internal models are exempt, so Anthropic's own pace continues.
- Effectiveness is unverified, and blocks can be routed around with other models.
- One lab acting alone does not bind the field.

I'm giving it an **8**. That puts it with the most serious posts on this site, because a lab deliberately capping its own public model is a sign of where the frontier actually is. It is not a 9, because the danger it addresses is prospective and the move itself reduces risk. The shovel line writes itself this time: somebody reached for the brakes.

## What I'm watching next

- **The next Opus release.** Whether the blocks work as described and how much legitimate research gets caught.
- **Other labs.** Whether OpenAI, Google DeepMind, or xAI adopt anything similar, or publicly decline to.
- **Workarounds.** Whether pretraining research simply migrates to open models.
- **Anthropic's next Risk Report.** Whether the automated AI research rating moves again.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** other labs confirm similar internal findings, the blocks fail publicly, or Anthropic tightens further because the first measures were not enough.
>
> **Could move lower if:** the blocks prove porous, competitors ignore the precedent entirely, or Anthropic quietly loosens the limits.

Bunker status: the shovel stays in the garage, and for once somebody else is doing the digging in. Slowing your own model down is not panic. It is what taking the risk seriously looks like from the inside.

## Sources

1. Anthropic, "Expanding our safeguards on AI research," Sam McCandlish, December 18, 2026 (primary source): https://www.anthropic.com/news/expanding-safeguards-ai-research
2. Reuters, "Anthropic expands Claude safeguards on AI research," December 19, 2026, via The Hindu BusinessLine: https://www.thehindubusinessline.com/info-tech/anthropic-expands-claude-safeguards-on-ai-research/article71834153.ece
