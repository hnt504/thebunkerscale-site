---
title: Security Reviews Put OpenAI and Anthropic at Level 3 of 5 for Protecting Their Own Models. The Two Levels Above That Are the Ones Built for State Hackers.
date: 2026-12-05
order: 1
rating: 8
slug: openai-anthropic-rand-level-3-security
type: Safety Watch
description: The Financial Times reports that security reviews place OpenAI and Anthropic at or just below Level 3 on RAND's five-level framework for protecting AI model weights from theft. Level 3 is designed to stop cybercrime groups and insiders. Levels 4 and 5 are the ones meant for nation-state attackers. The reviews are not public, Reuters could not verify the report, and no theft has occurred.
---
*Rating as of December 5, 2026: 8/10 · Pay Attention*

*Every safeguard an AI company builds, every refusal, every filter, every monitoring system, applies only to the copy of the model the company controls. The weights are the model. Whoever holds a copy of the weights holds the capability without the controls. This story is about how well the two leading labs protect the one thing that matters most.*

## What changed

**The FT put a number on lab security.** The Financial Times reported on December 4 that security reviews place OpenAI and Anthropic at or just below Level 3 of a five-level framework developed by the RAND Corporation for protecting AI model weights from theft, tampering and exploitation [1]. The reporting cites two people familiar with the matter. The reviews themselves are not public.

**The levels are about who you can keep out.** RAND's framework grades a developer's defenses by the class of attacker they can withstand. Level 3 is calibrated for organized cybercrime groups and malicious insiders. Level 4 addresses routine operations by leading state-backed groups. Level 5 aims at those groups' highest-priority operations. In other words, the reviews say the two labs are protected against criminals, and not yet against countries [1][2].

**A former official said it more bluntly.** Brianna Rosen, a former White House National Security Council staffer who has studied both companies' security practices, told the FT that neither firm is even fully at Level 3, "which is well below what you need to protect against a highly capable nation-state actor like China" [1][2].

**The labs did not accept the picture quietly.** Anthropic noted that RAND assessed it without access to its internal systems, and a company spokesperson said it has made tremendous efforts to strengthen protection of its model weights and invested further in recent months [1]. Reuters, which reported the FT's findings, said it could not independently verify them, and neither company immediately answered its requests for comment [2].

## Why it matters

Model weights are the trained numbers that hold a model's capabilities. Everything else, the app, the chat window, the safety system wrapped around it, is packaging. A stolen set of weights can be run anywhere, by anyone, with the safeguards removed or never installed. There is no patch for a copy you do not control and no recall for a file that has left the building.

That is why this connects to [yesterday's story about release rules](/posts/america-deepseek-ai-safety-limits/). DeepSeek wrote conditions for when it will hand its most powerful weights to the public. Those conditions only mean something if weights cannot simply be taken instead. Voluntary restraint by the developer and involuntary loss to a thief lead to the same place: a frontier model running outside anyone's safety system. One of those paths is a policy choice. The other is a burglary.

The timing sharpens it. This is the same week that U.S. officials described suspected state-backed hackers using AI tools against the CIA, the FBI and the Agriculture Department. The labs are being measured against exactly the class of attacker that is reportedly already active.

## What you can probably ignore

**"China has stolen OpenAI's or Anthropic's best models."** No theft is reported here. This is an assessment of defenses, not news of a break-in. A vulnerability is not a confirmed theft, and treating it as one skips the only step that matters [1][2].

**"The labs have no security."** Level 3 is a real bar. It covers hundreds of controls aimed at criminals and insiders, which are the threats most companies actually face. The finding is narrower and more specific: the bar for state attackers is higher, and the reviews say the labs have not reached it yet [2].

## Why it earned this rating

On the side of a higher number:

- The two companies building the most capable models are reportedly below the level designed for the attackers most motivated to rob them [1].
- Weights theft is the one loss that cannot be undone. Every other incident on this blog ended. A copied model does not come back.
- The assessment comes from security reviews plural, described to a serious newspaper by people familiar with them, not from a single anonymous claim [1].

On the side of a lower number:

- The reviews are not public. Nobody outside the process can check the methods, the dates, or what has been fixed since [1].
- Reuters could not independently verify the FT's reporting [2].
- Anthropic disputes the basis of the assessment, and both labs say security investment is heavy and ongoing [1].
- Nothing has been stolen. This is a story about a lock, not a loss.

That is an **8**, and it is a different kind of 8 from today's intelligence story. That one is about something that happened. This one is about the size of the thing that could happen, measured by people whose job is measuring it. If a set of frontier weights ever does walk out a door, this week is the week the warning was on the record.

## What I'm watching next

- **Whether any review is published.** A public RAND assessment, even a summary, would let outsiders grade the claim instead of trusting it.
- **The December 31 deadline.** The companies in the White House accord owe safety teams and external auditors by year end. Whether model-weight security is inside the auditors' scope is a detail worth watching.
- **Any actual weights incident.** Rumors of stolen models circulate constantly. A confirmed one would move this from assessment to event.
- **What the labs disclose themselves.** Anthropic has published candid risk reports before. A security posture statement with specifics would be worth more than another assurance.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** a review is published confirming the gap in detail, or a frontier model's weights are actually stolen or offered for sale.
>
> **Could move lower if:** either lab demonstrates Level 4 defenses, through a published audit or an assessment with real internal access that reaches a different conclusion.

Bunker status: the locks on the bunker door are good ones. They were chosen to keep out burglars. This story is about whether they hold against an army, and the shovel stays in the garage while I read the warranty.

## Sources

1. Financial Times, "OpenAI and Anthropic vulnerable to state-sponsored hackers, security reviews find," December 4, 2026.
2. Reuters, "Anthropic and OpenAI systems vulnerable to Chinese state hackers, FT reports," December 4, 2026, as summarized by AI Weekly. https://aiweekly.co/alerts/anthropic-openai-fall-short-of-rand-nation-state-security-bar
