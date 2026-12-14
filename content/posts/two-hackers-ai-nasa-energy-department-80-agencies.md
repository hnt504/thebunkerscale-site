---
title: Two Hackers With AI Tools Hit NASA, the Energy Department and About 80 Government Agencies. We Know Because They Left Their Own Data Exposed.
date: 2026-12-14
rating: 8
slug: two-hackers-ai-nasa-energy-department-80-agencies
type: Safety Watch
description: Reuters reviewed the hackers' own exposed data and found about 80 government victims, including NASA, the Department of Energy, Oak Ridge National Laboratory and the Nevada National Security Site, hit through a newly disclosed Microsoft server flaw. Two hackers. Potential victims above 300. Severity still unknown.
---

*Rating as of December 14, 2026: 8/10 · Pay Attention*

*This is the third government hacking story in five days, and it is the widest one yet. It is also the one where we can see the attackers' own homework, because they accidentally left it on the open internet.*

## What changed

Reuters reported this morning that a fresh wave of AI-powered hacks has hit NASA, the Department of Energy and the Patent Office, along with nearly 80 other federal, state and local government agencies [1]. The break-ins exploited a recently revealed vulnerability in Microsoft's Internet Information Services software, the server software that runs websites and online services for a huge number of organizations [1].

The reason we know any of this: the pair of hackers behind the intrusions inadvertently exposed their own data to the internet. Cybersecurity firms including SocRadar, Hudson Rock and Infrawatch detected the activity over the past few days, and Reuters reviewed the underlying data itself, including the hackers' logs and a step-by-step accounting of how their AI tools helped compromise targets [1]. Reuters checked that data against what the firms collected to confirm its accuracy [1].

The victim list in the data includes:

- **NASA,** where the hackers' data indicated they had stolen credentials and mailbox files [1].
- **The Department of Energy,** which did not directly address the hacking but said it was aware of the Microsoft vulnerability and that its teams were "actively assessing the reported activity and have implemented appropriate measures, including securing DOE systems" [1].
- **Oak Ridge National Laboratory,** the Tennessee nuclear research and supercomputer facility, and the **Nevada National Security Site,** where American atomic weapons were once tested [1].
- **The Patent Office, the National Park Service, federal courts,** and scores of state and local agencies, including Mississippi's health department and New Mexico's environment department [1].

While the data Reuters reviewed showed about 80 victims, Hudson Rock and SocRadar put the total number of potential victims from these two hackers alone above 300 [1]. One victim, the state government of Kentucky, confirmed it "did detect malicious activity this week and acted quickly to place the server in isolation" [1]. Most of the roughly 80 victims Reuters contacted did not respond. NASA said it does not generally comment on specific vulnerability reports, CISA did not respond, and the FBI declined to comment [1].

"AI is enabling attackers to operate up to 100 times faster than before," said Huzeyfe Onal, chief executive of SocRadar [1]. Hudson Rock cofounder Alon Gal called the IIS vulnerability so easy to exploit and so widespread that it seemed "almost tailor-made for mass exploitation," and asked: "How many other attackers were doing exactly the same thing without leaving their infrastructure exposed?" [1]

**What has not been established.** Reuters could not ascertain the severity of the intrusions [1]. There is no confirmation that classified nuclear information, weapons designs or operational controls were compromised. The precise degree of AI autonomy is unknown: this was AI-assisted hacking by two people, not an AI independently deciding to attack anyone. And about 80 victims in the data is not the same as 80 confirmed successful breaches of equal depth.

## Why it matters

Scale used to be the expensive part of cybercrime. Hitting hundreds of organizations took time, expertise and people. This story is two hackers, one newly disclosed flaw in common software, and AI tools that, per the firms tracking them, let them move up to 100 times faster [1]. That is the economics changing in real time.

It also lands on top of the last ten days. [State unemployment and payroll systems were hit across at least 17 states](/posts/ai-attacks-state-unemployment-systems/), and [the White House ordered a federal cyber review on Friday](/posts/white-house-federal-cyber-review-state-attacks/). Whether those attacks and this wave are connected has not been established, and I am not going to pretend otherwise. But the pattern a reader should notice is the same one Britain's testers measured in a lab earlier this month: capable AI lowers the cost of attacking, and the defenders are patching common software one agency at a time.

The most honest sentence in the Reuters piece is Gal's question. We know about these two because they made a mistake. The ones who did not make that mistake are not in anyone's data set.

## What you can probably ignore

**"AI hacked America's nuclear weapons."** Oak Ridge and the Nevada site appear in the hackers' victim data [1]. Nobody has confirmed classified information, weapons designs or controls were taken. A name on a target list is not a compromised arsenal.

**"NASA lost control of its spacecraft."** The data indicated stolen credentials and mailbox files [1]. That is a real breach and a serious one. It is not mission control.

**"80 agencies were breached, full stop."** About 80 victims appear in the data Reuters reviewed, potential victims from the two hackers run above 300, and severity is unconfirmed [1]. Those are three different numbers measuring three different things.

## Why it earned this rating

On the side of a higher number:

- The targets include NASA, the Energy Department, a nuclear research lab and a former atomic weapons test site, with credentials and mailbox files reportedly taken at NASA [1].
- Two people, AI assistance, hundreds of potential victims. That ratio is the story [1].
- It follows the state-system attacks and the federal review in the same week, which suggests this is a condition, not an incident.

On the side of a lower number:

- Severity is genuinely unknown, most victims have not commented, and no classified compromise is confirmed [1].
- The entry point was a known, disclosed flaw in common software. Patching closes this specific door.
- AI-assisted is not AI-autonomous. Two humans chose these targets.

The intelligence-agency intrusions earlier this month earned an 8 for sensitive targets plus AI involvement plus unknown damage. This matches that shape with a wider victim list and better evidence, since Reuters read the attackers' own logs. It stays an **8**. If investigators confirm substantial compromise of classified information or critical controls, that is a 9 conversation, and I will have it then.

## What I'm watching next

- **Severity.** Whether NASA, Energy, Oak Ridge or the Nevada site confirm what was actually taken.
- **The other attackers.** Whether more campaigns using the same flaw surface, especially ones that did not expose their data.
- **The patch race.** How fast agencies running IIS close the hole, and whether CISA issues binding guidance.
- **Connection or coincidence.** Whether investigators link this wave to the state unemployment and payroll attacks.

> **Bunker Check**
>
> **Current rating:** 8/10 · Pay Attention
>
> **Direction:** Rising
>
> **Could move higher if:** investigators confirm classified information or critical systems were compromised, or more AI-assisted campaigns at this scale surface.
>
> **Could move lower if:** the intrusions prove shallow across the board and the flaw is patched everywhere that matters.

Bunker status: the shovel stays in the garage, but I am checking the locks on the garage door. Two people with good tools should not be able to knock on 300 doors before anyone notices.

## Sources

1. Reuters, "US space, energy and patent agencies hit by new AI hacking wave, data shows," December 14, 2026. https://www.reuters.com/legal/government/us-space-energy-patent-agencies-hit-by-new-ai-hacking-wave-data-shows-2026-12-14/
