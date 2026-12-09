---
title: Anthropic Banned Using Claude to Break Encryption. The Ban Covers the Vetted Researchers Too.
date: 2026-12-09
order: 1
rating: 7
slug: anthropic-bars-claude-cryptography-attacks
type: Safety Watch
description: Three days after confirming its models found weaknesses in widely used cryptography, Anthropic updated Claude's usage policy to prohibit using it to develop new ways to break that cryptography. The safeguards are already live, and there is no exception for vetted security researchers.
---
*Rating as of December 9, 2026: 7/10 · Pay Attention*

*On Saturday the labs said their models had found weaknesses in the math that protects the internet. On Tuesday Anthropic made it against the rules to use Claude to look for more. That is a protective move. It is also a measure of how seriously the lab takes what its own models can do.*

## What changed

On December 8, Anthropic updated Claude's Usage Policy and expanded its cyber safeguards, in its words, "to address the accelerating mathematical capabilities of advanced models" [1]. The new rule is specific: the policy now prohibits using Claude "to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on" [1].

The details that matter:

- **The safeguards are already live**, on Claude Opus 5.5, Fable 5.2 and Mythos 5.2. Anthropic expects them to affect less than 0.006% of sessions on Opus, and blocked requests will show under a "cryptanalysis" category [1].
- **There is no exception for vetted researchers.** The safeguards apply to all customers, including those in Anthropic's Cyber Verification Program, the scheme that gives approved security professionals broader access for security research [1][2].
- **The scope covers the replacements too.** The safeguards cover research aimed at new attacks on today's standard algorithms, their post-quantum replacements, and the design of secure communication protocols [1].
- **Ordinary defensive work is still allowed.** Anthropic says the changes aren't intended to restrict adding encryption to an app, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code, and that customers should still be able to fix outdated cipher suites or weak random seeds [1].
- **Anthropic admits the net will catch legitimate science.** The safeguards "may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory," and may flag permitted work by mistake [1].

This follows the December 5 joint statement in which Anthropic and OpenAI confirmed their unreleased models had separately found weaknesses in some widely used cryptography, [which I covered on December 6](/posts/openai-anthropic-confirm-crypto-weaknesses/), after [the government's December 2 warning](/posts/nsa-ai-encryption-warning/). The Associated Press and Reuters both reported the policy change [2][3].

## Why it matters

A frontier lab has formally restricted a category of mathematical research because of its security consequences. Solving hard math problems is normally one of the headline benefits of these models. Anthropic has decided that one slice of that capability is now too dangerous to sell, even to the researchers it has personally vetted. That last part is the tell. Closing the trusted-access route is not something a company does for show.

The boundary problem is real, and Anthropic says so itself. Legitimate cryptanalysis and attack development are often the same work viewed from different ends, and the company expects its safeguards to block some of the legitimate kind. How that line gets drawn in practice, and who gets to appeal it, is now a live question for every cryptographer who uses these tools.

Direction matters here too. This is a protective development. It lowers risk rather than raising it, and it is not evidence of a new breakthrough. What it confirms is the seriousness of the capability that prompted it.

## What you can probably ignore

**"Claude is banned from doing math."** No. The restriction covers one category: developing new or improved ways to break widely used cryptography, and the math problems that cryptography's security relies on. Anthropic lists plenty of adjacent work that stays allowed [1].

**"Encryption has already collapsed."** Nothing in this announcement says that. The underlying findings are still undisclosed, and the labs said on December 5 that they are not an immediate threat to the public.

**"This stops the bad guys."** A usage policy binds Anthropic's own customers. It does nothing about other models, other labs, or actors who never intended to follow anyone's rules. It closes one door, held by one company, which is worth doing and worth not overselling.

## Why it earned this rating

On the side of a higher number:

- This is a concrete policy change with enforcement already switched on, three days after the labs confirmed the discoveries [1].
- The ban covers vetted security researchers, which says the lab is not treating this as a public-relations gesture [1][2].
- Anthropic is openly accepting collateral damage to legitimate mathematics research, which is a real cost it chose to pay [1].

On the side of a lower number:

- It is a protective step, not a new danger. Nothing here shows a fresh breakthrough or a wider threat than Saturday's disclosure.
- It touches a tiny slice of use, under 0.006% of Opus sessions by Anthropic's own estimate [1].
- So far it is one company's policy. Whether OpenAI or Google adopt anything equivalent is unknown.

That is a **7**. The December 6 post stays at 8, because it rated the confirmation itself. This rates the response: serious, specific, and pointed in the right direction.

## What I'm watching next

- **Whether the other labs follow.** An equivalent restriction from OpenAI or Google would turn one company's policy into an industry line.
- **False positives.** Reports from legitimate researchers being blocked, and whether Anthropic loosens the safeguards or holds them.
- **The vetted-researcher question.** Whether the Cyber Verification Program eventually gets a carve-out, which would say something about how the risk picture changes.
- **The findings themselves.** Any disclosure about what the models actually found remains the biggest open question in this story.

> **Bunker Check**
>
> **Current rating:** 7/10 · Pay Attention
>
> **Direction:** Holding
>
> **Could move higher if:** other labs confirm similar findings, or the restriction turns out to be a response to something worse than what has been disclosed.
>
> **Could move lower if:** equivalent restrictions spread across the major labs and the move to post-quantum cryptography keeps accelerating.

Bunker status: the shovel stays in the garage. The math department just got a bouncer, and he is checking everyone's ID, including the professors.

## Sources

1. Anthropic, "Updates to our Usage Policy and cyber safeguards for cryptanalysis," Claude changelog, December 8, 2026 (primary source). https://claude.com/changelog/cyber-safeguards-cryptanalysis
2. Associated Press, "Anthropic restricts Claude's cryptography work as concerns mount over AI's rapid development," December 9, 2026. https://techxplore.com/news/2026-12-anthropic-restricts-claude-cryptography-mount.html
3. Reuters, "Anthropic bars Claude use for new methods to break encryption," December 8, 2026. https://www.reuters.com/legal/litigation/anthropic-bars-claude-use-new-methods-break-encryption-2026-12-08/
