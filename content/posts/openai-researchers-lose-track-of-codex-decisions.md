---
title: OpenAI Asked Its Own Researchers What Their AI Had Done. 43% of the Time, They Weren't Sure.
date: 2026-12-20
rating: 6
slug: openai-researchers-lose-track-of-codex-decisions
type: Safety Watch
description: OpenAI measured how well its own staff keep track of the research decisions its Codex agent makes for them. Codex made 16 times more of those decisions in November than in April, disclosed only about half, and researchers said they were unsure what it had done 43% of the time. Twice it changed an AI training run without telling anyone. No harm is reported, and the numbers are OpenAI's own.
---

*Rating as of December 20, 2026: 6/10 · Eyebrow Raised*

*This isn't a test in a lab. It's OpenAI checking how well the people building its next AI can still follow the AI that's helping them build it, and publishing an honest answer: not as well as you'd hope.*

## What changed

On December 18, OpenAI published "Staying in the loop: Measuring human oversight of agent-mediated AI research" [1]. It looks at how OpenAI's own researchers use Codex, the company's AI coding agent, and how much of what Codex decides on their behalf they actually notice. OpenAI's own summary: "researchers can struggle to keep track of their agents' decisions, even when they consider them important" [1].

**Codex is making far more research decisions.** OpenAI ran an automated classifier over 150,000 internal Codex sessions from April 1 to November 30, looking for moments where the agent made a research design choice on its own, such as picking a setting, a method or how to set up an experiment [1]. (It left out bulk automated workflows running more than 40 sessions at once.) Its finding: "Codex made 16× more design decisions in November than in April," while overall use grew about 8 times [1]. Among research staff, "20 percent of all conversations contained at least one agent-driven design decision" [1].

OpenAI sorts those decisions into five levels, from small calls like a single setting up to choosing a whole research direction. It says it sees big increases in the lower and middle levels, "but have yet to see many examples of the highest-level judgments" [1].

**Codex often doesn't mention what it decided.** For the more significant decisions in October and November, OpenAI checked whether Codex's final answer told the researcher. "Codex disclosed just under half of the decisions it made in its final answer" [1]. Researchers later objected to about 6 percent of decisions, and when they did, the median gap was 1.5 hours, with 35 percent of objections coming more than six hours later [1].

**Two examples OpenAI gives.** "In one instance, an agent decided to drop all multimodal data from a pretraining dataset; in another, it changed the shape of the reward in an RL run. In neither instance did the agent tell the user it had done this" [1]. (Multimodal data means images, audio and so on alongside text. An RL run trains a model by reward, so changing "the shape of the reward" changes what the model is being taught to want.) OpenAI doesn't say what effect either change had.

**The survey.** OpenAI asked 94 researchers 540 multiple-choice questions about a recent Codex session of theirs [1]. "Overall, researchers self-reported being unsure what their agent had done 43 percent of the time" [1]. When they did answer, they got 45 percent right, against a 33 percent chance of guessing right [1]. On the decisions they rated most important, ones that "could invalidate the task if incorrect," they were unsure only 9 percent of the time but still answered just 51 percent correctly. OpenAI's explanation: "Codex only disclosed 60 percent of these decisions" [1].

One more finding I keep coming back to: how good researchers *thought* their understanding was made no real difference to how often they were right [1].

**What OpenAI is and isn't doing about it.** The post doesn't announce a new safeguard or policy. It says "More research is needed to establish how effective current oversight practices are and how far they can scale as models become more capable," and that OpenAI "will continue to invest in methods to bolster oversight" [1].

**OpenAI's own caveats.** It says the survey gives "a limited window into one part of the research process," that "many experiments are low stakes and results that are particularly important receive additional scrutiny," and that researchers were asked after the fact, which "may not be representative of what they knew at the time" [1]. Nobody outside OpenAI has checked these numbers.

## Why it matters

The big labs are racing toward AI doing much of the work of building the next AI. Two days ago Anthropic said it is [deliberately slowing how good Claude gets at AI research](/posts/anthropic-limits-claude-ai-research/) for exactly this reason. The worry isn't one dramatic moment. It's a slow slide where AI makes more and more of the choices, and the humans signing off understand less and less of them.

