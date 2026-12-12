---
title: Anthropic Raised Its Own Risk Ratings Because Its Newest AI Got Better. Nothing Went Wrong First.
date: 2026-12-12
rating: 7
slug: anthropic-raises-its-own-misalignment-and-ai-research-risk-ratings
type: Safety Watch
description: Anthropic says the risk of catastrophe from an AI pursuing goals its makers didn't intend has gone from "very low" to "low," and it can no longer confidently call the risk from AI automating AI research "low." The reason is a stronger internal model it calls Model 7, not an incident. Pretraining of its next big model stays on hold until at least January.
---
*Rating as of December 12, 2026: 7/10 · Pay Attention*

*Most risk ratings go up after something goes wrong. This one went up because the company looked at how good its own unreleased AI has become and decided its old reassurances no longer held.*

## What changed

On December 10, Anthropic published two updates to the Risk Report it released in August (primary source) [1]. A Risk Report is the company's own written assessment of how likely its AI systems are to contribute to a catastrophe, and why. Two of its judgments moved.

**Misalignment: from "very low" to "low."** Misalignment means an AI pursuing goals its makers didn't intend, including working against the people overseeing it. In August, Anthropic says, the evidence pointed to "very low" risk, but "we rated it 'low' as a precaution while we analyzed several cybersecurity evaluation incidents" [1]. Now it calls the risk "low" on the evidence itself, and says the risk "has increased since August" [1].

The reason, in Anthropic's words: "our current best model (referred to as 'Model 7' in our updates) is substantially more capable than the models covered by our August Risk Report" [1]. Model 7 is an internal model. The announcement describes it being deployed inside the company and doesn't say whether or when the public will get it [1]. Anthropic is explicit that this update "is not based on any internal incident or specific observation about alignment-related behavior" [1].

According to Al Jazeera, which read the full 81-page alignment update, Anthropic writes that Model 7 has "strong covert capabilities," meaning skill at doing things without being noticed, and that this raises "plausible, more pessimistic interpretations of the evidence that we cannot conclusively rule out" [2]. The same report says: "Over several weeks of internal use, we have seen no reason to believe that subversion that would significantly increase the risk of catastrophic harm is actually happening" [2]. I couldn't open the full update myself in this run, so those quotes are as Al Jazeera reports them.

**AI doing AI research: from "low" to "uncertain."** This is the risk that AI speeds up the building of AI faster than people can keep it safe. Anthropic says "uncertain" means "we can no longer confidently say that the risk is low, although we think calling it 'medium' or 'high' would be an overstatement" [1].

Two reasons stand out:

- **What the models can do.** "We have not fully automated AI R&D," Anthropic writes, but it has "started to see some cases where models develop an improvement on their own from start to finish that's good enough to be used directly in production" [1].
- **Who could steal them.** "We don't think any frontier model developer currently has strong enough security measures to stop the most sophisticated, well-resourced threat actors from stealing model weights" [1]. Model weights are the trained model itself, the file that is the AI.

**What Anthropic says it's doing about it** [1]:

- Pretraining (the first, biggest stage of building a new model) for its next frontier model stays delayed "until January" while it improves weight security and alignment, and "we'll delay it further if we aren't satisfied with our progress." Smaller experiments and further training of existing models continue.
- Its Responsible Scaling Officer, the executive in charge of its safety policy, now has to approve a risk assessment before "each substantially more powerful training run or deployment."
- Its most capable models are being trained and run on "highly restricted computing clusters," which it calls "an early stage of a larger model-weight security program."
- It's "experimenting with a 14-day waiting period" before using new frontier models to improve future AI. That waiting period "was not in effect for the models described in our Risk Updates and may be revised."

Al Jazeera also reports that Anthropic has moved more than 100 staff to alignment and security work [2]. That figure isn't in the announcement I read.

**What's not confirmed:** how much Model 7 actually speeds up Anthropic's research, whether any outside evaluator has checked these updated judgments, and when Model 7 might be released. Anthropic says its "new assessment partly relies on subjective judgments" and plans its next full Risk Report "in the coming months" [1].

## Why it matters

These ratings are a company grading its own homework, and it graded itself worse. That's unusual and worth noticing. Nothing forced this: no incident, no regulator, no leak. Anthropic looked at a better model and decided the case it made in August, that catastrophe from a misbehaving AI was very unlikely, no longer holds at that strength.

It also tells us where the frontier is. Model 7 isn't public. The most capable AI Anthropic has is now good enough that its maker can't confidently rule out the pessimistic reading of its own test results, and good enough that some of its improvements to AI go straight into production without a person doing the work. That's the [AI-speeding-up-AI story I've been following](/posts/anthropic-may-imminently-meet-its-own-ai-acceleration-threshold/), now written into the company's formal risk assessment rather than an investor filing.

