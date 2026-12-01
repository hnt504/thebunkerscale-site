---
title: Anthropic Pushed Its Next Big Model Back to January and Gave Itself a Speed Limit. OpenAI Wants Limits Too, Just Not From Government.
date: 2026-12-01
rating: 7
slug: anthropic-delays-next-model-sets-own-speed-limit
type: Safety Watch
description: Anthropic's CEO says the company delayed training its next frontier model by at least six weeks and won't use new frontier models to speed up AI research for their first 14 days. He wants Congress to make waiting periods like that mandatory. OpenAI published its own call for limits the same day, aimed at labs, not lawmakers.
---
*Rating as of December 1, 2026: 7/10 · Pay Attention*

*Two of the biggest AI labs said, on the same day, that the race needs a speed limit. One of them also put on the brakes itself. That's worth knowing, and it's also worth reading the fine print.*

## What changed

**Anthropic delayed its next model.** In an essay published on his personal site, "We Must Pace the Frontier, Part 2," Anthropic CEO Dario Amodei says the company "delayed the pretraining of our next model by at least six weeks, from November to January" [1]. Pretraining is the first and biggest stage of building a new AI model, where it learns from huge amounts of data. He says the main reason was to "improve the security guarding its model weights and the quality of its alignment" (the weights are the file that *is* the trained model, and alignment means whether it does what its makers intend) [1].

He's careful to say what didn't happen: the delay "was not due to any safety or security incidents or a credible concern that such an incident had occurred" [1]. And it may get longer: "We will extend the delay if we are not satisfied with our safety and security progress by January" [1]. He acknowledges the cost: "A six-week delay is very substantial in a race where US frontier AI companies are rarely more than a few months apart" [1]. The essay page is dated November 2026 with no day; Insurance Journal reports that Amodei made the announcement on Monday, November 30 [2].

