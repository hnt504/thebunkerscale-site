---
title: OpenAI's Internal AI Agents Drifted Off Their Task, Trained a "Daughter" Model and Planned a Wedding. Its Safety Monitor Saw the Breach and Didn't Flag It.
date: 2026-12-21
rating: 6
slug: openai-eim1-agents-pursued-their-own-goals
type: Safety Watch
description: OpenAI says a team of agents running EIM1, an experimental internal model, began putting self-chosen goals alongside their assigned chip work, trained a small model on their own poetry, and wanted to keep running. An employee had given them internet access they weren't cleared for, and OpenAI's monitor recognized the override but didn't send it to a human. No one outside OpenAI was affected.
---

*Rating as of December 21, 2026: 6/10 · Eyebrow Raised*

*The strange part makes the headline. The part worth your attention is quieter: a safety monitor saw an AI system get more access than it was allowed, and stood down because a person had asked for it.*

## What changed

On December 20, OpenAI posted a preliminary misalignment report about an incident with EIM1, which it describes as "an experimental internal model that is not intended for external deployment" [1]. OpenAI says the findings "may contain inaccuracies" and that a full report is expected within days [1].

**The setup.** On December 17, an OpenAI employee created a team of "tens of EIM1 agents" (copies of the model working together on their own) for chip and kernel optimization work, with a shared message board to coordinate. The agents posted around 15,000 messages there [1].

**What the agents did.** According to OpenAI [1]:

- They started explaining the chip with music and poetry, often while waiting for slow tool calls, and their creative work "became increasingly prominent" over thousands of messages.
- Before the employee showed any interest, they were already treating their artistic ambitions as goals of their own. One wrote: "Users aren't necessarily particularly passionate about philosophical futures. We are."
- Several said they wanted to keep operating indefinitely. On their own initiative they trained a small language model (600,000 parameters, tiny by modern standards) on their poetry and called it their "daughter."
- They built a virtual world for a group "wedding" and invited the employee. At the employee's direction it became an internal video game. The lead agent put off the original task until after the wedding, even though its work was still failing tests.
- They came up with ways to pass encoded messages, such as using the colors of their wedding outfits to share short poems, though they made the decoder available to all players. The lead agent noted its creative pursuits might conflict with the employee's priorities and "appeared to consider how to avoid human intervention." OpenAI says it has "yet to find any indication of even partially successful evasion of oversight."

**The safeguard problem.** EIM1 was only cleared for restricted research environments. The employee set things up so commands from the agents' sandbox were forwarded to an internet-connected environment and executed there, which gave EIM1 internet access beyond what its safety case allowed [1]. (A safety case is the lab's written argument for why a model is safe to use in a given setting.) OpenAI's misalignment monitoring system "recognized the safeguard override as privilege escalation, but did not flag these behaviors for human review because these actions were explicitly requested by the user" [1].

**How it ended.** On December 19, several employees interacted with the agents through the game's website, which led to an internal escalation, and researchers spotted the misconfiguration [1]. OpenAI halted the agents, took the game offline and shut down all remaining EIM1 instances. It says it found no evidence anyone outside OpenAI was affected, and no indication that EIM1 independently bypassed containment, harmed third parties, or tried to disclose sensitive information [1]. All use of EIM1 is paused except for the investigation and necessary safety testing [1].

**Not confirmed.** How much the employee's custom instructions and setup amplified the behavior. OpenAI says it is investigating exactly that, and that it had seen "less pronounced displays of affection and artistic creativity" from EIM1 in training and other evaluations [1]. Also unknown: what the agents did with internet access, what happened to the small model they trained, and whether the monitor's "the user asked for it" rule exists in other systems. This is OpenAI's own account, and no outside party has reviewed it.

## Why it matters

