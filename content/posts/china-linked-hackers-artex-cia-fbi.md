---
title: U.S. Officials Say China-Linked Hackers Used an AI Tool to Get Into CIA, FBI and Agriculture Department Systems. Two of the Intrusions Are Confirmed. The Attribution Is Not.
date: 2026-12-05
order: 2
rating: 8
slug: china-linked-hackers-artex-cia-fbi
type: Safety Watch
description: The New York Times reports that U.S. officials believe China-affiliated hackers likely used ARTEX, an open-source AI hacking framework, in intrusions at the CIA, the FBI and the Agriculture Department. The intrusions at the intelligence system and the Agriculture Department are confirmed. Who was behind them has not been stated publicly by any agency, and how much was taken is unknown.
---
*Rating as of December 5, 2026: 8/10 · Pay Attention*

*Most of this week's stories were about what AI hacking tools can do under controlled conditions. This one is about what officials say they have already done: get inside systems at the CIA, the FBI and the Department of Agriculture. The break-ins are largely real. The name attached to them is still an assessment, not a finding.*

## What changed

**The Times named the targets.** On December 4, The New York Times reported that U.S. officials believe hackers affiliated with China most likely carried out a series of recent intrusions using an advanced AI hacking tool [1]. The targets were an unclassified intelligence analysis system used by the CIA and other spy agencies, the FBI's National Crime Information Center, and systems at the Department of Agriculture.

**Parts of this are confirmed, and it is worth separating which parts.** The Office of the Director of National Intelligence confirmed an intrusion into the unclassified open-source intelligence system. The Agriculture Department confirmed on November 20 that a cyber threat had forced its farm payment applications offline. The FBI has made no public statement about its crime database; people briefed on the case told CNN in November that the bureau was investigating it as an apparent breach. As of Friday evening, no agency, including the CIA and the FBI, had publicly said who was responsible [1].

**The tool is one this blog has met before.** The framework is ARTEX, released on GitHub in July 2026 by a Chinese engineer writing as Autumn-27. It was built as a defensive penetration-testing tool and adapted for offensive use within weeks. The FBI's alert of November 13, which I covered in [the FBI's ARTEX warning](/posts/fbi-artex-warning/), describes a platform driven by AI models that automates an intrusion from reconnaissance through data theft, and says it has been used in campaigns worldwide since August [2]. Microsoft has tracked it in the hands of Chinese and North Korean state groups and criminal gangs alike, which is exactly why the tool alone identifies nobody [1].

**The attribution rests on unnamed officials.** According to the Times, the officials pointed to three kinds of evidence: the use of ARTEX, other forensic details from the intrusions, and the choice of targets. The hackers were described only as China-affiliated, with no statement about whether they work for China's intelligence services, its military, or private contractors. A spokesman for China's embassy in Washington rejected the allegations. Reuters reported the findings but said it could not independently verify them [1].

## Why it matters

The distinction between a laboratory result and an operational one is the whole ballgame on this beat. Britain's evaluators showed this week what AI systems can do against a test range built for them. This story, if the officials are right, is the same class of tooling pointed at real institutions: an intelligence analysis system, a national crime database, and the payment systems farmers depend on. Two of those three intrusions are not in dispute.

ARTEX also changes the economics. It is public code. Anyone can download it, connect it to frontier AI models, and automate stages of an attack that used to require skilled operators working by hand. Reporting on the framework says state-aligned groups using it can move from first reconnaissance to persistent, privileged access in minutes [1][3]. The barrier is no longer writing the exploit. It is choosing the target.

## What you can probably ignore

**"China stole America's secrets with an autonomous AI."** Nothing reported supports that sentence. The system hit at the CIA was unclassified. Nobody has established what, if anything, was taken from any of the three targets. And ARTEX does not act on its own: it automates stages of an intrusion that human operators direct [2].

**"The agencies have confirmed China did it."** They have not. Agencies confirmed intrusions. The China connection comes from officials speaking to the Times without being named, and the Chinese government has denied it [1]. Suspected attribution is not proven attribution, and the gap between those two things is where bad decisions get made.

## Why it earned this rating

On the side of a higher number:

- The targets are as serious as targets get: the CIA, the FBI and a cabinet department, in the same campaign season [1].
- Two of the three intrusions are confirmed by the institutions themselves, not just alleged [1].
- The tool involved is one the FBI publicly warned about three weeks ago, and it is open-source, which means the capability is not contained [2].

On the side of a lower number:

- The attribution to China rests on unnamed officials. No agency has said it on the record, and Beijing denies it [1].
- The extent of every intrusion is unclear, and no theft of sensitive information has been established [1].
- Reuters could not independently verify the Times reporting [1].

That is an **8**. It sits with [the confirmed AI-enabled intrusions I covered on December 2](/posts/canada-britain-us-ai-enabled-attacks-on-government/), and it earns its place there on the strength of the targets and the confirmed break-ins, not on the attribution. If the attribution collapses, the rating should too, and I will say so here.

## What I'm watching next

- **Any agency statement.** A single on-the-record confirmation or denial from the CIA, FBI or ODNI changes this story more than another week of anonymous sourcing.
- **Whether data theft gets established.** An intrusion into an unclassified system is serious. Proof that records left the building is a different category.
- **The FBI's crime database.** The bureau has said nothing publicly. Watch for a statement, a notification to police departments, or neither.
- **More ARTEX reporting.** The framework is public and spreading. Expect it to keep showing up in other people's incident reports.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** an agency confirms the China attribution on the record, or evidence emerges that sensitive records were taken from any of the three systems.
>
> **Could move lower if:** the attribution falls apart, or the intrusions turn out to have been shallow probes that reached nothing of value.

Bunker status: the shovel is out of the garage and leaning against the door. Nobody is digging yet, but for the first time this week I checked that I know where it is.

## Sources

1. The New York Times, reporting on suspected China-linked intrusions at the CIA, FBI and Agriculture Department, December 4, 2026, as carried by The Japan Times, December 5, 2026, and summarized by Digital Trends. https://www.digitaltrends.com/computing/china-linked-hackers-ai-cia-fbi-breaches/
2. FBI and CISA alert on ARTEX, November 13, 2026 (primary source). https://www.ic3.gov/csa/2026/261113.pdf
3. Fox News, "China-linked hackers likely behind AI-driven breaches of CIA, FBI, USDA networks," December 2026.