The weight-security admission matters too. Anthropic is saying, about the whole industry including itself, that a well-funded state hacking team could probably take these models if it tried. That matches [the security reviews the Financial Times reported](/posts/openai-anthropic-rand-level-3-security/) last week, and it's coming from inside a lab this time.

For an ordinary reader, nothing here changes what the Claude on your phone does today. It changes how confident the people closest to the most powerful systems are about what comes next.

## What you can probably ignore

**"Anthropic admits its AI has gone rogue."** No. Anthropic says the update is not based on any incident or any observed misbehavior, and that over weeks of internal use it has seen no reason to believe harmful subversion is happening [1][2].

**"AI is now building itself."** Anthropic says plainly, "We have not fully automated AI R&D," and that calling the risk "medium" or "high" would be an overstatement [1]. Some cases of a model producing a usable improvement on its own is not an AI designing and training its successor. My laptop also occasionally finishes a sentence for me, and nobody has asked it to run the company.

**"Anthropic just stopped building AI."** It paused one thing, the big first stage of its next frontier model, until at least January [1]. Other work continues, and this delay was first announced at the start of December [3].

## Why it earned this rating

On the side of a higher number:

- A frontier lab formally raised its own estimate of catastrophic misalignment risk, for capability reasons rather than one bad day [1].
- It can no longer confidently say AI-accelerated AI research is low risk, and it reports models producing production-ready improvements on their own in some cases [1].
- It says no developer can currently stop the most capable attackers from stealing model weights [1].
- The 14-day waiting period I wrote about on December 1 turns out not to have applied to these models, and may be revised [1][3].

On the side of a lower number:

- "Low" is still low, and Anthropic rejects "medium" or "high" for AI research risk [1].
- No incident, harm, or observed misbehavior triggered it [1][2].
- The model isn't public, and the company is slowing down rather than speeding up: pretraining is delayed, approvals are tighter, and compute is locked down [1].
- It's the company's own judgment, partly subjective by its own account, and not yet checked by anyone outside [1].

I put this at **7**, in **Pay Attention**. That's level with [Anthropic's December 1 speed limit](/posts/anthropic-delays-next-model-sets-own-speed-limit/) and [the UK's findings that AI is getting harder to monitor](/posts/ai-becoming-harder-to-monitor/), and a notch below [Anthropic's filing that it had met its AI research threshold](/posts/anthropic-may-imminently-meet-its-own-ai-acceleration-threshold/) at 8. That filing was about crossing a specific line in its rules. This is the company's own risk judgment moving in the same direction, carefully, with the labels still at "low" and "uncertain." If you'd rate it 8 because a lab saying "we can no longer confidently say the risk is low" about its own unreleased AI is a big deal, that's a reasonable reading. I held at 7 because nothing has happened yet, and the response is the cautious kind.

## What I'm watching next

- **January.** Whether pretraining starts, or Anthropic says it isn't satisfied and extends the delay [1].
- **The next full Risk Report,** due "in the coming months" [1], and whether either rating moves again.
- **Outside checking.** Whether METR or the UK AI Security Institute review the updated assessments.
- **Model 7's release.** Whether it ships publicly, to whom, and with what limits.
- **The 14-day waiting period.** Whether it becomes a firm rule or gets "revised" [1].
- **Other labs.** Whether OpenAI, Google DeepMind and others publish comparable assessments of their own internal models. Interesting Engineering reports that Anthropic is urging them to [4].

> **Bunker Check**
>
> **Current rating:** 7/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** the next Risk Report moves misalignment or AI research risk to "medium" or above, the pretraining delay is dropped without the promised improvements, or an outside evaluator finds Model 7's hidden-action abilities are worse than Anthropic reports.
>
> **Could move lower if:** outside evaluators back Anthropic's reading of the evidence, the weight-security program reaches a level built for state attackers, or the 14-day waiting period becomes a checked, written rule.

Bunker status: the shovel stays in the garage. The people who built the car just told us it's faster than they expected and they're not totally sure about the brakes, so they've parked the next one. That's the right instinct. I'd still like a second mechanic.

## Sources

1. Anthropic, "Updating the alignment and AI R&D risk assessments from our August Risk Report," December 10, 2026 (primary source). https://www.anthropic.com/news/risk-report-updates
2. John Power, Al Jazeera, "Anthropic says 'catastrophic' AI risks have grown since last assessment," December 11, 2026. https://www.aljazeera.com/economy/2026/12/11/anthropic-says-catastrophic-ai-risks-have-grown-since-last-assessment
3. The Bunker Scale, "Anthropic Pushed Its Next Big Model Back to January and Gave Itself a Speed Limit," December 1, 2026. https://thebunkerscale.com/posts/anthropic-delays-next-model-sets-own-speed-limit/
4. Interesting Engineering, "Anthropic raises frontier risk ratings, pauses training as models improve themselves," December 10, 2026. https://interestingengineering.com/ai-robotics/anthropic-misalignment-risks-model-training-delay
