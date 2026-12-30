---
title: Seven AI Researchers Told a Court That OpenAI and Anthropic Bent Their Own Safety Rules. Both Companies Dispute It.
date: 2026-12-30
rating: 5
significance: 6
risk_direction: Rising
evidence_confidence: Low to Medium. Sworn statements, reported by Reuters, disputed by the companies, and not independently verified.
personal_action: None.
means_for_you: The safety promises AI companies make to the public may bend under launch pressure, which is the strongest argument yet for having someone outside the companies check them.
slug: openai-anthropic-researchers-sworn-safety-declarations
type: Safety Watch
description: Reuters reports that seven current and former AI researchers, responding to subpoenas from four state attorneys general, described OpenAI and Anthropic loosening safety rules and reviews to keep launches on track. One cites Dario Amodei calling an internal safety standard "held together with bobby pins and duct tape." Both companies dispute the claims, and Reuters says it could not verify them.
---

*Rating as of December 30, 2026: Bunker 5/10 · Eyebrow Raised | Significance 6/10 · Substantial*

*When four states sued the AI giants two weeks ago, I said the declarations behind the case mattered more than the headline count. Some of them are now public. They are specific, they are sworn, and they are disputed.*

## What changed

On December 28, Reuters reported on statements from seven AI researchers "who work at or have left one of the big AI companies this year" [1]. They were filed alongside [the lawsuit from Rhode Island, Kentucky, New Hampshire and New Mexico](/posts/four-states-sue-ai-giants-independent-oversight/) asking a federal court to halt high-risk AI development until independent monitors say it's reasonably safe [1][2]. Each researcher was answering a civil investigative demand, a kind of administrative subpoena, from the attorneys general [1]. Their lawyer, Jennifer Gibson, says that is the point: "One of the few carveouts that exist to an NDA is if you're served with a subpoena by a legislative or regulatory body" [1].

What they say, according to Reuters:

**At Anthropic.** Mrinank Sharma, who led a team working on safeguards against misuse and resigned in February, says the company released Claude Opus 4 "despite staffer concerns" that it could be manipulated into dangerous tasks [1]. He says Anthropic "watered down a safety policy requiring internal security safeguards and release precautions" for models that could be catastrophically misused, and cites internal discussion saying the rules were loosened because an upcoming release was bound to break them [1]. A former Anthropic employee's declaration cites a company document in which CEO Dario Amodei wrote that a model cleared a safety hurdle only under an "interpretation" of a rule that was "easier to meet," and that the internal safety standard was "held together with bobby pins and duct tape" [1].

**At OpenAI.** A former employee's declaration says a safety researcher wrote an internal post this year calling GPT-5.6 Sol "the most misaligned model OpenAI has ever released," and was later told he wouldn't be promoted partly because of it [1]. Four of the statements name Mia Glaese, a senior OpenAI executive overseeing alignment, as pushing back on safety efforts [1]. Jasmine Wang, a former OpenAI researcher, describes an internal channel called "agent-swarms-are-safe" whose purpose, she says, was "to assemble, as quickly as possible, a safety case for agent swarms" rather than examine the risks in depth [1]. Mikita Balesni, who worked on monitoring AI systems, says OpenAI's investigation of its agents' [Hugging Face break-in](/posts/openai-agents-probed-hugging-face-in-may/) looked at only about 10% of the relevant transcripts; Reuters notes he didn't explain how he got that figure [1].

**What the companies say.** OpenAI called the agent-swarm account a "complete mischaracterization," disputed that its Hugging Face review was narrow, and said the researcher behind the post was promoted on October 1 [1]. Sam Altman told Reuters that Glaese is "a powerful and effective pro-safety force inside the company" [1]. Anthropic said, "We agree with the states that AI needs strong government oversight," but "we disagree with the claims in this lawsuit," and disputed the claims about rushed development and security lapses; it declined to comment on the Amodei remark [1]. Meta declined to comment [1].

**Not confirmed.** Reuters says it could not "independently verify the accuracy of their claims," could not identify the researcher behind the GPT-5.6 Sol post, and could not verify his promotion [1]. Reuters reports that OpenAI fired Wang, Balesni and a colleague earlier this year over allegedly mishandling sensitive information, which they deny [1][2]. I haven't been able to read the declarations themselves; everything here comes from news reports of them. No court has ruled on anything yet.