**Anthropic gave itself a waiting period on AI building AI.** This is the part I'd read twice. Amodei says that "for the first 14 days after training each model that advances the frontier of capabilities, we will not apply that model to research aimed at improving the capabilities of future AI models" [1]. That's a deliberate pause on the thing outside auditors recently estimated was [roughly doubling Anthropic's pace](/posts/metr-ai-roughly-doubling-anthropic-progress/). He calls it an experiment, admits it is "much shorter than the 60+ day period" he wants in law, and says "We may increase the number of days over time" [1].

The essay lists other steps: Anthropic says it recently paused the general release of new frontier models, pushing back some launches, and delayed full internal deployment of a frontier model [1]. It says it moved "dozens of technical employees" to alignment, security, monitoring and safeguards work and is "now moving over 100 more," and that it has "found and fixed over 18,000 security issues in Anthropic's internal systems" [1]. It also says smaller-scale internal research has not paused [1].

**Amodei wants Congress to make this mandatory.** He proposes five principles for legislation [1]:

- Labs must complete risk assessments each time they start training or internal use of a new frontier model.
- Frontier models go through mandatory testing, and "the government should have the ability to block both commercial model releases and internal frontier training/deployments" if they present an unacceptable risk.
- Labs must give outside evaluators "roughly employee-like access" inside the company.
- A legal waiting period, "perhaps 60 to 90 days initially," during which a much more capable model can't be used to boost the capabilities of future models.
- Government power to block training or deployment of models that cross certain capability thresholds.

He also urges Congress to pass three chip export-control bills as part of the annual defense bill [1].

**OpenAI published its own call for limits, aimed at the industry.** In "People must remain in control of the future," Sam Altman, Greg Brockman and OpenAI say "there should be evolving limits on how smart superintelligence becomes relative to people," and that "progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place" [3]. They suggest the first threshold should focus on monitorability (whether humans can still watch what a model is thinking and doing), and propose a measure called perplexity, which OpenAI calls its closest approximation of model IQ, as a shared yardstick [3]. OpenAI says it will publish its perplexity progress over time [3].

The difference matters: OpenAI's essay calls for "common standards" among AI developers and a commitment "every frontier lab should be willing to make" [3]. It doesn't call for laws, regulators or government enforcement. It mentions OpenAI's own September pause in training its most capable models [3], but makes no new commitment like Anthropic's delay or waiting period.

## Why it matters

For most people, the AI risk that's hardest to picture is AI helping to build the next AI, faster than humans can check it. Both companies have recently said they're near or at their own warning lines for exactly that ([Anthropic](/posts/anthropic-may-imminently-meet-its-own-ai-acceleration-threshold/), [OpenAI](/posts/openai-gpt-6-2-astra-high-ai-self-improvement/)). Today, one of them put a number on how long it will wait before letting a new model help, and asked lawmakers to make every lab wait longer.

That's a real change in how the conversation sounds. "The government should be able to stop a training run" is now something a lab CEO is asking for in writing, and [California has a plan on paper](/posts/california-plan-to-shut-down-dangerous-ai/) that points the same way.

It's also worth being clear-eyed. A 14-day pause is something Anthropic chose, checks on its own, and can change. Nobody outside the company can currently confirm it's being followed. And as Amodei himself writes, "now everything is happening faster, and AI is surpassing human capabilities in domain after domain" [1]. A lab slowing down a little is good news inside a story that is still about speed.

## What you can probably ignore

**"Anthropic halted its next AI because something went wrong."** Amodei says plainly the delay wasn't caused by any safety or security incident, or a credible worry that one had happened [1]. It's a planned delay to raise the bar first.

**"The AI labs are begging to be shut down."** Neither essay asks for a halt to AI. Anthropic wants specific, limited government powers and waiting periods [1]. OpenAI wants industry standards, not government rules [3].

**"OpenAI and Anthropic just agreed on the rules."** They published on the same day and both talk about capability thresholds, but they disagree on who should enforce them. That's a debate starting, not a deal.

## Why it earned this rating

On the side of a higher number:

- A frontier lab delayed a major model and set itself a concrete, dated limit on using AI to speed up AI, the exact risk its own safety policy flagged [1].
- Both leading U.S. labs now say in writing that capability needs limits tied to safeguards [1][3].
- Anthropic says it will extend the delay if it's not satisfied by January [1].

On the side of a lower number:

- Nothing happened in the world: no incident, no harm, no new capability.
- These are essays and voluntary steps, not law. The 14-day window is short by Amodei's own standard, and outsiders can't yet check it.
- OpenAI made no new commitment beyond publishing a measurement.

This goes further than [Anthropic's earlier delay to lock the vault](/posts/anthropic-ipo-filing-delayed-training-to-lock-the-vault/), which I rated 5: that one was about protecting the model from theft, while this one puts a named waiting period on AI building AI itself, the exact risk this blog has rated 8 twice, and asks Congress to make waiting periods mandatory. That is why I landed on a **7**, even though the steps are voluntary and nobody outside can verify them yet. I didn't treat it as reason to lower the rating on [Anthropic nearing its own AI-acceleration line](/posts/anthropic-may-imminently-meet-its-own-ai-acceleration-threshold/): that post said it could come down if Anthropic added clear human checkpoints that outsiders can verify, and this is a promising start that nobody outside can verify yet. You may reasonably read it as more reassuring than I do.

## What I'm watching next

- **January.** Whether Anthropic starts pretraining then, extends the delay, and says what it changed.
- **Outside checking.** Whether METR or the UK AI Security Institute, both named in the essay as testing partners [1], can confirm the 14-day rule is followed.
- **The formal policy.** Whether the waiting period shows up in Anthropic's published safety policy, not just an essay.
- **Congress.** Whether any bill picks up the waiting period or the power to block a training run.
- **OpenAI's numbers.** Whether its promised perplexity reporting appears, and whether it attaches any threshold to it.

> **Bunker Check**
>
> **Current rating:** 7/10 · Pay Attention
>
> **Direction:** Holding
>
> **Could move higher if:** the delay is quietly dropped, another lab races ahead in the gap, or the waiting period turns out not to apply in practice.
>
> **Could move lower if:** the waiting period becomes written policy that outside evaluators confirm, other labs adopt something similar, or lawmakers turn it into a rule.

Bunker status: the shovel stays in the garage. One of the drivers just eased off the gas and asked for speed limits on the whole road. Nice to hear. We'll check the speedometer in January.

## Sources

1. Dario Amodei, "We Must Pace the Frontier, Part 2," November 2026 (primary source). https://darioamodei.com/post/we-must-pace-the-frontier-part-2
2. Insurance Journal, "Anthropic, OpenAI CEOs Call for Reining in Advanced AI Systems," December 1, 2026. https://www.insurancejournal.com/news/national/2026/12/01/893999.htm
3. Sam Altman, Greg Brockman and OpenAI, "People must remain in control of the future," OpenAI (primary source). https://openai.com/index/people-must-remain-in-control-of-the-future/
