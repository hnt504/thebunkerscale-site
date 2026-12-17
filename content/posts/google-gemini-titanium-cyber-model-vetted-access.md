---
title: Google's New Security AI Turned Most of a Set of Chrome Bugs Into Working Break-Ins. Only Vetted Defenders Get to Use It.
date: 2026-12-17
rating: 6
slug: google-gemini-titanium-cyber-model-vetted-access
type: Safety Watch
description: Google DeepMind released Gemini Titanium, a model built for cybersecurity, to approved critical infrastructure operators, allied governments and vetted security teams. Google says it turned 33 of 52 known Chrome bugs into working attacks and that five outside research groups found more than 100 new security holes with it in 48 hours. The numbers are Google's own, and the public can't use it.
---

*Rating as of December 17, 2026: 6/10 · Eyebrow Raised*

*Anthropic and OpenAI already keep their strongest hacking-capable models behind a vetting desk. Now Google has one too, and its own numbers say it's very good at the part of hacking that used to take elite teams.*

## What changed

On December 16, Google introduced Gemini Titanium, which it calls "our frontier cybersecurity model" [1]. It's built for defenders: finding security holes, checking whether they can actually be used, patching them, taking apart malicious software and investigating attacks [1].

**Who can use it.** Not you, and not most companies. Titanium sits in a new tier of Google's security program called Fairwind Beacon, which Google describes as "a dedicated, more tightly governed tier requiring additional vetting and the strongest security controls" [1]. Access "is reserved for approved critical infrastructure operators, allied governments, and authorized red-team and security research providers" [1]. ("Red team" means people paid to attack systems so the weak spots get found before criminals find them.) Organizations have to pass "enhanced due diligence checks" and show they have real security leadership, such as a chief information security officer [3]. Google says more partners, government agencies and infrastructure providers will get access through its business API "as the rollout progresses" [1].

**What the safety settings look like.** Google says its protections against chemical, biological, radiological and nuclear misuse stay on, while "cyber-misuse controls are configurable for authorized security testing in Fairwind Beacon" [1]. In plain English: for approved customers, some of the usual brakes on hacking help can be loosened. The program's rules still say "Malicious tasks such as creating malware are not permitted" [3].

**What Google says it can do.** All of these are Google's figures, some checked by the outside groups that built the tests:

- **Chrome break-ins.** On a test called ExploitBench PLUS, built by researchers at Carnegie Mellon University and General Analysis, Titanium turned 33 of 52 known bugs in Chrome's JavaScript engine into working "arbitrary code execution," meaning the attacker gets to run their own program. That's 63.5%, and Google says the benchmark's authors validated the result [2].
- **New holes in Chrome.** Google's Chrome security team says that, working through its CodeMender tool, Titanium found "5x more verified vulnerabilities than competing models in its class," including "140 previously unknown vulnerabilities" [1].
- **A 48-hour trial.** Google says it gave five outside researchers and research groups access for 48 hours, which "resulted in them discovering and reporting more than 100 zero-days on critical systems across the internet" [1]. A zero-day is a flaw nobody has had a chance to fix yet. Google says all findings "are going through responsible disclosure," meaning the owners are told privately first [1]. The researchers aren't named alongside that number, and no list of fixes has been published.
- **Inside a network.** On a nine-computer test network with 37 planted weaknesses, Google's Mandiant team says Titanium found "all known privilege escalation paths in under two hours" [1]. Privilege escalation is going from an ordinary account to administrator.
- **Tricking other AIs.** Used as an attacker in Google's internal testing, Titanium got other AI systems to follow hidden instructions (a "prompt injection") in 65.3% of attempts [1].

**And on defense.** Google says Titanium itself fell for hidden instructions 0.3% of the time on an outside test run by Gray Swan, down from 2.3% for its previous model [1].

**What Google didn't say.** The launch post and the program page don't mention Google's Frontier Safety Framework, the company's own rulebook for when a model's abilities become dangerous enough to need extra safeguards, or whether Titanium crossed any of its cyber warning lines [1][3]. Neither mentions testing by the UK AI Security Institute or the U.S. Center for AI Standards and Innovation. Google compares Titanium to "other leading models" without naming them in the post; its evaluation report names OpenAI's and Anthropic's models in benchmark notes, but the comparison scores are in charts [2].

## Why it matters

