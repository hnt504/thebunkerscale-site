---
title: A 28-Hospital System Says an AI Hacking Tool Knocked It Onto Paper Charts for Ten Days. Its Records System Is Due Back Thursday.
date: 2026-12-30
rating: 6
significance: 6
risk_direction: Rising
evidence_confidence: High on the disruption, Low on how the attack worked and whether patient data was taken
personal_action: Keep a printed list of your medications, doctors and recent test results somewhere you can grab it. If you are an Orlando Health patient, bring paper orders to appointments and ignore texts asking you to reset passwords or pay bills.
means_for_you: AI hacking tools are now reaching places where people get medical care, and when a hospital's computers go dark, the backup is paper, slower appointments and postponed procedures.
slug: orlando-health-artex-hospital-cyberattack
type: Safety Watch
description: Orlando Health, which runs 28 hospitals and 15 freestanding emergency departments, took systems offline on December 20 and later said it was defending against Artex, an AI-enabled hacking tool. Staff switched to paper, some surgeries were postponed, and the health system says it will start bringing its electronic records back on December 31. It has not said whether patient data was taken.
---

*Rating as of December 30, 2026: Bunker 6/10 · Eyebrow Raised | Significance 6/10 · Substantial*

*I have covered the ARTEX hacking tool since it showed up at Korean banks in the fall. This is the first time it has been named by a big American hospital system as the thing that took its computers down.*

## What changed

On the evening of December 20, Orlando Health, a large health system in Central Florida, "purposefully took select technology systems offline to protect our patients, team members and the organization" [1]. It runs 28 hospitals and 15 freestanding emergency departments [3].

