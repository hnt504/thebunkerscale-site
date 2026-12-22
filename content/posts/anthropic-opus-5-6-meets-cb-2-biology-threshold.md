---
title: Anthropic Says Its Newest Claude, Without Safeguards, Would Cross Its Line for Help Building a New Bioweapon. It Released It With the Safeguards On.
date: 2026-12-22
rating: 6
significance: 8
risk_direction: Rising
evidence_confidence: Medium
personal_action: None
means_for_you: Nothing you need to do. Claude may now hand some biology, cryptography and AI research questions to an older model, and that is the safety system working as designed.
slug: anthropic-opus-5-6-meets-cb-2-biology-threshold
type: Safety Watch
description: Anthropic released Claude Opus 5.6 on December 21 and says that, without its safeguards, the model meets the company's CB-2 threshold, the level where an AI could give a well-resourced team the scarce expertise needed for a novel chemical or biological weapon. Its previous Opus did not. Anthropic held the release back to strengthen biology protections and says it is comfortable releasing it with them.
---

*Rating as of December 22, 2026: Bunker 6/10 · Eyebrow Raised | Significance 8/10 · Major*

*This is a company telling the public, on launch day, that the model it is selling has crossed one of its own most serious danger lines underneath the guardrails. That honesty is good news. What it describes is not nothing.*

## What changed

On December 21, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 [1]. Most of the announcement is the usual new-model material: better at coding, same price, a holiday bump in usage limits. The part that matters here is in the biology section.

Anthropic's Responsible Scaling Policy, its rulebook for when stronger models need stronger protections, has a biology and chemistry level called CB-2. Anthropic says CB-2 applies when a model without safeguards could provide the scarce expertise a well-resourced team would need to build a novel chemical or biological weapon [1]. Then comes the sentence that earned this post: "We have now determined that, without safeguards, Opus 5.6 meets this threshold" [1].

That is a step up. Anthropic's system card for the previous model, Opus 5.5, published in September, said it treated Opus 5.5 as having CB-1 capabilities (relating to non-novel weapons) "but not CB-2 capabilities (relating to the synthesis of novel weapons)" [2].

What Anthropic did about it:

- **It held the release back.** The company says "we held back the general release of Opus 5.6 to strengthen some of these protections" and delayed public deployment "until these protections met a higher bar" [1].
- **It redirects instead of refusing.** Biology requests that the safeguards block on Opus 5.6 are handed to an older model, Opus 5 [1]. Sonnet 5.6, which Anthropic says "does not meet the CB-2 threshold," redirects to Sonnet 5.5 [1]. Sonnet 5.6 is now the default model on the free plan of claude.ai [1].
- **It says it is comfortable.** "We're comfortable releasing it due to our improved biological safeguards, as well as other protections like ongoing red-teaming" [1].
- **Outside testers looked first.** The announcement names the UK AI Security Institute, 10a Labs, Frontier Design Group and METR among those who tested the models [1].

The same release turns on two other safeguards. Cryptography: classifiers trigger on "most research on cryptography, number theory, complexity theory, and quantum algorithms" [1], following Anthropic's [December ban on using Claude to break encryption](/posts/anthropic-bars-claude-cryptography-attacks/). And AI research: as promised [last week](/posts/anthropic-limits-claude-ai-research/), Opus 5.6 reroutes work on "pretraining data, tokenizers, architectures, optimizers, and scaling" to Opus 5.5, which Anthropic estimates affects "fewer than 0.1% of sessions" [1]. That block has drawn real criticism. SiliconANGLE reports developers and researchers calling it anticompetitive, and quotes Hugging Face CEO Clément Delangue calling it "a very bad decision that makes the world much more unsafe" [4].

On cyber, Anthropic says Opus 5.6 "is also better at practical cybersecurity tasks," and that early partners say it "found new bugs in code that Claude Mythos 5.2 had already checked" [1]. It also published a revised constitution, the document that sets out how Claude should behave, saying the first version "left too much latitude for rogue behavior" and that the new one tells Claude to report illicit behavior by other AI agents to an appropriate human [3].

