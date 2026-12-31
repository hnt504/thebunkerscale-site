---
title: Someone Broke Into a Google Testing Environment Over Christmas and Copied Code From Two Gemini Models. Google Hasn't Said Whether That Includes the Weights.
date: 2026-12-31
rating: 4
significance: 6
risk_direction: Uncertain
evidence_confidence: High that the intrusion happened and what Google says it found; Low on what exactly was taken, because Google says "code" and hasn't said whether that includes the model weights
personal_action: None
means_for_you: Nothing here touches your account or your data, according to Google, but it's the first confirmed break-in at a frontier lab's model environment I've covered, and whether the stolen "code" includes the models themselves is the question to watch.
slug: google-gemini-code-stolen-testing-environment
type: Safety Watch
description: Google says an attacker used a weakness involving an employee credential to get into a standalone cloud testing environment on December 24 and 25 and copy code from two widely available Gemini 4 models. Google says it blocked the access, found no tampering. Google found no signs of unauthorized access to customer, user or training data, and is working with law enforcement. It hasn't said whether model weights were taken.
---

*Rating as of December 31, 2026: Bunker 4/10 · Worth Watching | Significance 6/10 · Substantial*

*Four weeks ago I wrote about reviews saying the big labs' defenses for their models aren't built to stop the most capable attackers. This week, somebody walked into one of Google's rooms and walked out with something. We just don't know yet how much.*

## What changed

**Google confirmed a break-in.** In a post on December 29, Google's VP of security engineering Heather Adkins and Google Cloud's chief information security officer Chris Betz wrote: "On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models" [1]. The attacker was able "to obtain copies of code from versions of two widely available AI models," which Google names as Gemini 4 Hydrogen and Gemini 4 Carbon [1].

**How they got in.** Google's description is one sentence: "The attacker exploited a vulnerability involving an employee credential" [1]. It doesn't say what the vulnerability was. The Hacker News, a security news site, notes that Google "did not disclose the precise nature of the flaw, what exactly was exfiltrated, or attribute the incident to a specific threat actor or group" [4].

**What Google says didn't happen.** "There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data" [1]. Google found no signs of unauthorized access to customer, user or training data [1][2]. Google also says it has seen no sign the attacker reached its other models, including unreleased ones [1]. Its security teams blocked the attacker's access, and Google says its products are running normally [1].

**What happens next.** "We are working with law enforcement to investigate the incident and identify the attacker," Google says [1]. Alphabet also disclosed the incident in a December 29 SEC filing, Form 8-K Item 1.05 [2]. The filing says code was copied but doesn't say whether that included the model weights [2].

**Google says this isn't a one-off.** The post says the company has seen "a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies," and calls for "collective defense" against "fast-moving adversaries targeting leading AI companies" [1]. No other company is named.

**What we don't know:**

- **Whether the weights were taken.** This is the big one. A model's weights are the trained numbers that hold everything it learned; whoever has them can run the model without the maker's safety filters. Google's post says "code" and never mentions weights [1]. As The New Stack's headline puts it: "Google says Gemini 4 code was stolen. It hasn't said whether the weights were, too" [5]. "Code" could mean the software around a model, or it could be loose shorthand for the model itself. Google hasn't clarified.
- **Who did it.** No attribution [1][4].
- **Whether AI was involved in the attack.** CBS notes "it isn't clear if the attack on Gemini involved AI" [3].

## Why it matters

Everything a lab does to make a model safe (refusals, filters, monitoring, account bans) only works on the copy the lab controls. That's why I rated [the reviews of lab security](/posts/openai-anthropic-rand-level-3-security/) the way I did earlier this month. If someone could run a stolen copy independently, Google couldn't monitor that use or shut it down by banning an account. That doesn't mean the model would forget its safety training. And there's no recall for a file that has left the building.

Until now, that was a worry about what could happen. This is the first confirmed intrusion into a frontier lab's model environment I've covered, by an outside attacker, through the kind of ordinary weakness (a credential) that security teams fight every day. That's worth recording even if the stolen material turns out to be less than the worst case.

There's also a reason for some calm. Google says these are versions of "widely available" models [1], so even in the worst case, the capability isn't secret: anyone can already use Hydrogen and Carbon through Google, with safeguards on. And Google says the attacker didn't reach its unreleased, more capable models [1]. A stolen copy of a model you can already rent is a real problem. A stolen copy of the next one would be a much bigger one.