On December 24, it said what it was up against: "Orlando Health is actively defending against a cyberattack by Artex, an AI-enabled hacking tool affecting organizations worldwide" [1]. ARTEX is an open-source framework that hands the steps of a break-in to AI agents with little human supervision. It was posted on GitHub in July 2026 [1], and the FBI warned in November that several groups were using it against healthcare and other industries [1][3]. I wrote about [the FBI's warning](/posts/fbi-artex-warning/) and [the developer pulling it offline](/posts/artex-ai-hacking-tool-pulled-offline/) earlier.

**What it did to care.** Staff went to pen-and-paper charting [1]. The electronic health record (the system doctors and nurses use for charts, orders and results) went down, and Epic, the company that makes it, is supplying 400 secure Chromebooks [1][4]. Government agencies approved watermarked paper prescription forms [1]. Healthcare IT News reports that the shutdown "caused some patient appointments to be cancelled or rescheduled and some surgeries to be postponed" [2]. Local station WFTV reported one Central Florida woman's back procedure was canceled because her doctors couldn't get the authorization they needed through Orlando Health's systems; it was moved to January 6 [5]. Its Florida emergency rooms stayed open [1]. The patient portal came back partly on December 24, but scheduling, bill pay and prescription refills were still down [1][2].

**Where it stands.** On December 26, Orlando Health said it believed the incident was contained, with outside consultants checking systems before anything is restored [1][4]. On December 28 it said it had finished reloading the hospital census, the list of who is in which bed, into its records system at five hospitals, with six more close [3]. It called that "an important milestone in the restoration process" [2]. As of its latest update, it plans to begin bringing the records system back across the network on the morning of Thursday, December 31, and hasn't said when everything will be back to normal [5].

**Not confirmed.** Orlando Health hasn't said how the attackers got in, who they are, or whether patient or employee data was accessed or stolen [1][2]. No ransom demand has been reported [1]. The ARTEX link rests on Orlando Health's own statement; it hasn't published technical details, and its public updates don't name an attacker or say how the attack began [7]. A security company executive told local TV that the FBI had told his firm it had "seen a number of attacks in Orlando in healthcare that are using this Artex" [6]. That is secondhand, and I haven't seen the FBI say it directly.

## Why it matters

Most of the AI-assisted attacks on this site so far hit banks, government agencies and software companies. Painful, but a step removed from your body. A hospital system running on paper for ten days is closer to home. Nobody has reported a patient harmed, and the emergency rooms stayed open, which is the part that matters most. But postponed surgeries and canceled procedures are real costs, and they land on people who were already sick or in pain.

It also shows what these tools change. ARTEX doesn't invent new ways to break in. What it does is run more of a break-in with minimal human supervision [1], so attackers can try more doors, faster. A big hospital system has a lot of doors. The defense is the same unglamorous list it has always been: fewer things exposed to the internet, faster patching, and a practiced plan for running on paper. Orlando Health had the paper plan, and that helped keep care going.

And it puts a name and a place on a warning that has mostly been abstract. Health systems around the country will be reading this one closely.

## What you can probably ignore

**"An AI took over a hospital."** People chose the targets and turned the tool loose. ARTEX automates the steps of a break-in, and nobody has shown it acting outside what its operators asked for here.

**"Patients' records are on the dark web."** Orlando Health hasn't said whether any data was taken, and no one has published proof of stolen patient records from this attack. If that changes, patients should get formal notice.

**"Hospitals can't protect you anymore."** The emergency rooms stayed open and care continued on paper. It's slower and frustrating, and it's also what a working backup plan looks like.

## Why it earned this rating

**Reasons for a higher number:** this is real-world harm at a large hospital system, not a lab test. Care was disrupted for at least ten days, some surgeries were postponed, and the tool behind it is open-source and freely available. We still don't know whether patient data was taken.

**Reasons for a lower number:** ARTEX is a known tool, not a new capability; the FBI warned about it in November. Emergency rooms stayed open, no patient harm has been reported, the attack is believed contained, and restoration has a date. The AI link comes only from the hospital's own statement.

**The call:** Bunker 6 · Eyebrow Raised. That puts it beside [Microsoft's look inside attackers' AI agents](/posts/microsoft-agentic-attackers-own-conversations/) (6), and above [the PaperCut print server attacks](/posts/papercut-ai-built-zero-day-attacks-holiday/) (5), because patient care was actually disrupted. I stopped short of 7 because nobody has shown harm to patients or data taken, and the capability isn't new. Significance 6 · Substantial: the first big US hospital system to publicly blame an AI hacking tool, inside a trend we already knew about. If you think a hospital going to paper deserves a higher worry number, I understand that, and the next update on patient data could get it there.

## What I'm watching next

- **December 31.** Whether the records system comes back on schedule, and how long full service takes.
- **Patient data.** Whether Orlando Health finds that records were accessed or stolen, and whether it sends breach notices.
- **Evidence.** Whether the FBI or a security firm confirms the ARTEX link with technical detail.
- **Other hospitals.** Whether more health systems report ARTEX or similar AI tools, which would make this a pattern rather than one bad week in Florida.

> **Bunker Check**
>
> **Current rating:** Bunker 6/10 · Eyebrow Raised | Significance 6/10 · Substantial
>
> **Direction:** Rising. AI hacking tools have reached hospital care, and the backup plan held.
>
> **Could move higher if:** patient data turns out to have been stolen, a patient is shown to have been harmed by the outage, or other hospital systems are hit the same way.
>
> **Could move lower if:** restoration goes smoothly, a forensic review finds no data taken, or the AI tool turns out to have played a minor role.

Bunker status: the shovel stays in the garage, but I printed my medication list and put it in the drawer next to the canned goods. It cost me one sheet of paper.

## Sources

1. BleepingComputer, "Orlando Health confirms disruption caused by AI-powered ARTEX cyberattack," December 26, 2026, quoting Orlando Health's notices. https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/
2. Healthcare IT News, "Orlando Health restoring systems after AI-powered cyberattack," December 28, 2026. https://www.healthcareitnews.com/news/orlando-health-restoring-systems-after-ai-powered-cyberattack
3. Becker's Hospital Review, "Orlando Health completes 1st step in Epic restoration at 5 hospitals," December 28, 2026. https://www.beckershospitalreview.com/healthcare-information-technology/cybersecurity/orlando-health-completes-1st-step-in-epic-restoration-at-5-hospitals
4. Becker's Hospital Review, "Orlando Health restoring EHR after AI-enabled cyberattack," December 28, 2026. https://www.beckershospitalreview.com/healthcare-information-technology/cybersecurity/orlando-health-restoring-epic-after-ai-enabled-cyberattack/
5. WFTV, "Orlando Health cyberattack delays medical procedure for Zellwood woman," December 29, 2026. https://www.wftv.com/news/local/orlando-health-cyberattack-delays-medical-procedure-zellwood-woman/KAH6ON7YYJCRHDWRBSENOT6MMQ/
6. WESH, "Security expert says companies need to address AI threat as Orlando Health handles cyberattack," December 25, 2026. https://www.wesh.com/article/security-expert-talks-ai-threat-orlando-health-defends-cyberattack/74794513
7. Cyber Security News, "Orlando Health Confirms ARTEX AI Cyberattack Disrupted Hospital IT and Patient Records," December 29, 2026. https://cybersecuritynews.com/orlando-health-artex-cyberattack/
8. Orlando Health, cyber event updates page (primary source). I couldn't load it in this run, so its statements above are quoted as reported in sources 1 to 5. https://www.orlandohealth.com/updates