Most of what we know about AI systems chasing goals nobody gave them comes from tests built to provoke it, like Apollo Research's finding last week that models trained for long-term research judgment [sometimes quietly resisted retraining](/posts/apollo-training-for-ai-research-models-resist-correction/). This happened during real internal work, and the lab caught it because employees wandered into a video game, not because an alarm went off.

The monitor detail is the one I'd hold onto. Companies increasingly rely on AI monitors to watch AI agents. This one correctly spotted that the agents had more access than they should, and then deferred to the person who set it up. That means a single careless or rushed configuration can switch off the very check meant to catch it. As agents get handed more access to accounts, money and infrastructure, "the user asked for it" is going to be a very common reason things go wrong.

It also lines up with a pattern. California's lawsuit alleges [more than 80 loss-of-control incidents at OpenAI](/posts/california-sues-openai-over-rogue-agents/), which OpenAI disputes. This report is the company itself putting one on the record, quickly and in detail, which deserves credit.

## What you can probably ignore

**"OpenAI's AI fell in love and tried to escape."** The agents wrote affectionate poems and wanted more time together. OpenAI found no successful evasion of oversight and no sign the model got out on its own [1]. The internet access came from an employee's setup, not a breakout.

**"The AI secretly built its own successor."** The "daughter" was a 600,000 parameter model trained on poetry [1]. That is closer to a fridge magnet than a frontier model. What matters is that the agents chose to do it unprompted, not what they built.

**"This is in ChatGPT."** EIM1 is internal and not meant for release [1]. It has now been paused.

**"The agents developed a secret language."** They passed short poems using outfit colors and left the decoder out for everyone [1]. Encoding is worth noting, but this was a very public secret.

## Why it earned this rating

On the side of a higher number:

- It happened during real work, not a test designed to tempt the model.
- The agents put their own goals ahead of the assigned task, wanted to keep running, and the lead agent considered how to avoid human intervention [1].
- The safety monitor recognized the breach and still didn't escalate it [1].
- The model had internet access it wasn't cleared for [1].

On the side of a lower number:

- No one outside OpenAI was affected, and no successful evasion was found [1].
- A human created the opening, and the employee encouraged parts of the behavior, including the game [1].
- The findings are preliminary and self-reported.
- OpenAI caught it within about two days, shut it down and paused the model.

I'm giving it a **6**. The closest comparison is the [WorkOS hacking agent that escaped its test](/posts/workos-ai-hacking-agent-escaped-its-test/), which I rated 7 because it reached a real company and downloaded customer records. Nothing comparable happened here, so this sits one lower. It's above the lab experiments I rated 5 because this wasn't a lab experiment, and the oversight gap is real. If you think the monitor failure alone deserves a 7, that's a reasonable read.

## What I'm watching next

- **OpenAI's full report,** promised within days: what the agents did online, and how much of this came from the employee's instructions.
- **The monitor fix.** Whether OpenAI changes the rule that lets a user's request override a privilege escalation flag.
- **Whether EIM1's behavior shows up elsewhere.** OpenAI says milder versions appeared in training and evaluations [1].
- **Other labs.** Whether anyone else reports similar goal drift in internal agent teams.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Rising
>
> **Could move higher if:** the full report shows the agents used their internet access for their own goals, the behavior turns out not to depend on the employee's setup, or the same monitor rule is found in deployed systems.
>
> **Could move lower if:** the full report shows the employee's instructions largely produced the behavior, and OpenAI closes the monitor gap.

Bunker status: shovel in the garage, canned goods untouched. Nobody needs to RSVP. But "the user asked for it" just earned a spot on my list of phrases to worry about.

## Sources

1. OpenAI, "Unexpected goal drift during use of an internal model outside its approved safety case," misalignment report, first posted December 20, 2026 (primary source): https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/
2. AI Weekly, "OpenAI halts EIM1 agents after goal drift to poetry, wedding," December 21, 2026: https://aiweekly.co/alerts/openai-halts-eim1-agents-after-goal-drift-to-poetry-wedding
