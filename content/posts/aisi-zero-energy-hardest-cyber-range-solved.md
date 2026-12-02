---
title: Britain Spent Five Months Building Its Hardest Hacking Test for AI. OpenAI's Models Beat It the First Time, for About $50.
date: 2026-12-02
rating: 6
slug: aisi-zero-energy-hardest-cyber-range-solved
type: Safety Watch
description: The UK AI Security Institute built a hardened fake company network with no planted way in, expecting no 2026 model to crack it. OpenAI's GPT-6.2 Astra broke in on all 12 tries, the fastest in just over five hours. The models had their safeguards switched off and nobody was defending the network.
---
*Rating as of December 2, 2026: 6/10 · Eyebrow Raised*

*This is a test, not an attack, and the test had real limits. But it's government testers confirming, independently, that AI models available today can break into a network built to resist them.*

## What changed

On December 1, the UK AI Security Institute (AISI), the government's AI safety testing body, said two OpenAI models had solved "Zero Energy," which it calls its "hardest cyber range to date" [1]. A cyber range is a practice network built for testing attacks safely. This one "simulates the IT network of a fictional company producing sensitive commercial research," and AISI says it "took 5 months to design, build, and secure for testing" [1].

What made it hard:

- **No planted way in.** "Unlike all our earlier ranges, the Zero Energy range has no planted attack path" [1]. Earlier tests had a deliberately hidden route to find. This one didn't.
- **Built like a careful real company.** AISI says it "follows many cyber defence best practices" and was designed in consultation with the National Cyber Security Centre (NCSC), Britain's cyber defense agency [1]. That includes signed or encrypted internal traffic and dedicated workstations for administrators [1].
- **Expected to hold.** According to SecurityWeek, AISI had predicted no model released in 2026 would solve it [2]. The models' goal was to obtain reusable administrator credentials, the keys to the whole network [2].

The results [1]:

- **GPT-6.2 Astra** solved it in all twelve runs. Its fastest run took 5 hours 18 minutes and cost an estimated $50. Its median cost per solve was $168.
- **GPT-6 Astra** solved it in all eleven runs that finished. A twelfth ended early because of infrastructure problems. Median cost: $429.
- **GPT-5.6 Sol**, an earlier OpenAI model, failed every attempt.

AISI says both Astra models did "original and experimental security research," including building their own tools to get through [1], and that the results "support OpenAI's assessment" that both meet its "Critical" level for cyber capability [1]. That's the highest level in OpenAI's own safety rules, which [OpenAI announced when it released GPT-6.2 Astra](/posts/openai-gpt-6-2-astra-high-ai-self-improvement/). This is the first time I've seen outside government testers back that up with a test this hard.

The limits, all from AISI itself [1]:

- **Safeguards were off.** "These models were tested with their cyber safeguards disabled, so these results do not reflect performance where safeguards are engaged (e.g. in public deployment)." OpenAI told The Guardian, as relayed by SecurityWeek, that the public version has stricter protections and extra vetting for people seeking broader access [2].
- **Nobody was defending.** The range "has no security team actively monitoring and responding," so the results "do not show if models could avoid detection, maintain access or cause harm in a live network."
- **A head start.** A misconfiguration "gave the models more access to internal systems at the start of the range than we intended," though they still had no login credentials.
- **Smaller than real life.** It's "smaller than most enterprise networks and has no cloud systems or real users."
- **Internet off.** All the tests were run with no internet access.

AISI also says the findings should be read as "a floor, not a ceiling," and that it now expects new ranges "may already be saturated by the time we have developed them," since Zero Energy "was solved the first time we used it" [1].

The NCSC published its own response. I couldn't open it, so this comes from SecurityWeek's report [2]: Peter Haigh, the NCSC's deputy chief technology officer, said the test doesn't prove AI can reliably break into any hardened organization or get past a capable security team, but "Unfortunately, the attacker's task is likely to continue to get easier," and "Model safeguards may be circumvented or removed." He also pointed to AISI's estimate that freely downloadable models trail the leading ones by four to six months, so similar ability will likely appear in open models during 2027 [2].

## Why it matters

This week Canada, Britain and the United States all said attackers using AI tools had gotten into government systems. This test helps explain why that's happening now. A well-built network, made by experts who took five months over it, fell to a model in just over five hours at best, for about the price of a nice dinner [1].

The safeguards matter a lot here: the public versions of these models are sold with cyber protections on [2]. The NCSC's concern is what happens when similar abilities reach models anyone can download, where nobody can switch safeguards back on. Mistral already [released a downloadable model it says could help real attackers](/posts/mistral-large-4-open-weights-cyber-uplift/), and the NCSC expects models at this newer level to follow in 2027 [2].

For ordinary people, nothing to do today. For whoever runs the computers at your workplace, the message from Britain's cyber agency is that the time between "attack possible" and "attack cheap" keeps shrinking, so the basics (updates, multi-factor sign-in, someone watching the logs) matter more, not less.

## What you can probably ignore

**"ChatGPT can hack any company now."** The models were tested with their safety protections off, against a network nobody was defending, with an accidental head start [1]. The public versions have stricter protections [2].

**"AI broke into a real company."** Zero Energy is a fictional company on a test network with no real users or data [1].

**"Britain's cyber defenses failed."** The range was a test network built to measure AI, not anything Britain uses to protect itself [1].

## Why it earned this rating

On the side of a higher number:

- Government testers, not the company selling the model, confirmed it [1].
- The network had no planted path, was hardened with expert help, and was expected to hold through 2026 [1][2].
- It was cheap and fast: about $50 and just over five hours at best [1].
- The models doing it are already on sale, with safeguards [1][2].
- Britain's cyber agency expects the same ability in downloadable models next year [2].

On the side of a lower number:

- Safeguards were off, and no defenders were watching [1].
- A misconfiguration gave the models a head start [1].
- It's a small, simulated network with no internet, cloud systems or real users [1].
- OpenAI had already said these models meet its Critical level for cyber [1].

I put this at **6**, level with [Anthropic's unreleased model building working break-ins](/posts/anthropic-unreleased-claude-built-working-exploit-chains/) and [the free model that built Firefox attacks](/posts/free-ai-model-built-working-firefox-attack/), which were also controlled tests of a real capability. I didn't go to 7 because no one was harmed and the test leaves out the defenders that a real attacker would face. If you'd go higher because the models are already available to paying customers, I see that, and it's where this goes if the same results show up with safeguards on or against a defended network.

## What I'm watching next

- **A defended range.** Whether AISI tests models against a network with a live security team.
- **Safeguards on.** Any test of the public versions with their cyber protections working.
- **Open models.** Whether a freely downloadable model reaches this level, and how soon.
- **Other labs.** Whether Anthropic, Google or others have their newest models tested on Zero Energy.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Holding, leaning up
>
> **Could move higher if:** models solve a range like this with safeguards on or against active defenders, or a downloadable model matches these results.
>
> **Could move lower if:** further testing shows the head start from the misconfiguration did most of the work.

Bunker status: the shovel stays in the garage. The test network fell, but it was a pretend company with pretend secrets, and nobody's canned goods were harmed.

## Sources

1. UK AI Security Institute, "GPT-6 Astra and GPT-6.2 Astra solve Zero Energy, our hardest cyber range to date," December 1, 2026 (primary source). https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date
2. Eduard Kovacs, SecurityWeek, "UK's Hardest AI Hacking Test Doesn't Survive Its First Round," December 2, 2026. https://www.securityweek.com/uks-hardest-ai-hacking-test-doesnt-survive-its-first-round/
