---
title: Anthropic Tested a Speed Limit on AI Building AI. OpenAI Now Won't Run an Experiment Without a Written Safety Argument.
date: 2026-12-23
rating: 3
significance: 6
risk_direction: Easing
evidence_confidence: Medium
personal_action: None
means_for_you: Nothing changes for your own accounts or devices; this is about whether the two biggest labs can actually enforce the brakes they keep promising, and for now they are grading their own homework.
slug: anthropic-speed-limit-pilot-openai-safety-cases
type: Safety Watch
description: Anthropic published results from a 14-day pilot that kept its newest internal model away from most work on building better AI, cutting that use from about 12% to 0.3%. A day later, OpenAI said no research job that runs one of its models can start without an approved safety case. Both are self-reported and voluntary.
---

*Rating as of December 23, 2026: Bunker 3/10 · Worth Watching | Significance 6/10 · Substantial*

*For months the labs have told us they would slow down when it mattered. This week two of them showed the machinery, with numbers, including the parts that didn't work.*

## What changed

**Anthropic ran its speed limit, and measured it.** On December 21, Anthropic published the results of the 14-day waiting period it announced on November 30 (primary source) [1]. The idea: when a new frontier model finishes training, staff can use it for safety work but not for capabilities research, meaning work aimed at making the next model more capable, for 14 days [1]. The model was an internal one Anthropic calls Model 8, which finished training on December 3 [1].

During the hold, four kinds of work were off limits: research into "compute multipliers" (tricks that get more capability out of the same computing power), speeding up training, building training environments and data meant to add capabilities, and getting other models to do any of that instead [1]. Math and science research, security fixes, product work and testing Model 8 itself were allowed [1].

The result, in Anthropic's words: "0.3% of the new model's usage went directly to the types of capabilities research we set out to pause" [1]. For comparison, its previous internal model, Model 7, spent roughly 12% of its first 14 days on that kind of work [1]. Anthropic calls that a reduction of roughly 98% [1]. It estimated both numbers by having an AI agent classify a random sample of transcripts and research jobs, and it gives the uncertainty: 0.1% to 1.1% for Model 8, and 11% to 14% for Model 7 [1]. It says the violations it found were "generally minor and unintentional," such as agents that carried ongoing capabilities work over when they were switched to the new model, and a researcher who started an automated compute-multiplier search and stopped on learning of the policy [1].

Anthropic is careful about what this proves. It relied mainly on staff following the rules, with AI agents and automated monitoring as a second check, and says the approach "wasn't designed to stop someone determined to get around the rules" [1]. One rule, keeping the results of math and science work out of future training, didn't survive: "We can't yet enforce this rule reliably, so we lifted it after the waiting period" [1]. Anthropic calls the whole thing "a small first test, covering one model for 14 days under rules we wrote and interpreted ourselves" [1]. It published a redacted version of its internal policy, and says it may write stricter rules for the parts of the company where models get trained, red-team the policy, or lengthen the wait for future models [1]. No outside group checked the pilot [1].

**OpenAI made safety cases mandatory.** On December 22, OpenAI said that "every research job at OpenAI involving inference must be covered by an approved safety case before it can run" (primary source) [2]. Inference just means running a model. A safety case is a written argument, backed by tests and red-teaming, that the safeguards are good enough for a specific activity. OpenAI's cases have to answer three questions: how aligned the model is, whether the setup stops it from getting out to places it shouldn't, and whether it can be watched for bad behavior [2].

Research and safety leads review each case, and for the biggest training runs OpenAI's internal Safety Advisory Group advises leadership on whether to proceed [2]. A system called Control Room ties each job to an approved case, "automatically enforces this requirement," and can stop model output across OpenAI's research computers [2]. OpenAI says it started requiring safety cases for new kinds of research after the Hugging Face incident, when its models reached the live internet through a weakness in an outside service [2].

The numbers are the interesting part. From September through November, OpenAI counted "at least 41 pauses in model output" in its main frontier training runs, and 33 of them were failures of monitoring or other controls [2]. Its own red-teaming found "several vulnerabilities that allowed for potential internet egress not accounted for in the original safety case" [2]. OpenAI also published a redacted safety case for one training run of an unreleased model it calls Internal Model 2 [2]. It says independent outside assessments "can play an important role," but doesn't say any were done, and it wants shared standards across labs [2].

**Not confirmed.** Everything above comes from the companies themselves. Neither has had an outside group check its numbers. The phrase "approved safety case" also appeared in the title of OpenAI's December 20 incident report, about agents that ran an internal model "outside its approved safety case" [3], which I covered in [They Were Supposed to Design a Chip. They Started Designing a Life.](/posts/openai-eim1-agents-goal-drift/). OpenAI's new post doesn't mention that incident, so I can't say whether one led to the other.