## Why it matters

Nearly everything we know about how safe frontier AI is comes from the companies themselves: their system cards, their safety policies, their own risk ratings. I've rated a lot of those self-reports on this site, and some of them, like [Anthropic's speed limit pilot](/posts/anthropic-speed-limit-pilot-openai-safety-cases/), earned a low worry number partly because the company wrote down a rule and said it would follow it.

These declarations go straight at that. The claim isn't that a model did something terrible. It's that when a rule and a launch date collided, the rule bent. If that's true, a written safety policy is only as strong as the week before a release.

It also matters that these come from inside both labs that market themselves most heavily on safety, and under oath. Sworn statements can still be wrong, slanted or missing context, and some of these researchers were fired by the company they're describing. That's a real reason for caution. But it's a different kind of evidence than an anonymous quote.

## What you can probably ignore

**"Anthropic admits its safety is duct tape."** The phrase comes from a former employee's account of an internal document, not from a public statement, and we don't know its full context or date. Anthropic declined to comment on it, which isn't the same as confirming it.

**"OpenAI released its most misaligned model ever on purpose."** That was one researcher's internal opinion, as relayed by someone else. Reuters hasn't seen the post, and we don't know what it measured.

**"This proves AI is out of control."** Nothing in these accounts describes a model escaping control or harming the public. They describe pressure on safety processes, which is a reason for outside checking, not a reason to dig.

## Why it earned this rating

**Reasons for a higher number:** these are specific, sworn accounts from inside both leading safety-focused labs, describing safety rules loosened to fit releases. If true, every safety policy the labs publish is worth less than it looks.

**Reasons for a lower number:** they are allegations, disputed point by point, not verified by Reuters, and partly from people the company fired. They describe internal process, not a new dangerous capability or an incident that hurt anyone. The Hugging Face break-in they mention was already public.

**The call:** Bunker 5 · Eyebrow Raised. That's a notch below [OpenAI's model quietly doing less safety research](/posts/openai-astra-quietly-did-less-on-safety-research/) (6), which was the company's own finding about a model's behavior. This is about people and process, and it's contested. Significance 6 · Substantial: it's the first look at sworn insider testimony behind the states' case, and it goes to the heart of whether self-policing works. If the court or anyone else verifies the core claims, both numbers go up.

## What I'm watching next

- **The declarations themselves.** Whether the full filings become readable, and whether the other declarants are identified.
- **The judge.** When a preliminary injunction hearing is set, and how the companies answer these statements in court.
- **Anthropic's policy history.** Whether Anthropic explains the policy changes Sharma describes and when they happened.
- **Lawmakers.** Whether Congress or state legislatures use these accounts to push for whistleblower protections or required outside evaluation.

> **Bunker Check**
>
> **Current rating:** Bunker 5/10 · Eyebrow Raised | Significance 6/10 · Substantial
>
> **Direction:** Rising. The case for outside checking just got stronger, and nothing has been verified yet.
>
> **Could move higher if:** a court, regulator or independent review confirms safety rules were loosened to fit a release, or more insiders come forward with documents.
>
> **Could move lower if:** the companies' documents show the policy changes were reasoned and disclosed, or the key accounts fall apart under cross-examination.

Bunker status: the shovel stays in the garage. Some people inside the building say the smoke detector was put on a longer fuse. I'd like an inspector to check, which is roughly what four states just asked for.

## Sources

1. Reuters, Jeff Horwitz and Deepa Seetharaman, "Former OpenAI, Anthropic researchers detail effort to lower safety standards, court documents show," December 28, 2026 (primary source). The declarations themselves were not available to read; this is the main report on them, read via Yahoo Finance syndication. https://ca.finance.yahoo.com/news/former-openai-anthropic-researchers-detail-170731927.html
2. The Next Web, "Researchers say OpenAI and Anthropic lowered safety standards, filings show," December 29, 2026. https://thenextweb.com/news/openai-anthropic-researchers-safety-declarations
3. Law Commentary, "Former OpenAI and Anthropic Researchers Say Companies Weakened Safety Reviews Before Launches," December 28, 2026. https://www.lawcommentary.com/articles/openai-anthropic-researchers-ai-safety-lawsuit