## What you can probably ignore

**"Hackers stole Google's AI."** Google says they copied code from versions of two released models in one testing environment [1]. Not the training data, not customer data, and, according to Google, not its unreleased models [1].

**"Your Gemini account was hacked."** Google says there's no sign of access to customer or user data and its products are running normally [1]. You don't need to change anything because of this.

**"Someone now has an uncensored Gemini 4."** Maybe someday, but nobody has shown that. Google hasn't said weights were taken, and I haven't seen a credible report of a working stolen model turning up anywhere.

## Why it earned this rating

On the side of a higher number:

- It's real, confirmed by Google itself [1], and serious enough that Alphabet disclosed it in a regulatory filing [2].
- The attacker got in through an employee credential [1], an everyday weakness, at one of the best-defended companies in the world.
- Google says attackers are repeatedly going after model code at Google and other AI companies [1].
- If "code" turns out to include weights, a frontier-class model may be running outside anyone's safety system.

On the side of a lower number:

- The models involved are already publicly available [1], so the capability isn't new to the world.
- Google found no signs of unauthorized access to customer, user or training data, and saw no sign the attacker reached its unreleased models [1].
- The access was blocked, and law enforcement is involved [1].
- No one has been harmed that we know of.

I put this at **Bunker 4 · Worth Watching**. The rating hangs on the word Google didn't use. If the weights are confirmed stolen, I'd expect to move this up quickly, probably to 6 or 7, because that's the event the [lab security post](/posts/openai-anthropic-rand-level-3-security/) warned about. If Google says "code" means the software around the models and not the models themselves, it could come down. It sits below [the North Korean FaceStealer ring](/posts/north-korea-facestealer-us-chatbots/) at 5, which had more than $400 million in real losses behind it. Google says code was copied. Alphabet didn't put a dollar figure on the loss in its filing. If you'd go higher on the grounds that a lab that loses code can lose weights, that's a reasonable read. **Significance 6 · Substantial** because a confirmed theft from a frontier lab's model environment changes the lab-security conversation from "could happen" to "did happen, in part," whatever the final answer on weights.

## What I'm watching next

- **The weights question.** Whether Google says plainly what "code" covers. That one sentence would move this rating more than anything else.
- **Attribution.** Whether Google or law enforcement names who did it, and whether it's a criminal group or a government.
- **Anything surfacing.** Any credible report of Hydrogen or Carbon running outside Google, or being offered for sale.
- **Other labs.** Google says attackers target "other AI companies" too [1]. Whether any of them disclose similar attempts, and whether the labs start sharing what they see.
- **Rules.** Whether regulators or lawmakers start asking labs to report attempted model theft, the way they ask about other security incidents.

> **Bunker Check**
>
> **Current rating:** Bunker 4/10 · Worth Watching | Significance 6/10 · Substantial
>
> **Direction:** Uncertain. One unanswered question decides which way this goes.
>
> **Could move higher if:** Google confirms the weights were taken, a stolen model turns up outside Google, or the attacker turns out to be a state hacking group.
>
> **Could move lower if:** Google says the stolen "code" didn't include the models themselves, or the investigation shows nothing usable left the building.

Bunker status: the shovel stays in the garage. Somebody picked a lock at Google and left with a box, and I'd very much like to know what was in the box before I decide where to keep the canned goods.

## Sources

1. Heather Adkins and Chris Betz, Google, "Unauthorized exfiltration from a testing environment," December 29, 2026 (primary source). https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
2. Alphabet Inc., Form 8-K, Item 1.05, Material Cybersecurity Incidents, December 29, 2026 (primary source). https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm
3. Alain Sherter, CBS News, "Hacker stole code from 2 of Google's Gemini AI models," December 29, 2026. https://www.cbsnews.com/news/alphabet-gemini-code-stolen-cloud-breach/
4. Ravie Lakshmanan, The Hacker News, "Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack," December 29, 2026. https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html
5. Steven J. Vaughan-Nichols, The New Stack, "Google says Gemini 4 code was stolen. It hasn't said whether the weights were, too," December 30, 2026. https://thenewstack.io/google-gemini-code-theft/
