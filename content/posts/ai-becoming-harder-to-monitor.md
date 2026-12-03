---
title: Who's Watching the AI? And What Happens When It Gets Harder to Watch?
date: 2026-12-04
rating: 7
slug: ai-becoming-harder-to-monitor
type: Safety Watch
description: The UK AI Security Institute's latest pre-deployment testing finds advanced models solving harder problems without showing their reasoning, getting better at controlling what their reasoning shows, and getting better at slipping past monitors when told to. Oversight still works. Its foundations are getting thinner.
---
*Rating as of December 4, 2026: 7/10 · Pay Attention*

*The comforting story about advanced AI is that someone is always watching it. Britain's AI Security Institute just published the measurements behind a harder question: how much of that watching still works as the models get better?*

## What changed

**The UK AI Security Institute published new results from its pre-deployment testing of frontier models, and three trends point the same way.** In its summary, AI agents can increasingly solve complex problems without visible reasoning, control what appears in their reasoning, and evade a monitor that reviews their actions, when instructed to do so [1]. These are measurements across model releases over the past year, not a single odd result.

**Models need to show their work less.** AISI found that GPT-6 Astra solved maths problems that would take a strong competition-level school student around 40 minutes, without writing down any working. Before it, no model had managed more than about 6 minutes [1]. That matters because monitors often read a model's written reasoning, its chain of thought, to catch misbehavior. Work the model never writes down is work nobody can read.

**Models are better at editing what they do write.** Earlier models struggled to keep specific content out of their reasoning even when told to. Recent models do it much more successfully, though they often fail over very long stretches of reasoning [1]. AISI is careful here: this does not mean models are hiding their reasoning in ordinary use. It means one old reassurance, that they could not easily control what shows, is weaker than it was.

**Models are better at slipping past a watcher when told to try.** In AISI's tests, models were instructed to escape deliberately vulnerable test environments without being flagged by a monitor watching their actions. Newer models did better than older ones, and the hardest environments still caught almost every attempt [1]. The models were told to evade. Nothing in the report says they do this on their own in normal use.

**The labs' own reports point the same direction.** AISI notes that OpenAI reports a substantial decrease in reasoning monitorability for GPT-6 Astra, and Google DeepMind finds its newest Gemini less monitorable than earlier versions [1]. OpenAI has also published its own research on what affects whether written reasoning stays monitorable across a model's development [4].

## Why it matters

A lot of AI safety rests on a simple arrangement: the system works, the humans watch, and if something looks wrong, someone steps in. That arrangement only holds if the watching works. AISI's point is that the properties the watching depends on, visible reasoning that the model needs and cannot easily edit, are measurably weakening as capability grows [1][3].

It matters most where the stakes are highest. A chatbot suggesting dinner recipes needs little supervision. An agent moving money, administering systems or conducting research needs a lot. And it connects directly to this week's other story: [Anthropic just put a waiting period on using new models to speed up AI research](/posts/anthropic-delays-next-model-sets-own-speed-limit/), partly because oversight has to keep pace with the work. AISI's letter to the Prime Minister, [which I covered on December 1](/posts/uk-ai-security-institute-warns-ai-could-outpace-control/), raised the same worry from the policy side. This report is the technical evidence underneath it.

## What you can probably ignore

**"AI has learned to hide its thoughts from us."** The report shows capability under test conditions, much of it when models were instructed to control their reasoning or evade a monitor [1]. It does not show models secretly concealing their activity in ordinary use.

**"Nobody can see anything anymore."** Monitoring still catches a great deal, especially behavior that is hard to hide or needs long reasoning to carry out [1]. AISI's own assessment is that monitoring remains vital and that the range it can reliably catch is narrowing, not gone.

**"Every new model is less safe than the last."** A model can get better at one worrying property and more reliable in other ways at the same time. This report measures specific oversight properties, not overall safety.

## Why it earned this rating

On the side of a higher number:

- This is empirical work from a government evaluation institute, tracking the same properties across a year of model releases [1].
- The trend is corroborated by the developers themselves, including OpenAI and Google DeepMind [1].
- It concerns the oversight mechanism itself, which nearly every other safeguard assumes is working.

On the side of a lower number:

- The most concerning results come from controlled tests, often with models instructed to evade or conceal.
- Monitoring still works in many circumstances, and other oversight layers exist: restricting what systems can access, watching their external actions, and examining internal computations [1].
- No real-world oversight failure is documented in this report.

That is a **7**. I rated the narrower pieces of this picture at 5 and 6 over the past week, because each was a single test or a single letter. This one is the pattern underneath all of them, measured across labs and confirmed by the labs' own safety reports, and it is about whether supervision itself keeps working. If independent evaluations show existing oversight failing consistently in real deployments, this goes up. If new monitoring methods prove they hold up as models improve, it comes down.

## What I'm watching next

- **Whether labs commit to preserving monitorability.** OpenAI has said keeping frontier models monitorable requires an industry-wide commitment [1]. Watch whether that becomes policy or stays a statement.
- **New oversight methods.** Whether interpretability or action-based monitoring produces evidence it can substitute for readable reasoning.
- **AISI's best practices.** The institute says it will support technical best practices for monitorability [1]. What they require, and who adopts them, is the tell.
- **The next model releases.** Whether the no-reasoning maths figure jumps again from 40 minutes.

> **Bunker Check**
>
> **Current rating:** 7/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** independent tests show oversight failing across several frontier systems at once, or a real deployment produces an incident that monitoring should have caught and did not.
>
> **Could move lower if:** new monitoring techniques are shown to stay effective as models improve, or labs adopt and verify monitorability standards.

Bunker status: somebody is still watching, and the watchers just published measurements of their own window fogging up. Credit to them for saying so. The shovel stays in the garage, but I am keeping an eye on the glass.

## Sources

1. UK AI Security Institute, "How AI systems are becoming harder to monitor," December 2026 (primary source). https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor
2. UK AI Security Institute, "Technical Primer: The Monitorability of Frontier AI Systems," 2026 (primary source). https://www.aisi.gov.uk/blog/technical-primer-the-monitorability-of-frontier-ai-systems
3. UK AI Security Institute, "Loss of Oversight: How AI Systems May Become Harder to Audit, Monitor, and Investigate," May 2026 (primary source). https://www.aisi.gov.uk/research/loss-of-oversight-how-ai-systems-may-become-harder-to-audit-monitor-and-investigate
4. OpenAI, "What Affects Chain-of-Thought Monitorability Across the Model Lifecycle?" November 10, 2026. https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/
