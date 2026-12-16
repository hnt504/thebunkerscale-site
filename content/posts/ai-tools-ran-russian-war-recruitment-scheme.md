---
title: A Moscow Company Used Claude, ChatGPT and Other AI Tools to Lure Job Seekers Toward Russia's War. At Least 15 Made It to Russia.
date: 2026-12-16
rating: 6
slug: ai-tools-ran-russian-war-recruitment-scheme
type: Safety Watch
description: Anthropic, OpenAI and Meta say a Moscow software company used AI tools as the back office of a scheme that promised job seekers in poor countries noncombat work in Russia, with the aim of enlisting them as soldiers. Anthropic counted at least 15 people recorded as arriving in Russia. Humans ran it, and the companies have banned the accounts.
---
*Rating as of December 16, 2026: 6/10 · Eyebrow Raised*

*Most of the AI misuse I rate involves data and computers. This one involves people being steered toward a war, and the AI was doing the paperwork.*

## What changed

On December 15, Anthropic published a report on what it calls "a deceptive recruitment operation for Russia's war in Ukraine" [1]. OpenAI published its own report on the same operation [2], and Anthropic's report includes a statement from Meta, which says it found the network on Facebook, Instagram, WhatsApp and Threads [1].

Here's what the companies say happened:

- **Who ran it.** Anthropic says it assesses "with high confidence" that the operation was developed and managed by Skala Technologies LLC, "a software services company registered in Moscow" [1]. OpenAI names the same company and says it worked through "two front brands," OneClickVisa and ReloCare [2]. Anthropic says it was run by "a team of at least 52 people" [1]. OpenAI says "about 50 individuals" [2].
- **The pitch.** Economically vulnerable job seekers "in low-income countries such as Zimbabwe, the Democratic Republic of Congo, and Ecuador" were offered noncombat jobs, with "a one-time payment of around $15,000 USD and a monthly salary of around $2,500" [1]. Anthropic says the recruits "were meant to be enlisted as frontline soldiers when they arrived in Russia" [1].
- **The reach.** Anthropic says paid ads ran on Facebook and Instagram "in at least nine countries" [1]. OpenAI says the operation targeted people in "about 20 countries in Africa, the Middle East, Asia, and South America" [2]. Those are different measures (where ads ran versus who was targeted), not a contradiction.
- **The people.** From the records it examined, Anthropic says "about 190 people entered the recruitment pipeline in September 2026," "At least 61 were processed for visas," and "At least 15 were recorded as having arrived in Russia." It adds: "One person was recorded as having enlisted in the Russian Armed Forces" [1]. OpenAI says the operators "claimed just over 70,000 leads globally" but "may have only signed about 70 recruits since 2025" [2].

What the AI actually did:

- **Claude was the "back office."** Anthropic says Claude was used to build and maintain the operation's customer tracking system, draft recruitment scripts in English, French and Spanish, build a OneClickVisa phone app, produce payroll sheets, plan travel routes, and find WhatsApp, Facebook and Telegram groups to join [1].
- **ChatGPT made images and translated.** OpenAI says the operators used ChatGPT "to create generic images for the websites" and "to translate messages back and forth," and asked it to help refine prompts for another company's AI to make fake video testimonials [2]. OpenAI says the operation used about ten AI tools in all, including Codex, Claude, Grok, Gemma, Qwen and Cursor [2].
- **Some requests were refused.** Anthropic says Claude refused several, "including when it was asked to falsify a Zimbabwean bank statement to show proof of funds" [1].

What the companies did: Anthropic banned the account it found, then banned new ones the operators created, and says it is "introducing a dedicated policy, detection, and review process for deceptive recruitment activity" [1]. OpenAI says it "banned accounts and set up recidivist detection" (catching banned users who come back) and shared information with security researchers, "relevant authorities and the public" [2]. Meta says it "removed the network" and banned the associated WhatsApp accounts [1][3].

What we **don't** know:

- **What happened to the people who went.** Anthropic's figures come from the operation's own records and are given as "at least" counts [1]. Beyond the one recorded enlistment, Anthropic says only that those who traveled "may have been enlisted" [1].
- **Whether recruits got the salaries they were promised.** Anthropic says it couldn't verify that. It also says the financial modeling records it reviewed show the $15,000 bonus "was never intended to be paid in full" [1].
- **Meta's numbers.** Meta's own report doesn't say how many accounts or Pages it removed [3].

## Why it matters

Russia recruiting foreigners with false job offers was already being reported before this, and Anthropic's report cites that earlier reporting [1]. What's new is the inside view: three of the biggest AI companies describing, from their own logs, how a scheme that put real people on a path toward a war zone ran on their tools.

