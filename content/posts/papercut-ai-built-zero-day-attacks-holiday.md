---
title: PaperCut Says AI-Built Attacks Are Hitting Customers' Print Servers. It Says Consider Taking Exposed Ones Offline Until the Fix Ships.
date: 2026-12-27
rating: 5
significance: 5
risk_direction: Mixed
evidence_confidence: Medium
personal_action: Only if your organization runs a PaperCut NG or MF server
means_for_you: If you don't look after a PaperCut print server, nothing changes for you; if your workplace or school uses one, the fix is out now and whoever runs IT should install it before attackers work backward from it.
slug: papercut-ai-built-zero-day-attacks-holiday
type: Safety Watch
updated: 2026-12-29
description: PaperCut says attackers used complex AI-generated attack chains against internet-facing NG/MF print servers before a fix existed, and that Anthropic's security researchers helped spot it. The fix shipped on schedule on December 28 (US time), and PaperCut warns attackers typically turn fixes into new attacks within 24 to 48 hours.
---

*Rating as of December 29, 2026: Bunker 5/10 · Eyebrow Raised | Significance 5/10 · Substantial*

*This isn't a lab test. A real software vendor is telling real customers that AI-built attacks are hitting them right now, timed for when the IT staff are away. One caveat up front: Anthropic has not confirmed any of this in its own words, no victims have been named, and the AI claim rests on PaperCut's account of confidential briefings.*

## What changed

**Update, December 29, 2026:** The fix shipped on schedule. PaperCut's notice now reads "PaperCut NG/MF 26.0.8 and 25.0.15 are now available," released at 23:00 UTC on December 28 [1][4]. The security firm Tenable, summarizing PaperCut's new bulletin, lists seven newly disclosed flaws, two of them rated critical, and two of the seven credited to Anthropic's threats team "assisted by Claude" [4]. Tenable reports that PaperCut knows of a small number of attacks chaining up to four of the flaws, and that PaperCut hasn't said which of the seven were used [4]. I couldn't open PaperCut's new bulletin myself in this run, so the flaw list here rests on Tenable's summary. Still no victim count, no named victims, and no public evidence of the AI part; as of December 28, CISA hadn't added the new flaws to its known-exploited list [4]. PaperCut's own warning now applies in reverse: it says attackers typically turn a fix into a working attack within 24 to 48 hours, so unpatched servers are most exposed this week [1]. Tenable also notes the update won't clean up a server that was already broken into [4]. If you run one: patch, then check for the warning signs PaperCut lists. I'm holding the rating at 5 for now (see the Bunker Check).

On December 24, PaperCut, which makes the NG and MF software organizations use to run their printers, posted an urgent notice to customers [1]. "We are aware of targeted exploitation of servers that can be reached from the internet," it says [1]. A zero-day attack is one that uses a flaw before a fix exists, and that's the situation here: the fix isn't out yet.

The AI part comes from PaperCut's own notice. It says it has received "confidential briefings from security intelligence groups and Anthropic's security research lab, that complex AI generated multi-step attacks are currently being developed and used against PaperCut NG/MF" [1]. A multi-step attack chains several weaknesses together, each one opening the door to the next. PaperCut says the chain here is "sophisticated and complex, chaining multiple CVEs" (CVEs are the catalog numbers given to known security flaws) [1]. It also calls this "the second significant AI-assisted attack targeting PaperCut in the past few months" [1].

According to PaperCut, Anthropic's security researchers noticed "problematic activity" through their own detection systems, investigated, and, "with the assistance of Claude," identified potential exploits and reproduced them in their own lab [1]. They passed this on under Anthropic's coordinated disclosure policy [1]. I haven't found a statement from Anthropic itself, so all of this is PaperCut's account.

The fixes, versions 26.0.8 and 25.0.15, are scheduled for 23:00 UTC on Monday, December 28 (6 PM US Eastern, and 10 AM Tuesday in the Australian Eastern time PaperCut uses) [1]. PaperCut says fixes can't be backported to version 24 or earlier, so customers on old versions need to upgrade first [1]. Until then, its advice is blunt: "Consider taking internet-facing servers off the internet now until the fix is released" [1]. It says hiding the server behind a reverse proxy or changing its port doesn't protect it, and that not using a feature doesn't either [1]. It also lists signs of compromise to check for and says a compromised server should be wiped and rebuilt from a clean backup [1].

PaperCut believes the timing is deliberate: "It is likely that this attack is deliberately timed at this time of year to take advantage of low staffing" [1]. It also says that once fixes are released, "within 24 to 48 hours automated bots are reverse engineering and weaponizing fixes" [1]. That means attackers work backward from a patch to find the hole it closes, then attack anyone who hasn't installed it yet. The security firm Field Effect published its own warning the same day and describes the attacks as "AI-assisted, multi-stage attacks" [2].

