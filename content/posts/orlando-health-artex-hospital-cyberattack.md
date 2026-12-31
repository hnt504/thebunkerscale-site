---
title: Orlando Health Says Core Electronic Records Are Back. Other Systems Are Still Coming Online.
date: 2026-12-30
rating: 6
significance: 6
risk_direction: Rising
evidence_confidence: High on the disruption, Low on how the attack worked and whether patient data was taken
personal_action: Keep a printed list of your medications, doctors and recent test results somewhere you can grab it. If you are an Orlando Health patient, check the hospital's updates at orlandohealth.com/updates for what is back before your appointment, and ignore texts asking you to reset passwords or pay bills.
means_for_you: AI hacking tools are now reaching places where people get medical care, and when a hospital's computers go dark, the backup is paper, slower appointments and postponed procedures.
slug: orlando-health-artex-hospital-cyberattack
type: Safety Watch
description: Orlando Health, which runs 28 hospitals and 15 freestanding emergency departments, itself took select systems offline on December 20 after a cyberattack and later said it was defending against Artex, an AI-enabled hacking tool. Staff switched to paper and some surgeries were postponed. On December 31, Orlando Health and Baptist Health said they restored access to Epic's core records system across Florida and Alabama, with other systems still reconnecting in phases. The announcement does not say whether anyone took patient data, and the hospital has not confirmed data theft or ransom demands.
---

*Rating as of December 30, 2026: Bunker 6/10 · Eyebrow Raised | Significance 6/10 · Substantial*

**Update, December 31, 2026:** Orlando Health and Baptist Health say they restored access to Epic's core records system across Florida and Alabama this morning [1]. Teams are still reconnecting pharmacy, imaging and lab systems in phases. The announcement doesn't say whether anyone took patient data. Patients should check the hospital's updates at https://www.orlandohealth.com/updates for what is back; core records returning does not mean every MyChart feature is back.

*I have covered the ARTEX hacking tool since it showed up at Korean banks in the fall. Now Orlando Health says it is defending against Artex, and that attribution is the hospital's own, not an independent forensic finding published so far.*

## What changed

On the evening of December 20, Orlando Health, a large health system in Central Florida, itself took select systems offline after a cyberattack. In its own words, it made the "purposeful and proactive decision to take offline select information technology systems out of an abundance of caution to protect our patients, team members and organization following a recent cyberattack" [1]. It runs 28 hospitals and 15 freestanding emergency departments [4].

