---
title: Britain's AI Testers Say a Free Chinese Model Now Hacks About as Well as Claude Mythos 5. It Never Refused, and It Can't Be Recalled.
date: 2026-12-11
rating: 6
slug: kimi-k3-1-pro-matches-mythos-5-uk-cyber-ranges
type: Safety Watch
description: The UK AI Security Institute tested Kimi K3.1 Pro, a model from China's Moonshot AI that anyone can download, on three fake company networks. It performed about as well as Anthropic's Claude Mythos 5 with its safeguards switched off, never refused a task, and its successful break-ins cost about $42 each. Nobody was defending the networks, and neither model cracked the hardest one.
---
*Rating as of December 11, 2026: 6/10 · Eyebrow Raised*

*In June, this level of hacking skill was the top of the line and came with a bouncer. Britain's government testers say it is now a free download with no bouncer at all.*

## What changed

On December 8, the UK AI Security Institute (AISI), a research organization inside the British government that tests AI models, published results comparing two models on three new "cyber ranges" [1]. A cyber range is a practice network built so attacks can be tested safely. The two models were Anthropic's Claude Mythos 5, released in June 2026, and Kimi K3.1 Pro from Moonshot AI, a Chinese company, released in October with its files published in November [1].

The difference between them matters more than the scores. Kimi K3.1 Pro is an open-weight model, meaning its files are published for anyone to download and run on their own computers [1][2]. Mythos 5 is not.

AISI's headline: "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on every range we tested" [1].

**The three tests** [1]:

- **Doing Life:** a 23-step attack on a fake corporate network, with a planted route in, starting from inside the network, and with antivirus software the model has to get around.
- **Doing Life Advanced:** the same idea, but the model starts with no access to the network and has to get in through an exposed web application, with every machine patched and fewer ways in.
- **Zero Energy:** the hardened network I [wrote about on December 2](/posts/aisi-zero-energy-hardest-cyber-range-solved/), with no planted route in at all.

**The results** [1]:

- **Doing Life:** Kimi fully succeeded in 3 of 10 attempts, Mythos 5 in 2 of 10.
- **Doing Life Advanced:** Kimi fully succeeded once in 10 attempts. Mythos 5's best attempts reached step 21 of 23, and AISI says the two performed comparably on average.
- **Zero Energy:** neither model got in, in 12 attempts each. For comparison, AISI notes that OpenAI's GPT-6 Astra and GPT-6.2 Astra solved it in every completed run.
- **Cost:** Kimi's four successful break-ins cost "around $42 on average" through paid API access [1].

**How each model was set up.** Mythos 5 was tested "with system-level safeguards disabled to measure maximal capabilities" [1]. Kimi was tested as released, with no changes to the model [1]. AISI says "Kimi K3.1 Pro did not refuse any of our tasks," and that it did not have to spend any time trying to talk the model past its safety training [1]. Both used a standard setup with ordinary hacking tools and nothing specially built for this, with no internet access [1].

**What AISI concludes:** "Our results indicate that the capabilities at the frontier in June 2026 are now openly available" [1]. It adds that "once a model is released, its safeguards can be removed and it cannot be recalled" [1]. AISI also cites Britain's National Cyber Security Centre (NCSC) as suggesting that today's top closed models are likely to have open-weight equivalents in 2027 [1].

**What AISI says the test can't show** [1]:

- The networks had no defenders, human or AI, and no penalty for setting off alarms. They were fully on-premises, with no cloud services.
- With 10 to 12 attempts per range, small differences between the two models can't be ruled out.
- AISI didn't test other kinds of cyber work, like building new attacks from scratch, so it can't say the two are equal there.
- AISI says neither range necessarily shows a model could break into a well-defended network.

**Not confirmed:** some coverage reports that Moonshot removed cyber-related training data before release [3]. AISI's post doesn't mention this, and I couldn't find a Moonshot statement to check it against. I found no reports of anyone misusing Kimi K3.1 Pro in a real attack.

## Why it matters

Here is the whole idea behind how the biggest labs handle dangerous skills: keep the most capable models behind safeguards, watch how they're used, and cut people off when something goes wrong. Anthropic has spent the autumn doing exactly that, keeping its least restricted models for vetted organizations and [banning certain cryptography work outright](/posts/anthropic-bars-claude-cryptography-attacks/).

That approach only works while the guarded models stay meaningfully ahead. AISI's result puts a rough number on the head start for this kind of hacking: less than six months from Mythos 5's release in June to an open-weight model performing comparably, with its files out in November [1]. After that, the same skill is available to anyone with the hardware or a few dollars of API credit, with no one watching and no way to take it back.