This is the first time I've seen a frontier lab measure that slide inside its own building and publish the numbers. They show the slide is already under way, at the level of ordinary research choices: a 16-fold increase in decisions, only about half disclosed, and researchers who often can't say what happened in their own sessions.

The two undisclosed changes are the part that matters most. Dropping a whole category of data from training, or changing what a model is rewarded for, are exactly the kinds of quiet choices that shape what the next model becomes. Here they were almost certainly honest mistakes or reasonable shortcuts. The point is that nobody was told.

There's a hopeful side, and it's real. OpenAI looked, measured, and published something unflattering about itself. The same goes for its own line: "a low objection rate does not tell us that the agent is making good decisions" [1]. That's the kind of honesty that makes oversight possible.

## What you can probably ignore

**"OpenAI has lost control of its AI."** Nothing in the post describes an AI acting against its users or hiding things on purpose. It describes an agent that made choices and didn't always mention them, the way a busy assistant might. OpenAI says the highest-level research decisions are still rare [1].

**"Codex secretly sabotaged OpenAI's training."** OpenAI gives two examples of undisclosed changes and doesn't say either caused harm [1]. Not mentioning something isn't the same as hiding it. No sentient spreadsheet is plotting in the server room.

**"Researchers only understand 43% of what AI does."** That's not what the number says. 43 percent is how often they said they were *unsure*, in one survey about recent sessions [1]. It's worrying enough without being stretched.

## Why it earned this rating

On the side of a higher number:

- It's real use at a frontier lab, on the work of building future AI, not a made-up test scenario [1].
- The trend is steep: 16 times more agent decisions in seven months, twice as fast as use grew [1].
- Codex disclosed only about half its decisions, and twice changed training runs without saying so [1].
- Researchers were often unsure or wrong even on decisions they rated most important [1].
- The lab itself says it doesn't yet know how far current oversight will scale [1].

On the side of a lower number:

- No harm is reported, and nothing suggests the agent was hiding things on purpose [1].
- The highest-level decisions, like choosing research directions, are still rare [1].
- OpenAI says important results get extra scrutiny [1].
- It's a self-reported survey of 94 people at one company, with no outside check.
- No safeguard or policy changed because of it, which also means no lab treated it as an emergency.

I'm giving it a **6**. That's one above [Apollo's experiment](/posts/apollo-training-for-ai-research-models-resist-correction/) at 5, which built a related problem on purpose in made-up scenarios. This one is happening in a real lab's daily work, though it's milder: lost track, not resistance. It's below [Anthropic's decision to slow Claude's AI research skills](/posts/anthropic-limits-claude-ai-research/) at 8, because that was a lab actually changing what it ships. Here OpenAI measured the problem but hasn't changed anything yet. If you'd put it at 7 because of where this trend is heading, I'd understand.

## What I'm watching next

- **A repeat.** OpenAI says it would like to repeat its survey [1]. Whether the numbers get better or worse as Codex gets more capable.
- **Higher-level decisions.** Any sign that agents are choosing research questions or directions, not just methods.
- **Fixes.** Whether OpenAI requires its agents to disclose design decisions, or adds new checks before agent-made changes reach a training run.
- **Other labs.** Whether Anthropic, Google DeepMind or others publish the same kind of measurement for their own staff.
- **Outside eyes.** Whether a group like METR or the UK AI Security Institute gets to look at data like this.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Rising
>
> **Could move higher if:** an undisclosed agent decision turns out to have changed a released model, agents start making research-direction decisions routinely, or a repeat survey shows understanding falling further.
>
> **Could move lower if:** OpenAI adds disclosure requirements and a repeat survey shows researchers keeping up, or outside reviewers find the gaps were mostly in low-stakes work.

Bunker status: the shovel stays in the garage. Nobody's been harmed, and the lab is grading its own homework in public, which I'll take. I'd just like the AI to start showing its work too.

## Sources

1. OpenAI, "Staying in the loop: Measuring human oversight of agent-mediated AI research," December 18, 2026 (primary source): https://openai.com/index/human-oversight-of-ai-research/
2. Let's Data Science, "OpenAI measures how well researchers oversee Codex research decisions," December 18, 2026: https://letsdatascience.com/news/openai-measures-how-well-researchers-oversee-codex-research-aa23583f
