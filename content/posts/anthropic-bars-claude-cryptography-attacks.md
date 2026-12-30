---
title: Anthropic Banned Using Claude to Break Encryption. The Ban Covers the Vetted Researchers Too.
date: 2026-12-09
order: 1
rating: 6
rating_history:
  - date: 2026-12-09
    rating: 7
    note: Original rating.
  - date: 2026-12-28
    rating: 6
    note: OpenAI (December 17) and Google DeepMind (December 27) adopted similar restrictions, so one company's policy is now an industry line.
slug: anthropic-bars-claude-cryptography-attacks
type: Safety Watch
description: Three days after confirming its models found weaknesses in widely used cryptography, Anthropic updated Claude's usage policy to prohibit using it to develop new ways to break that cryptography. The safeguards are already live, and there is no exception for vetted security researchers.
---
*Rating as of December 28, 2026: 6/10 · Eyebrow Raised (originally 7/10 · Pay Attention)*

*On Saturday the labs said their models had found weaknesses in the math that protects the internet. On Tuesday Anthropic made it against the rules to use Claude to look for more. That is a protective move. It is also a measure of how seriously the lab takes what its own models can do.*

## What changed

**Update, December 28, 2026:** Anthropic is no longer alone. OpenAI's Usage Policies, effective December 17, now prohibit "developing or improving attacks on cryptography widely used to protect real-world systems," including "mathematical work that directly and materially advances such an attack" [4]. Explaining published work, using cryptography and designing new cryptographic schemes stay allowed, and OpenAI says it "may grant specific partners case-by-case exceptions" to its restrictions, which is softer than Anthropic's no-exceptions line [4]. Then on December 27, Google DeepMind said it has started rolling out safeguards on "our latest Gemini models (presently Carbon and Neon)" to stop them being used to break widely used cryptographic schemes or weaken the math those schemes rely on, according to reports on its announcement [5][6]. Google says it will make its Prohibited Use Policy "even more explicit" on this "after extensive discussions with defenders and engagement with the U.S. government," and admits the filter "can occasionally result in unnecessary refusals" [5][6]. Teaching cryptography, security reviews and moving code to post-quantum encryption remain allowed [5][6]. Reports differ on when Google's written policy change takes effect, and none describes an exception for vetted researchers [5][6]. That is what I said would lower this rating, so I have moved it from 7 to 6.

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
- So far it is one company's policy. Whether OpenAI or Google adopt anything equivalent is unknown. (Update, December 28: both now have. See the update at the top.)

As of December 28 that is a **6**. The three biggest US labs now draw roughly the same line, so the door this post described is closed at more than one address. I stopped at 6 rather than going lower because a usage policy still binds only paying customers, the labs drew the line in slightly different places, and the other half of my test, the move to post-quantum cryptography speeding up, hasn't clearly happened yet.

Originally that was a **7**. The December 6 post stays at 8, because it rated the confirmation itself. This rates the response: serious, specific, and pointed in the right direction.

## What I'm watching next

- **Whether the other labs follow.** OpenAI and Google now have. Next: whether Meta, xAI or makers of downloadable models do anything comparable.
- **Google's written policy.** Whether the promised update to Google's Prohibited Use Policy actually names cryptography when it takes effect.
- **False positives.** Reports from legitimate researchers being blocked, and whether Anthropic loosens the safeguards or holds them.
- **The vetted-researcher question.** Whether the Cyber Verification Program eventually gets a carve-out, which would say something about how the risk picture changes.
- **The findings themselves.** Any disclosure about what the models actually found remains the biggest open question in this story.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised (originally 7/10)
>
> **Direction:** Easing
>
> **Could move higher if:** a lab quietly drops its restriction, other labs confirm similar findings, or the restriction turns out to be a response to something worse than what has been disclosed.
>
> **Could move lower if:** the move to post-quantum cryptography speeds up, or downloadable-model makers adopt comparable limits.

Bunker status: the shovel stays in the garage. The math department just got a bouncer, and he is checking everyone's ID, including the professors. As of December 28 there are bouncers at three doors.

## Sources

1. Anthropic, "Updates to our Usage Policy and cyber safeguards for cryptanalysis," Claude changelog, December 8, 2026 (primary source). https://claude.com/changelog/cyber-safeguards-cryptanalysis
2. Associated Press, "Anthropic restricts Claude's cryptography work as concerns mount over AI's rapid development," December 9, 2026. https://techxplore.com/news/2026-12-anthropic-restricts-claude-cryptography-mount.html
3. Reuters, "Anthropic bars Claude use for new methods to break encryption," December 8, 2026. https://www.reuters.com/legal/litigation/anthropic-bars-claude-use-new-methods-break-encryption-2026-12-08/
4. OpenAI, "Usage Policies," effective December 17, 2026 (primary source for the OpenAI update). https://openai.com/policies/usage-policies/
5. Let's Data Science, "Google DeepMind adds cryptanalysis safeguards to latest Gemini models," December 27, 2026, reporting on Google DeepMind's announcement, "Dedicated cryptanalysis safeguards for Gemini" (https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/). https://letsdatascience.com/news/google-deepmind-adds-cryptanalysis-safeguards-to-latest-gemi-a7b18cb0
6. Digit, "Google tightens Gemini safeguards to prevent AI from breaking widely used cryptography," December 28, 2026. https://www.digit.in/news/general/google-tightens-gemini-safeguards-to-prevent-ai-from-breaking-widely-used-cryptography-check-details.html