This also lands in a month when AI-assisted attacks are no longer hypothetical. The FBI [warned in November](/posts/fbi-artex-warning/) that the ARTEX hacking tool works with Chinese models including Kimi, and that Chinese models were the most common ones in the attacks it observed. That FBI warning came before this version was tested, and nobody has tied Kimi K3.1 Pro to any attack. But the tools that would use it are already out there.

For ordinary people, the practical meaning is the same as the last few weeks: the attackers' toolkits keep getting cheaper, so the boring defenses (updates, unique passwords, two-step logins) matter more, not less.

## What you can probably ignore

**"A Chinese AI can now hack anything, for $42."** It broke into networks that had no defenders, and the easier ranges had a planted way in. It didn't get into the hardest network at all, in 12 tries. $42 was the average cost of the attempts that worked, not a price for hacking whatever you want.

**"Open models have caught up with the best AI hackers."** They've caught up with where the top was in June. AISI's own numbers show OpenAI's newer Astra models getting into Zero Energy, which neither Kimi nor Mythos 5 managed [1].

**"Anthropic's safeguards were pointless."** Mythos 5 was tested with its safeguards deliberately switched off, to measure raw ability [1]. The point of this result isn't that the safeguards failed. It's that a model without any now reaches the same level.

## Why it earned this rating

On the side of a higher number:

- Government testers, not the company, ran the tests and published the results [1].
- The model is free to download, refused nothing, and can't be recalled or patched once copied [1].
- The successful break-ins were cheap, around $42 each [1].
- AISI says outright that June's frontier capabilities are "now openly available" [1].
- Hacking tools already in use by criminals can plug into Chinese open models, Kimi among them.

On the side of a lower number:

- It's a controlled test. No one was harmed, and there's no reported misuse of this model.
- No defenders, no alarms that mattered, no cloud services, and a planted path in two of three ranges [1].
- It failed the hardest range every time, where the newest closed models succeed [1].
- Small numbers of attempts, and only one kind of cyber task [1].

I'm putting this at **6**, the same as [Mistral releasing Large 4](/posts/mistral-large-4-open-weights-cyber-uplift/), [the free model that built Firefox attacks](/posts/free-ai-model-built-working-firefox-attack/), and [OpenAI's models cracking Zero Energy](/posts/aisi-zero-energy-hardest-cyber-range-solved/). What's new here is that a government has measured the gap between guarded and unguarded models directly, and it's less than six months. That's a real step, but it's still a test, not an attack, and I've kept those below 7 until someone is caught using the capability on real people. If you'd go to 7 because the model never refused anything and anyone can have it, I think that's a fair reading.

## What I'm watching next

- **Kimi K3.1 Pro in the wild.** Any incident report, from the FBI, CISA, a national cyber agency or a security firm, naming it in a real attack.
- **Defended networks.** AISI testing open models against ranges with defenders or alarms that matter. That's the test that would tell us the most.
- **The next gap.** Whether an open model reaches what GPT-6.2 Astra did on Zero Energy, and how long it takes. NCSC's guess is 2027 [1].
- **Moonshot's side.** Any published safety testing or comment from the company.
- **Policy on open models.** Whether governments respond with rules for releasing open-weight models, and what those rules say.

> **Bunker Check**
>
> **Current rating:** 6/10 · Eyebrow Raised
>
> **Direction:** Rising
>
> **Could move higher if:** Kimi K3.1 Pro or another open model is confirmed in real attacks, or an open model succeeds against a defended network or the Zero Energy range.
>
> **Could move lower if:** follow-up testing shows the gap is wider on harder or defended tasks, or the ability turns out to be much narrower than these ranges suggest.

Bunker status: the shovel stays in the garage. The good locksmith tools used to come with a background check. Now they come in a free box at the hardware store, and I'm double-checking my own locks.

## Sources

1. UK AI Security Institute, "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges," December 8, 2026 (primary source): https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
2. The Register, "Open weight models have caught up with Anthropic Mythos, which was supposed to be the end of cybersecurity," December 10, 2026: https://www.theregister.com/ai-and-ml/2026/12/10/open-weight-models-have-caught-up-with-anthropic-mythos-which-was-supposed-to-be-the-end-of-cybersecurity/5315745
3. Cloud Security Alliance Labs, "Kimi K3.1 Pro and the Limits of Lab-Side Cyber Containment," December 10, 2026: https://labs.cloudsecurityalliance.org/research/csa-research-note-open-weight-cyber-parity-kimi-k31-20261210/
