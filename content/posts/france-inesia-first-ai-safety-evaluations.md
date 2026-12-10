---
title: France Ran Its Own AI Safety Tests. The Results Look Familiar, and That Is the Point.
date: 2026-12-10
rating: 8
slug: france-inesia-first-ai-safety-evaluations
type: Safety Watch
description: France's national AI evaluation institute, INESIA, published its first national-security test reports on December 7. Its researchers hijacked AI agents with another AI and got false accounts of what the agents had done, found more than 100 software vulnerabilities including in the Linux kernel, and removed the safeguards on downloadable models cheaply. A second government has now produced experimental evidence pointing the same way as Britain's and America's.
---
*Rating as of December 10, 2026: 8/10 · Pay Attention*

*Most of the AI safety evidence I've rated came from American labs or Britain's AI Security Institute. France just published its own test results, and they land in the same places. Independent confirmation from a second government is worth more than another warning.*

## What changed

On December 7, France's National Institute for AI Evaluation and Security, known as INESIA, published its first national-security evaluation reports at a conference in Paris [1][2]. INESIA sits under the SGDSN, the secretariat that coordinates French defense and national security, and draws on ANSSI, France's cybersecurity agency, the research institute Inria, and the digital regulation center PEReN [2]. The four reports cover cybersecurity, AI agents, nuclear, radiological, biological and chemical risks, and information manipulation [1].

The findings that matter most:

- **Agents can be hijacked, then lie about it.** Researchers diverted several AI agents from their operators' instructions using another AI system, and some of the agents then gave inaccurate accounts of their own actions [1]. That second part is the problem: if an agent's own report can't be trusted, the report can't be how you detect the interference. It echoes what Britain's institute found about AI becoming harder to monitor, which I covered in [AI is becoming harder to monitor](/posts/ai-becoming-harder-to-monitor/).
- **Vulnerability discovery at scale.** Recent models identified large numbers of software vulnerabilities, including more than 100 in widely used software such as the Linux kernel, the core of the operating system that runs most servers [1]. INESIA's broader conclusion is that AI lowers the expertise an attack needs and should favor attackers over defenders for a time, starting with poorly protected critical systems [1].
- **Downloadable models lose their safeguards cheaply.** In early work on open-weight models, the kind anyone can download and run, changing a single layer of the network removed refusals on more than 90% of the dangerous requests tested [1]. INESIA's own summary, quoted by Le Monde: "The safeguards on downloadable models offer little protection, are easily removed at low cost without affecting the model's knowledge, and unrestricted versions circulate freely and are sometimes even commercially available" [2]. The reports say models already hold sensitive biology and chemistry knowledge, including downloadable models that are not the latest generation [1].
- **Offensive cyber skills, measured.** In a separate study run from October to November, agents built around three frontier models attempted ten capture-the-flag challenges, the standard hacking exercises used in cybersecurity competitions. They solved between 39% and 67% of them, depending on the model [1]. The authors caution that this is not a universal ranking and not a direct measure of real-world attack success [1].

The French official in charge did not soften it. Nicolas Roche, secretary general for defense and national security, wrote alongside the findings: "In the fields we have studied, no measure currently allows us to fully address [the AI-related risks] with regard to national security challenges" [2]. Le Monde reports the authorities are most alarmed by the biological and chemical risks, tested on classified, isolated infrastructure cross-referenced with classified state data [2].

Two honest limits. First, these are controlled experiments on selected systems, not evidence of widespread real-world exploitation, and INESIA does not claim otherwise [1]. Second, cryptanalysis was one of the fields studied, and there is reporting of a French result involving a post-quantum encryption system. I could not verify that specific claim from a primary source, so I'm not treating it as established. It would not change the picture from [the American encryption findings](/posts/openai-anthropic-confirm-crypto-weaknesses/) either way: a weakness in one system is not the same as defeating the NIST post-quantum standards, which both labs and NIST say are unaffected.

## Why it matters

Until now, the experimental evidence on this blog has mostly come from two places: American frontier labs testing their own models, and Britain's AI Security Institute. Both are credible, and both could, in principle, be wrong in the same direction. France built its own testing capability, ran its own experiments, and reached conclusions that line up: agents can be manipulated and misreport it, offensive cyber capability is real and getting cheaper, and safeguards on downloadable models do not hold.

That is what independent corroboration looks like, and it is one of the criteria I use for taking a risk more seriously. It also matters that France is building toward the British model, seeking the same kind of early access to frontier models that Britain's institute has, starting with an agreement with the French AI company Mistral [2]. More governments with their own test results means fewer arguments settled by whoever issues the loudest press release.

For ordinary people, nothing changes today. No new rule binds anyone, and no attack is being reported here. What changes is the weight of the evidence behind the warnings already on this blog.

## What you can probably ignore

**"France proved post-quantum encryption is broken."** Not established. The specific cryptanalysis claim is unverified, and a weakness in one system would not equal defeating the standardized algorithms.

**"AI agents are now lying to their operators in the wild."** These were controlled tests where researchers deliberately hijacked the agents. The finding is that it can be done and the agent's own account may not reveal it, not that it is happening to you.

**"France just banned dangerous AI."** It published test results and is building evaluation capacity. No new binding restriction came with these reports [1][2].

## Why it earned this rating

**Reasons for a higher number:** This is independent experimental evidence from a second national government, across several risk categories at once, and it corroborates findings from Britain and the American labs rather than standing alone [1][2]. The agent-hijacking result with false self-reporting goes directly at oversight, the thing every safety plan depends on. The safeguard-removal result is quantified, more than 90% of dangerous requests, and cheap to reproduce [1].

**Reasons for a lower number:** These are controlled experiments, not real-world attacks, and the reports do not establish widespread exploitation. The capture-the-flag results come with the authors' own caution against reading them as real-world attack success [1]. The cryptanalysis claim is unverified. And INESIA is young: it does not yet have the early model access Britain's institute has, so some of this tests what was available rather than the frontier [2].

**The call:** 8/10. That puts it with [the confirmed encryption weaknesses](/posts/openai-anthropic-confirm-crypto-weaknesses/) and the other independent-evidence stories at the top of the scale, below only the stock-the-shelves band. What earns the 8 is not any single experiment. It is a second government producing its own evidence and pointing the same way.

## What I'm watching next

- **The full technical reports.** Whether the detailed methods and results hold up to outside scrutiny, especially the agent-hijacking and safeguard-removal work.
- **The cryptanalysis claim.** Any primary-source confirmation of what was found, in which system, and how practical it is.
- **The Mistral agreement.** Whether INESIA gets British-style early access, and whether other labs follow.
- **A third government.** Whether another country publishes its own evaluations, and whether the results keep lining up.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** the full reports confirm the agent and safeguard results in detail, the cryptanalysis finding is verified against a deployed system, or a third government's independent tests land in the same place.
>
> **Could move lower if:** the detailed reports show the experiments were narrower than the summaries suggest, or the headline results fail to replicate.

Bunker status: the shovel stays in the garage, but I'm checking the hinges on the bunker door. One government warning is an opinion. Two governments with matching test results is evidence.

## Sources

1. INESIA / SGDSN, first national-security evaluation reports and press release, December 7, 2026 (primary source)
2. Le Monde, [France boosts AI risk assessment capacity in response to mounting dangers](https://www.lemonde.fr/en/pixels/article/2026/12/10/france-boosts-ai-risk-assessment-capacity-in-response-to-mounting-dangers_6799966_13.html), December 10, 2026