The uncomfortable part is how ordinary the AI work was. A customer database, a phone app, payroll spreadsheets, translations, generic website images. Almost none of that looks harmful one request at a time, which is exactly why it's hard to catch. Claude refused the obviously fraudulent asks, like faking a bank statement [1], but the boring software got built anyway. Nobody claims the AI acted on its own. A small company got a lot more done with far fewer programmers.

It also matters that the companies worked together. Anthropic, OpenAI and Meta each saw a different slice (the back office, the images and translations, the ads and chats) and published their findings this week [1][2]. That kind of sharing is what lets an operator banned on one platform get spotted when it turns up on another.

If you or someone you know is looking at overseas job offers: an offer of large payments for driving or technical work in a country at war, arranged through a visa agency you found in an ad or a group chat, is worth checking with your government's foreign ministry or labor office before anyone gets on a plane.

## What you can probably ignore

**"AI is recruiting soldiers by itself."** Both companies describe people directing the tools [1][2]. The AI built software and wrote and translated text. Humans ran the scheme.

**"Thousands of people were tricked into fighting."** The operators claimed about 70,000 leads, but OpenAI says they may have signed only about 70 recruits since 2025 [2], and Anthropic's records show 15 arrivals and one recorded enlistment [1]. Every one of those is a real person, and Anthropic's are "at least" counts, but this is not thousands.

**"AI companies are helping Russia's war effort."** The companies found the operation, banned it and published the details [1][2]. Being misused and catching it is not the same as helping.

## Why it earned this rating

On the side of a higher number:

- Real people were moved through a deceptive pipeline toward a war, with at least 15 recorded arriving in Russia and one recorded enlisting [1].
- AI tools from many companies, about ten in all, were part of how it ran [2].
- A lab changed its safeguards because of it, adding a dedicated detection and review process [1].
- Most of what the AI did looked harmless request by request, which is a hard problem for safeguards everywhere.

On the side of a lower number:

- Humans directed everything. There's no claim the AI acted on its own [1][2].
- The AI's role was ordinary software, images and translation, the kind of work a hired team could do. Deceptive recruitment for this war was happening before and doesn't depend on AI [1].
- The confirmed numbers are small, and the operation is now banned across three major platforms [1][2].
- The figures come from the companies' own investigations. I haven't seen independent confirmation from a government.

I put this at **6**, level with [one person running twelve AI agents against targets including Taiwan's emergency services](/posts/one-person-twelve-ai-agents-taiwan-emergency-services/): in both, people used AI to do much more harm than their numbers would suggest, and what's been confirmed is real but limited in scale. It sits below the [AI-assisted attacks on state unemployment systems](/posts/ai-attacks-state-unemployment-systems/) at 7, where public services went offline for many people. If you'd rate it higher because this is about human lives rather than computers, I understand that, and I went back and forth. What held me at 6 is that AI made the scheme more efficient without changing what kind of scheme it was.

## What I'm watching next

- **The people.** Any word from governments or rights groups on what happened to those who traveled to Russia.
- **Government action.** Whether Zimbabwe and the other targeted countries, countries on the recruits' travel route such as South Africa, or sanctions authorities act against Skala Technologies or the front brands.
- **Recidivism.** Whether the same operators turn up again under new names, which all three companies say they're watching for [1][2].
- **The same playbook elsewhere.** Whether other deceptive recruitment or trafficking operations surface using AI as their back office.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Holding
>
> **Could move higher if:** recruits are confirmed killed or injured after being brought in this way, governments confirm a much larger scale, or similar AI-run recruitment operations turn up elsewhere.
>
> **Could move lower if:** the numbers turn out to be inflated by the operators' own records, or the scheme proves to have collapsed quickly after the bans with no further arrivals.

Bunker status: the shovel stays in the garage. People used AI to do something cruel more efficiently, and the companies caught them. If a job offer abroad sounds too good to be true, call the embassy first.

*Correction, December 16, 2026: I've fixed the title and date of OpenAI's report in the sources, added Meta's own report (it opens now), and corrected a line that listed South Africa as a targeted country. The sources name it only on the recruits' travel route. None of this changes the rating.*

## Sources

1. Anthropic, "Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine," December 15, 2026 (primary source). Includes Meta's statement. https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
2. OpenAI, "How OpenAI disrupted a deceptive Russian war recruitment operation," December 15, 2026 (primary source). https://oai.link/disrupting-deceptive-war-recruitment-russia
3. Meta, "Reporting a Deceptive Recruitment Network Across Tech Platforms," updated December 15, 2026 (primary source). https://transparency.meta.com/recent-updates/reporting-deceptive-recruitment-network-across-tech-platforms