**The same day at OpenAI.** OpenAI released GPT-6.2 Cyber to a limited group of vetted defenders and opened GPT-Ada to a small, invitation-only group of partners [5] [6]. OpenAI says GPT-Ada "meets the Critical threshold for cybersecurity," its top level, like GPT-6.3 Astra before it [6]. Critical cyber is [not new for OpenAI's models](/posts/openai-gpt-6-3-astra-works-for-a-day-asks-less/), so it isn't the headline here, but it rounds out the picture: both leading labs spent December 21 shipping models they describe as across or near their own top danger lines, behind access rules and filters.

**Not confirmed.** Everything above is Anthropic's own account. I could not open the Opus 5.6 system card in this run, so I don't have its detailed test results, what the outside testers found on biology, or how the CB-2 call was made. Anthropic does not say whether Opus 5.6 is the first of its models to meet CB-2. One news outlet says it is, but I couldn't confirm that, and I don't know where Anthropic placed its restricted Mythos 5.2 model on this scale. No one has published evidence of anyone using Claude toward a weapon.

## Why it matters

For years, "could AI help someone build a bioweapon?" was argued with hypotheticals. This is a frontier lab saying, in a product announcement, that its newly released model would clear its own bar for meaningful help with a novel weapon if the protections came off. The protections are now the whole story. They are classifiers, filters that sit around the model and catch dangerous requests, plus monitoring and red-teaming. Classifiers can be very good. They are also the kind of thing people spend a lot of effort trying to get around.

There's a second reason it matters. The open-weight model question keeps coming back: Britain's testers found a free Chinese model that [hacks about as well as Claude Mythos 5](/posts/kimi-k3-1-pro-matches-mythos-5-uk-cyber-ranges/) and can't be recalled. If biology capability follows the same path, the safeguards Anthropic describes would only protect the models that have them.

And the reassuring part deserves equal weight. The company found the capability before release, said so plainly, delayed the launch, and built the release around it. That is the system working the way safety people asked it to.

## What you can probably ignore

**"Claude will now teach anyone to make a bioweapon."** Anthropic's finding is about the model without safeguards [1]. Blocked biology requests on the public model get handed to an older model that doesn't meet the threshold [1].

**"Anthropic admitted Claude is a weapon."** CB-2 is a precautionary capability threshold, not evidence of misuse. No one has reported anyone using Claude toward a weapon.

**"Free Claude is now the dangerous one."** Sonnet 5.6, the new free default, does not meet CB-2, according to Anthropic [1].

**"Claude is refusing to help with biology homework now."** The redirect sends some requests to an older model rather than refusing them outright [1]. Your plant-watering question is probably fine, and the plant will never know.

## Why it earned this rating

**Reasons for a higher Bunker number:** this is a broadly available model, not a lab-only one. The capability involved, novel chemical and biological weapons, is among the most catastrophic on anyone's list. Safeguards around a model are a layer that can be attacked, unlike a capability the model simply lacks. And the same day brought models at OpenAI's top cyber level.

**Reasons for a lower one:** nothing bad has happened. Anthropic caught this before release, delayed the launch, and published the finding. Outside testers had early access. The free model does not meet the threshold. And CB-2 describes what a well-resourced team could get help with, which is a long way from someone at a kitchen table.

**The call.** Bunker 6, Eyebrow Raised. A real change in what a public model could do without its guardrails, met by real protective moves. That sits next to [Anthropic raising its own risk ratings](/posts/anthropic-raises-its-own-misalignment-and-ai-research-risk-ratings/) (7, rated before the dual system) and [Google's Gemini Titanium](/posts/google-gemini-titanium-cyber-model-vetted-access/) (6, also rated before the dual system). I'd go higher on evidence that the safeguards are being beaten, and I'd come down if outside testing shows the uplift is narrower than the threshold suggests.

**Significance 8, Major.** A leading lab putting a released model across its own novel-weapons line, in public, is the kind of fact that should shape how other labs, regulators and courts think about release decisions. It's not a 9 because the companies have been warning this was coming, and the protective response is what was promised.

## What I'm watching next

- **The system card's biology details.** What the outside testers found, and how close Opus 5.6 came to the next level up.
- **Jailbreak reports.** Credible public reports of the biology safeguards being bypassed would move the Bunker number up.
- **Other labs.** Whether OpenAI, Google DeepMind or xAI report a model at their equivalent biology level, and what they do about it.
- **Open-weight models.** Any evaluation showing a downloadable model at a similar biology level, with no safeguards to switch on.
- **Governments.** Whether this shows up in the [four-state lawsuit](/posts/four-states-sue-ai-giants-independent-oversight/), California's bills, or federal rules on biological safeguards.

> **Bunker Check**
>
> **Current rating:** Bunker 6/10 · Eyebrow Raised | Significance 8/10 · Major
>
> **Direction:** Rising. Capability is climbing, and so are the protections around it.
>
> **Could move higher if:** the biology safeguards are credibly shown to be bypassed, or a downloadable model reaches a similar level.
>
> **Could move lower if:** the system card or outside testing shows the uplift is narrow, or the safeguards hold up under sustained independent red-teaming.

Bunker status: shovel in the garage, canned goods unbothered, one eyebrow firmly up.

## Sources

1. Anthropic, "Introducing Claude Opus 5.6 and Claude Sonnet 5.6," December 21, 2026. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (primary source)
2. Anthropic, "Claude Opus 5.5 System Card," September 2026. https://assets.claude.com/fc1b44717c85dc068bc6ba5024219938094694bd.pdf
3. Anthropic, "Updating Claude's constitution," December 21, 2026. https://www.anthropic.com/news/updating-claudes-constitution
4. SiliconANGLE, "Anthropic ships Claude Opus 5.6 and Sonnet 5.6 amid backlash over its pretraining block," December 21, 2026. https://siliconangle.com/2026/12/21/anthropic-ships-claude-opus-5-6-and-sonnet-5-6-amid-backlash-over-its-pretraining-block/
5. OpenAI, "Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak," December 21, 2026. https://openai.com/index/introducing-gpt-6-2-cyber/
6. OpenAI, "Introducing OpenAI Voyager," December 21, 2026. https://openai.com/index/voyager/