The hospital later named what it says it is up against: "Orlando Health is actively defending against a cyberattack by Artex, an AI-enabled hacking tool affecting organizations worldwide" [1]. That ARTEX attribution comes from Orlando Health itself. The hospital has not published independent forensic confirmation or technical details showing how ARTEX was used here. ARTEX is an open-source framework that hands the steps of a break-in to AI agents with little human supervision. It was posted on GitHub in July 2026 [2]. I wrote about [the FBI's November warning about ARTEX](/posts/fbi-artex-warning/) and [the developer pulling it offline](/posts/artex-ai-hacking-tool-pulled-offline/) earlier.

**What it did to care.** Staff went to pen-and-paper charting [2]. The electronic health record (the system doctors and nurses use for charts, orders and results) was among the systems taken offline, and Epic, the company that makes it, is supplying 400 secure Chromebooks [1][5]. Government agencies approved watermarked paper prescription forms [1]. Healthcare IT News reports that the shutdown "caused some patient appointments to be cancelled or rescheduled and some surgeries to be postponed" [3]. Local station WFTV reported one Central Florida woman's back procedure was canceled because her doctors couldn't get the authorization they needed through Orlando Health's systems; it was moved to January 6 [6]. Its Florida emergency rooms stayed open [1]. The patient portal came back partly, but scheduling, bill pay and prescription refills were still down at that point [1][3], and the December 31 announcement does not confirm every MyChart feature is back.

**Where it stands.** Orlando Health said it believed the incident was contained, with consultants working toward an attestation before restoration planning with vendors including Epic [1]. It then reported census reconciliation, reloading the list of who is in which bed into Epic, complete at five hospitals with six more moving toward completion [1][4]. Its December 29 update said census reconciliation was nearly complete and that Epic restoration was planned to begin Thursday morning, December 31 [1]. On December 31, Orlando Health and Baptist Health announced they had successfully completed the planned restoration of the Epic electronic health record across their hospitals and facilities in Florida and Alabama, calling the go-live an important step in accessing electronic health records, including the patient portal MyChart, with teams continuing a phased reconnection of additional systems [1]. That is core records back, not a promise that every connected system or every MyChart feature is back, and the hospital has not said when everything will return to normal.

**Not confirmed.** Orlando Health has not confirmed data theft or ransom demands, and it has not said how the attackers got in or who they are [1][3]. The ARTEX link rests on Orlando Health's own statement; it has not published technical details or independent forensic confirmation, and its public updates do not name an attacker or say how the attack began [1][8]. A security company executive told local TV that the FBI had told his firm it had "seen a number of attacks in Orlando in healthcare that are using this Artex" [7]. That is secondhand, and I have not seen the FBI say it directly about this incident.

## Why it matters

Most of the AI-assisted attacks on this site so far hit banks, government agencies and software companies. Painful, but a step removed from your body. A hospital system running on paper for ten days is closer to home. Nobody has reported a patient harmed, and the emergency rooms stayed open, which is the part that matters most. But postponed surgeries and canceled procedures are real costs, and they land on people who were already sick or in pain.

It also shows what these tools can change, if the hospital's ARTEX attribution holds up. ARTEX doesn't invent new ways to break in. What it does is run more of a break-in with minimal human supervision [2], so attackers can try more doors, faster. A big hospital system has a lot of doors. The defense is the same unglamorous list it has always been: fewer things exposed to the internet, faster patching, and a practiced plan for running on paper. Orlando Health had the paper plan, and that helped keep care going.

And it puts a name and a place on a warning that has mostly been abstract. Health systems around the country will be reading this one closely.

## What you can probably ignore

**"An AI took over a hospital."** People chose the targets and turned the tool loose. ARTEX automates the steps of a break-in, and nobody has shown it acting outside what its operators asked for here.

**"Patients' records are on the dark web."** Orlando Health has not confirmed data theft, and no one has published proof of stolen patient records from this attack. If that changes, patients should get formal notice.

**"Hospitals can't protect you anymore."** The emergency rooms stayed open and care continued on paper. It's slower and frustrating, and it's also what a working backup plan looks like.

## Why it earned this rating

**Reasons for a higher number:** this is real-world harm at a large hospital system, not a lab test. Care was disrupted for at least ten days, some surgeries were postponed, and the tool the hospital names is open-source and freely available. The hospital has not confirmed data theft or ransom demands, so that question is still open.

**Reasons for a lower number:** ARTEX is a known tool, not a new capability; the FBI warned about it in November. Emergency rooms stayed open, no patient harm has been reported, the hospital believes the incident is contained, and core Epic records were restored December 31, with other systems still reconnecting. The ARTEX attribution comes from the hospital itself, with no independent forensic confirmation published so far.

**The call:** Bunker 6 · Eyebrow Raised. That puts it beside [Microsoft's look inside attackers' AI agents](/posts/microsoft-agentic-attackers-own-conversations/) (6), and above [the PaperCut print server attacks](/posts/papercut-ai-built-zero-day-attacks-holiday/) (5), because patient care was actually disrupted. I stopped short of 7 because nobody has shown harm to patients or data taken, and the capability isn't new. Significance 6 · Substantial: a large US hospital system publicly naming an AI hacking tool in a care-disrupting cyberattack, inside a trend we already knew about. If you think a hospital going to paper deserves a higher worry number, I understand that, and the next update on patient data could get it there.

## What I'm watching next

- **Full restoration.** How long the phased reconnection of pharmacy, imaging, lab and other systems takes, and when scheduling, bill pay, prescription refills and other MyChart features are confirmed back. Patients can follow the hospital's updates at https://www.orlandohealth.com/updates.
- **Patient data.** Whether Orlando Health confirms data theft or ransom demands, and whether it sends breach notices.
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

1. Orlando Health, cyber event updates page, December 20 to 31, 2026 updates, including the December 31 news release "Orlando Health and Baptist Health successfully restore electronic health record" (primary source). https://www.orlandohealth.com/updates
2. BleepingComputer, "Orlando Health confirms disruption caused by AI-powered ARTEX cyberattack," December 26, 2026, quoting Orlando Health's notices. https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/
3. Healthcare IT News, "Orlando Health restoring systems after AI-powered cyberattack," December 28, 2026. https://www.healthcareitnews.com/news/orlando-health-restoring-systems-after-ai-powered-cyberattack
4. Becker's Hospital Review, "Orlando Health completes 1st step in Epic restoration at 5 hospitals," December 28, 2026. https://www.beckershospitalreview.com/healthcare-information-technology/cybersecurity/orlando-health-completes-1st-step-in-epic-restoration-at-5-hospitals
5. Becker's Hospital Review, "Orlando Health restoring EHR after AI-enabled cyberattack," December 28, 2026. https://www.beckershospitalreview.com/healthcare-information-technology/cybersecurity/orlando-health-restoring-epic-after-ai-enabled-cyberattack/
6. WFTV, "Orlando Health cyberattack delays medical procedure for Zellwood woman," December 29, 2026. https://www.wftv.com/news/local/orlando-health-cyberattack-delays-medical-procedure-zellwood-woman/KAH6ON7YYJCRHDWRBSENOT6MMQ/
7. WESH, "Security expert says companies need to address AI threat as Orlando Health handles cyberattack," December 25, 2026. https://www.wesh.com/article/security-expert-talks-ai-threat-orlando-health-defends-cyberattack/74794513
8. Cyber Security News, "Orlando Health Confirms ARTEX AI Cyberattack Disrupted Hospital IT and Patient Records," December 29, 2026. https://cybersecuritynews.com/orlando-health-artex-cyberattack/
