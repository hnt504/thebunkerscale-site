---
title: They Found the Weaknesses. Now They're Racing to Fix Them.
date: 2026-12-06
order: 1
rating: 8
slug: openai-anthropic-confirm-crypto-weaknesses
type: Safety Watch
description: OpenAI and Anthropic confirmed publicly that their unreleased AI models separately found weaknesses in some of the cryptography that protects the internet, and are tightening safeguards and pulling their own move to post-quantum cryptography forward to the first half of 2027. Axios separately reported that the government asked the labs to pause the work. Nobody has confirmed that part.
---
*Rating as of December 6, 2026: 8/10 · Pay Attention*

*On Wednesday the government said AI companies had found something. It did not say who, or what. On Friday the two companies named themselves, and the next morning came a report that the government had quietly asked them to stop. One of those two developments is confirmed. The other is not, and the difference matters more than the headline.*

## What changed

**The labs named themselves.** In a joint statement published December 5, OpenAI and Anthropic say that while testing unreleased models, researchers at each company separately found weaknesses in some of the cryptography that protects the internet [1]. The weaknesses are in the underlying mathematics and have always existed, the statement says. The companies reported them promptly to the U.S. government, which referred to the discoveries in its December 2 announcement, the same announcement [I covered on December 3](/posts/nsa-ai-encryption-warning/).

**They also say what the findings are not.** The statement repeats that the weaknesses do not affect NIST's post-quantum cryptography standards and are not an immediate threat to the public. It adds that the findings are unrelated to Anthropic's recent papers on lattice cryptography, a point that closes off one line of speculation about where the discoveries came from [1].

**And they say what they are doing about it.** The companies have restricted access to the findings, tightened security around their most capable models, and are not publishing their methods or exact discovery timelines. They are also adding safeguards to keep their commercial and internal models from helping develop new attacks on widely used cryptography. Both are pulling their own migration to post-quantum cryptography forward from several years out to the first half of 2027, with critical systems finishing earlier [1].

**Then came the report that the government asked them to stop.** Axios reported on December 6 that the administration asked OpenAI, Anthropic and, to a lesser extent, Google to pause cryptography-related work after the labs told the NSA and the Center for AI Standards and Innovation that they were making faster progress on the math than expected [2]. The same report says it is unclear whether all of them complied. Axios also reports that the NSA scrutinizes unreleased frontier models more thoroughly than is publicly known and has rejected or pulled back several, without naming a model, a lab or a date, and describes the practice as, in some ways, a secret regulatory regime [2]. Reuters separately reported that the NSA is weighing security clearances for researchers on sensitive AI cryptography projects and advance notice of major code-breaking findings [3].

**Nobody involved has confirmed or denied the Axios report.** Not the NSA, not the labs, not the administration. The New York Times had reported on December 3 that the NSA asked OpenAI and Anthropic to pause their cryptography research, and that report was also never confirmed by either side [2].

Update, December 7: Reuters reported December 6, citing two people familiar with the matter, that Google, OpenAI and Anthropic have paused AI cryptography work at the NSA's request. Google effectively stopped in November, Anthropic on hold since October, and the NSA has shared draft rules with the labs. The New York Times had already reported the OpenAI and Anthropic pauses were at the NSA's behest. Still, no one involved has commented on the record, so the pause remains reported, not confirmed, and the rating stays at 8. [4]

Update, December 9: Anthropic has now formally restricted this work. Its updated Usage Policy prohibits using Claude to develop new or improved methods to break widely used cryptography, with safeguards live and no exception for vetted researchers. [That development has its own post](/posts/anthropic-bars-claude-cryptography-attacks/). The rating here stays at 8.

## Why it matters

The joint statement takes the encryption story out of the realm of government warnings and speculation about what AI might eventually do. The companies responsible have now said, in their own words, that their models found the weaknesses and that they are changing their security practices because of it. That is a confirmed capability with cybersecurity consequences, discovered twice, independently, in the same season.

The Axios report, if it holds up, would be a different kind of story on top of it: not a capability, but an intervention. A government quietly vetting unreleased models and pulling releases, without a public program or a named law, is the kind of oversight that normally gets announced, debated and written down. Its secrecy is the story, which is exactly why it should not be reported as settled fact until someone on the record says it happened.

The two developments also connect to the rest of this week. The labs are tightening security around their most capable models at the same moment security reviews reportedly put them below the level needed to stop a state attacker from stealing those models. Protecting a model from theft and protecting the world from what it can do are two halves of the same problem, and this week both halves moved.

## What you can probably ignore

**"AI has defeated all internet encryption."** No. The findings are undisclosed, no practical attack has been demonstrated, and the labs themselves say the weaknesses are not an immediate threat. A capability that could plausibly break encryption with enough computing power is not the same as encryption that is broken [1][2].

**Calls for regulation and training pauses.** Anthropic investor Jaan Tallinn called this week for international AI regulation and a pause on frontier-model training. Those are policy recommendations from an investor, not restrictions anyone has adopted. They belong in a debate, not in a rating [2].

## Why it earned this rating

On the side of a higher number:

- Two frontier laboratories confirmed, separately and publicly, that their unreleased models found weaknesses in widely used cryptography [1].
- Both are changing their security practices in response: restricted access, tightened model security, new safeguards, and a migration pulled years forward [1].
- The government is acting as though the capability is real and near term, from the December 2 warning to the reported pause request and the security-clearance discussion [1][2][3].

On the side of a lower number:

- No practical attack has been demonstrated and no real-world exploitation has been shown [1].
- The findings themselves are undisclosed, so their practical severity cannot be independently assessed from the public evidence [1].
- The Axios reporting on the pause and the secret vetting rests entirely on unnamed sources and has not been confirmed by any party [2].

That is an **8**, and it is a different kind of 8 from Wednesday's 7 on the same story. Wednesday rated a warning. This rates a confirmation: the labs saying it themselves, and acting on it. The December 3 post stays at 7, because its own triggers, a practical attack, confirmed exploitation, or a government deadline moved, have still not been met. If any of those arrive, this number moves, and I will say so here.

## What I'm watching next

- **Any confirmation or denial of the Axios report.** A single on-the-record statement from the NSA or one of the labs changes the second half of this story completely.
- **A named model pulled back.** Axios says several unreleased models were rejected or pulled back. A name, a date, or a reason would turn an allegation into a fact.
- **What the labs disclose next.** The findings are undisclosed by design. Any partial disclosure, or any outside assessment of their severity, is the next real data point.
- **Whether the security-clearance idea becomes policy.** Reuters says the NSA is weighing clearances for researchers in this area. A formal rule would be the first public piece of the vetting regime Axios describes.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** a practical attack is demonstrated, real-world exploitation is confirmed, or the Axios reporting on the pause and the vetting is confirmed with details.
>
> **Could move lower if:** the Axios report is denied, or further testing shows the weaknesses are narrow and the labs' safeguards are holding.

Bunker status: the shovel stays in the garage. The locks are getting changed while everyone argues about who picked them, and the locksmith will not say what he found.

## Sources

1. Anthropic and OpenAI, "Joint statement from Anthropic and OpenAI on recent advances in cryptography," December 5, 2026 (primary source). https://www.anthropic.com/news/joint-statement-cryptography
2. Axios, "The NSA's secret scramble to slow down AI," December 6, 2026, as summarized by Crypto Briefing. https://cryptobriefing.com/ai-labs-pause-cryptography-work-nsa/
3. Reuters, December 6, 2026, on the NSA weighing security clearances for AI cryptography researchers.
4. Reuters, "US NSA weighing restrictions on AI-powered cryptography work," December 6, 2026. https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/