**Not confirmed.** PaperCut hasn't named the flaws, said how many customers were hit, or said who the attackers are. It says it "does not have any knowledge of, and has not been briefed on, the identity of the attackers" [1]. The technical details are being held back until the fix ships [1]. Two weeks earlier, PaperCut's December 10 bulletin listed eight other flaws and said it was "not aware of any of them being actively exploited" [3]. The new notice doesn't say whether those eight are part of this chain. "AI-generated" is how PaperCut describes what it was told in confidential briefings. Nobody has published evidence of it yet.

## Why it matters

Most AI cyber stories on this site have been about what models can do in a test, or reporting that relies on anonymous sources. This one is a named company telling its own customers, in writing, to consider taking exposed servers offline because AI-built attack chains are being used against them. That puts the "AI speeds up hacking" story in a support article that real IT staff have to act on over the holidays.

It also shows the speed problem from both ends. The attackers are using AI to build complex chains and, PaperCut says, to pick apart patches within a day or two. The defense that caught it was also AI-assisted, with Anthropic's researchers using Claude to reproduce the attacks. The window between "fix released" and "fix weaponized" is shrinking, and the people who have to close it are often off work this week.

For most readers, the practical point is small and specific. If your office, school or library runs its printing through PaperCut, the person who manages it should see this notice today, not on January 4.

## What you can probably ignore

**"AI is now hacking printers on its own."** Nothing says the attacks ran without people. PaperCut says AI was used to develop the attack chains, and attackers are using it. Humans are still choosing the targets and the timing [1].

**"Your home printer is at risk."** This is about PaperCut NG and MF servers that can be reached from the internet, software organizations run to manage their printers [1]. It isn't about the printer on your desk.

**"Every PaperCut customer has been hacked."** PaperCut describes "targeted exploitation" and hasn't said how many customers were affected [1]. Servers that can't be reached from the internet are in a much better spot, though PaperCut still says to restrict access and patch quickly [1].

## Why it earned this rating

Reasons for a higher number: this is real-world exploitation, not a lab result. A named vendor confirms it in writing. AI is said to be part of how the attacks were built. It's the second AI-assisted campaign against the same company in a few months [1]. And it's timed for when defenders are thin. It fits the pattern from the [bank attacks](/posts/banks-ai-cyberattacks-canada-cash-guidance/) and the [hackers who hit about 80 government agencies](/posts/two-hackers-ai-nasa-energy-department-80-agencies/).

Reasons for a lower number: it's one product, and a fix is days away. PaperCut's workaround, cutting internet access, is simple and fully under customers' control. No victims, breach counts or damage have been reported. The AI claim comes secondhand through the vendor, from confidential briefings, with no public technical evidence yet.

I landed on Bunker 5, Eyebrow Raised. That's below my older single ratings of 8 for the bank and government-agency attacks, which involved many victims, sensitive targets, or wider uncertainty. Here the damage so far is unknown and there's a clear way to contain it. Significance is 5, Substantial: a real, documented step in a trend we were already tracking, not a turning point. If you think a confirmed, in-the-wild AI-built zero-day deserves more, that's a fair argument, and the first victim counts could get me there.

## What I'm watching next

- **The December 28 release and bulletin.** Which flaws are in the chain, how severe they are, and whether PaperCut publishes evidence of the AI involvement [1].
- **Victims.** Any organization confirming a breach through PaperCut, especially schools, hospitals or local governments.
- **Anthropic's own account.** Whether Anthropic publishes what its detection systems saw and how Claude was used to reproduce the chains.
- **Government action.** Whether CISA adds the flaws to its known-exploited list or issues an advisory once the CVEs are public.
- **The 24-to-48-hour claim.** Whether attacks spike right after the patch, as PaperCut expects [1].

> **Bunker Check**
>
> **Current rating:** Bunker 5/10 · Eyebrow Raised | Significance 5/10 · Substantial
>
> **Direction:** Mixed. The fix shipped on time, which is the good half of my "could move lower" test. The other half, few confirmed victims, can't be judged yet: the 24-to-48-hour window PaperCut warned about is open right now. I'll revisit once it closes.
>
> **Could move higher if:** confirmed breaches turn up at sensitive organizations, the patch is weaponized at scale within days, or the same AI-built approach shows up against other vendors.
>
> **Could move lower if:** the fix ships on time with few confirmed victims, or the technical details show the AI part was minor.

Bunker status: the shovel stays in the garage. If you run a PaperCut server, the fix is out: install it now, and keep it off the open internet until you have.

## Sources

1. PaperCut, "Advance notice - PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026," published December 24, 2026 (AEDT). https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/ (primary source)
2. Field Effect, "Active exploitation of zero-day vulnerabilities in NG/MF servers," December 24, 2026. https://fieldeffect.com/blog/active-exploitation-of-zero-day-vulnerabilities-in-ngmf-servers
3. PaperCut, "PaperCut NG/MF Security Bulletin (10 Dec 2026)." https://www.papercut.com/kb/Main/security-bulletin-dec-2026/
4. Tenable, "Frequently Asked Questions About PaperCut NG/MF Zero-Day Vulnerabilities," published December 24, 2026, updated December 28, 2026. https://tenable.com/blog/frequently-asked-questions-about-papercut-ngmf-zero-day-vulnerabilities