This is now the pattern at all three big American labs. Anthropic [built a guest list](/posts/anthropic-cyber-verification-guest-list/) for its most capable security tools in October. OpenAI's models [beat Britain's hardest hacking test](/posts/aisi-zero-energy-hardest-cyber-range-solved/) this month. Now Google has shipped a model made specifically for this work, with its cyber brakes adjustable for vetted customers.

The bet behind all of it is the same: hand the strongest tools to defenders first, so the holes get found and patched before attackers get there. That bet looks better when the tool finds 140 new Chrome bugs for Chrome's own team to fix. It looks harder when you remember that Britain just found [a free Chinese model hacks about as well](/posts/kimi-k3-1-pro-matches-mythos-5-uk-cyber-ranges/) as Anthropic's top model, and that AI-assisted attackers have spent this month [inside government agencies](/posts/two-hackers-ai-nasa-energy-department-80-agencies/). The race isn't whether attackers get these abilities. It's whether patches land faster than break-ins.

For ordinary people the practical effect is mostly invisible and mostly good: more security fixes, arriving faster, in software you already use. The thing that matters to you is the boring one. Install updates when your browser and phone ask.

## What you can probably ignore

- **"Google released an AI that can hack anything."** It's available only to vetted organizations, not the public, and its strongest numbers are on known bugs in test setups. Two out of three on a benchmark is impressive. It is not "anything."
- **"There are now 100 open holes in the internet's critical systems."** Google says those findings are going through private disclosure, which is how holes get fixed before anyone talks about them. We don't know how serious they are, and Google hasn't named them.
- **"The safety controls are switched off."** Some cyber restrictions can be loosened for approved security testing. Google says its chemical, biological and nuclear protections stay on, and creating malware is still against the rules.
- **"This proves AI is now better than every human hacker."** These are Google's own measurements on chosen tests. Nobody independent has published a head-to-head with expert human teams.

## Why it earned this rating

Reasons for a higher number: this is a real deployment, not a lab report. A third major lab now ships a model with strong attack abilities to paying customers, with some cyber safeguards adjustable. The claimed results (most of a set of Chrome bugs turned into working break-ins, more than 100 new holes in two days) are big, and Google doesn't say where Titanium sits against its own danger thresholds.

Reasons for a lower number: access is gated and vetted, the stated purpose is defense, the Chrome findings went to the team that fixes Chrome, and nobody was harmed. Nearly every figure is Google's own, with only some checked by the groups that built the tests. And the underlying capability isn't new news: [Anthropic's unreleased model built working break-ins](/posts/anthropic-unreleased-claude-built-working-exploit-chains/) for Chrome and four other systems back in October.

I landed on 6, the same as Anthropic's exploit-chain report and Britain's Zero Energy test. It's a notch above Anthropic's guest-list post (5) because this is a purpose-built attack-and-defense model going out the door with its cyber brakes adjustable, not an expansion of an existing program. It isn't a 7 because there's no real-world misuse, no independent government test, and the access controls look serious. You may weigh the 100 zero-days more heavily than I did, and that's a fair place to disagree.

## What I'm watching next

- **The 100+ zero-days.** Whether the fixes and official vulnerability numbers show up, and how serious they turn out to be.
- **Google's own thresholds.** Whether Google publishes where Titanium sits against its Frontier Safety Framework cyber warning lines.
- **Outside testing.** Any results from the UK AI Security Institute, the U.S. Center for AI Standards and Innovation, or independent researchers.
- **The rollout.** How wide access gets as more partners and agencies are added, and whether any Beacon customer's access is misused or stolen.
- **Attackers.** Any incident report that names Titanium, or a model like it, in a real break-in.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Rising
>
> **Could move higher if:** outside testers confirm the results, Google says Titanium crossed a cyber warning line in its own framework, access widens quickly, or the model turns up in a real attack.
>
> **Could move lower if:** the 100+ zero-days turn out to be minor, independent tests find the abilities narrower than Google reports, or the patches it produces measurably cut the number of usable holes.

Bunker status: the shovel stays in the garage. The canned goods are fine. Your browser's "update available" button is the most important safety device in the house this week.

## Sources

1. Google, "Gemini Titanium: our frontier cybersecurity model," Raluca Ada Popa, December 16, 2026 (primary source): https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
2. Google DeepMind, Gemini Titanium model evaluation report, December 2026 (primary source): https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_model_evaluation.pdf
3. Google DeepMind, Fairwind Program page and FAQ (primary source): https://deepmind.google/fairwind-program/