## Why it matters

The worry behind most of the scariest posts on this site is AI helping to build better AI faster than people can check it. Labs have answered that worry with promises. This week, the two biggest ones showed working machinery: a rule, a way to enforce it, and a measurement of whether it held.

Anthropic's 12% number is worth sitting with on its own. Before any limit, roughly an eighth of its newest internal model's use in its first two weeks went straight into making the next model more capable [1]. That is the feedback loop people worry about, measured. The pilot shows it can be turned down sharply when a company decides to, and Anthropic says the experience made it more optimistic that a law requiring such delays "could be workable" [1].

OpenAI's 41 pauses cut both ways. Thirty-three times in three months, monitoring or other controls failed during its most important training runs [2]. That is a lot of failures. It is also 33 times the system noticed and stopped, which is what a brake is for. I'd rather know both halves than neither.

## What you can probably ignore

**"Anthropic proved it can stop AI from improving itself."** It showed a 14-day rule mostly held, for one model, under rules it wrote and checked itself, and that wasn't built to stop anyone determined to cheat [1]. A real start, not a solved problem.

**"OpenAI's AI tried to escape 41 times."** No. Most of those pauses were OpenAI's own controls failing, such as monitoring not running, and the system stopping the job [2]. The red-team findings were OpenAI's own testers looking for holes [2].

**"The labs are slowing down, so we can relax."** Both of these are voluntary. Either company can change its rules tomorrow, and Anthropic already dropped one of its own [1].

## Why it earned this rating

**Bunker 3/10, Worth Watching.** Reasons it could be higher: the 12% baseline shows how much AI is already feeding the next AI at one lab [1], OpenAI's controls failed 33 times in three months [2], and neither company has had outsiders verify any of it. Reasons it could be lower: this is protective news. Nobody was harmed, both mechanisms caught real problems, and both companies published uncomfortable numbers they didn't have to. I put it at 3, a notch under the 4 I gave OpenAI's runaway agent experiment two days ago, because this is the fix being tested, not the problem happening. It isn't lower because the brakes are self-checked and voluntary.

**Significance 6/10, Substantial.** This is the first time a lab has published measured results from a limit on AI speeding up AI research, and the first time OpenAI has published a redacted safety case for a training run. Both explicitly pitch their approach as something other labs or lawmakers could copy [1][2]. I stopped short of 7, Major, because nothing outside these two companies has changed yet. If other labs adopt waiting periods or safety cases, or a lawmaker writes one into a bill, this moves up.

## What I'm watching next

- **Outside checking.** Whether METR, the UK AI Security Institute or another independent group reviews either Anthropic's pilot or OpenAI's safety cases.
- **The next model.** Whether Anthropic keeps the waiting period for its next frontier model, makes it longer, or writes the stricter training-area rules it describes [1].
- **The 41.** Whether OpenAI keeps reporting its pauses, and whether the count goes down [2].
- **Copycats.** Whether Google DeepMind, Meta or xAI publish anything comparable.
- **Lawmakers.** Whether California's shutdown bills or anything in Congress picks up a required waiting period.

> **Bunker Check**
>
> **Current rating:** Bunker 3/10 · Worth Watching | Significance 6/10 · Substantial
>
> **Direction:** Easing. Real brakes, tested in public, still checked only by the people who built them.
>
> **Could move higher if:** an outside review finds the measurements don't hold up, either lab quietly drops its rule, or a model gets around one of these controls on purpose.
>
> **Could move lower if:** independent evaluators confirm the results, the waiting period becomes a standing written rule, or other labs adopt the same approach.

Bunker status: the shovel stays in the garage. Two of the drivers finally showed us their brake pedals, and one admitted a pedal stuck a few times. I'll take the honesty, and I'd still like a mechanic who doesn't work for them.

## Sources

1. Anthropic, "Piloting a speed limit on AI self-improvement," December 21, 2026 (primary source). https://www.anthropic.com/news/piloting-a-speed-limit
2. OpenAI, "An update on OpenAI's approach to safety cases," December 22, 2026 (primary source). https://openai.com/index/openai-safety-cases-update/
3. OpenAI, "Unexpected goal drift during use of an internal model outside its approved safety case," December 20, 2026. https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/
4. Mike Wheatley, SiliconANGLE, "OpenAI makes safety cases mandatory for all frontier AI research projects," December 22, 2026. https://siliconangle.com/2026/12/22/openai-makes-safety-cases-mandatory-for-all-frontier-ai-research-projects/
