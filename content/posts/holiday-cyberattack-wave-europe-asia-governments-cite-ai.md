---
title: Over the Holidays, Attacks Hit Banks From Italy to Singapore. Three Governments Now Say AI Is Changing the Math.
date: 2027-01-01
rating: 6
significance: 7
risk_direction: Rising
evidence_confidence: High on the incidents and the government warnings; Low to Medium on how much AI did in any single attack, because officials describe AI's role in general terms and haven't published technical findings
personal_action: None beyond the usual. If your bank's app or website is down, wait for the bank's own update, check your statements, and don't act on emails or texts asking you to "verify" or "update" your account. Go to the bank's site or call the number on your card instead.
means_for_you: Italy, Singapore and the Netherlands all say AI is making attacks faster and more frequent, and banks are now switching services off to protect your money, so expect more outages and take bank messages with extra suspicion.
slug: holiday-cyberattack-wave-europe-asia-governments-cite-ai
type: Safety Watch
description: Between Christmas Eve and New Year's Eve, attacks and precautionary shutdowns hit banks and public services in Italy, the Netherlands, Malta, Singapore and South Korea. Italy's government says incidents with confirmed impact rose more than tenfold and blames AI, Singapore raised its national cyber threat level, and the Dutch cyber center says hackers increasingly use AI. Most Dutch attempts failed, and no official has published technical proof of AI's role in a specific attack.
---

*Rating as of January 1, 2027: Bunker 6/10 · Eyebrow Raised | Significance 7/10 · Major*

*Over the holidays, governments on two continents put in writing that AI has changed how fast and how often attacks come. The harm so far is real but mostly outages and exposed data, and much of the disruption was banks pulling their own plugs on purpose.*

## What changed

Three governments made formal statements within a week, and a string of incidents landed around them.

**Italy.** On December 30, the prime minister's office (Palazzo Chigi) said Italy recorded 1,422 cyber incidents "with confirmed impact" between October 1 and December 28, 2026, compared with 137 in the same period of 2025 [1][2]. Over Christmas, December 23 to 28, it counted 101 attacks against six a year earlier [1]. It says the share of cases involving the exploitation of software weaknesses rose from 7.1% to 60.6%, though the reports I read don't say what period those figures cover [1][2]. The government says the rise is "fuelled by" AI [1], and Il Foglio's English translation of the ANSA report says it was aided by "'agent-based' AI" that can find weaknesses "even in a matter of seconds" [2]. (An agent, here, is an AI that carries out a string of steps on its own rather than answering one question.) Under-Secretary Alfredo Mantovano chaired a meeting with Italy's national cybersecurity agency and the intelligence services, which set up a permanent 24-hour "war room" and named banks, insurance, energy, telecoms and IT providers to the financial sector as areas of "particular concern" [1][2]. I couldn't open the government's own statement, so these figures come from Il Sole 24 Ore and Il Foglio's reports of it.

The most visible Italian incident was at CSE, a banking IT consortium with 223 member banks and, in its words, 5 million online users [3]. Its CEO, Vittorio Lombardi, told Quotidiano Nazionale that operations were blocked from December 24 after "a heavy attack on Christmas Eve" that "came via AI from sites in Singapore and the Far East," and that "no customer data or money was stolen" (my translation) [3]. That's the company's own account, and it hasn't published technical details.

**The Netherlands.** On December 29, Reuters reported that NIBC and Ayvens, each with about 300,000 savings clients in the Netherlands, closed access to their savings platforms, citing "heightened cyber activity," and that BNG, which serves government bodies, closed its platforms while "dealing with a security issue" [4]. The next day the Dutch National Cyber Security Centre (NCSC) said the attacks on banks were generally "exploratory" and "in many cases the attacks are not successful," according to NOS [5]. Its deputy director said banks switched systems off because, if they'd stayed up, attackers might have been able to get in [5]. At several organizations attackers did log in or create accounts before further access was blocked, and the NCSC says it can't yet rule out deeper intrusion [5]. The NCSC said "hackers increasingly use artificial intelligence," naming [Artex](/posts/artex-ai-hacking-tool-pulled-offline/), the AI hacking tool used against Korean banks this fall, as a tool attackers use to register new accounts and explore systems [5].

**Malta and Germany.** Reuters reported that Bank of Valletta partly restored services after a suspected attack exposed some customer data and disrupted payments for three days, and that Germany's Hanseatic Bank detected a breach the week before [6].

**Singapore.** On December 23, Singapore's Cyber Security Agency (CSA) raised its National Cyber Threat Alert Level "to a heightened state of alert" (primary source) [7]. In an open letter to business leaders, Commissioner of Cybersecurity Gwenda Fong wrote that "Advances in Artificial Intelligence (AI) have fundamentally changed the speed, scale and economics of cyberattacks" [7]. She was also blunt that "many recent incidents arose from preventable weaknesses in foundational cybersecurity measures, such as unpatched software and weak access controls" [7]. CSA had already reported in November that monthly incidents since September were running at three times the January to August average [8]. On Christmas Eve, Maybank Singapore detected unusual activity; about 1,160 customers were affected and S$227,000 (about US$174,600) left 138 accounts in unauthorized transfers, and web banking was suspended on December 25 [9]. Reuters reports that Singapore's central bank said the transfers came from weak internet banking authentication [6]. Nobody official has said AI was involved in the Maybank case. Fortune also reports that a Changi Airport Group breach exposed passport data for about 1.7 million passengers [10].

**South Korea.** On December 25, the Korea Customs Service said data on about 860,000 people was exposed through its online traveler declaration portal, including names, dates of birth, partial passport numbers and declaration details [11][12]. It says it suspects AI was used but, as Reuters notes, hasn't explained why [11].

**Not confirmed.** No government has published forensic evidence tying AI to a specific incident above. Investigators haven't established that these are one coordinated campaign. Many of the outages were precautionary, banks choosing to go dark rather than being knocked offline, and in the Dutch cases most attempts failed.

## Why it matters

For most of this year, "AI is supercharging hackers" has been something security companies said in reports. This week it's something governments are acting on: Italy built a round-the-clock war room, Singapore raised a national alert level, and the Dutch cyber center named an AI tool in its public explanation of why banks went offline. Those are formal moves, and they happened within a week of each other on two continents.

The other thing worth noticing is what banks did. Several shut services down before anyone got in, accepting angry customers over the holidays rather than risking money or data. That's the system working, a bit clumsily. It also means the most likely way this touches ordinary people is an app that won't load or a transfer that waits until Monday, rather than an empty account. The Maybank customers who lost money are the exception in this batch, and Singapore's central bank pointed to weak login protections rather than anything exotic [6].

Singapore's commissioner also made a point I think is easy to lose in the AI headlines: many of these break-ins came through unpatched software and weak passwords [7]. AI seems to be making attackers faster at finding those old holes. The holes themselves are old.

This fits what I've been tracking since [banks reported AI-speed attacks and Canada suggested keeping some cash on hand](/posts/banks-ai-cyberattacks-canada-cash-guidance/). It's the same pattern, now visible in more countries and with governments on the record.

## What you can probably ignore

**"AI hackers took down Europe's banks over Christmas."** Several banks in a handful of countries restricted some services, many of them as a precaution. The Dutch cyber center says most attempts on banks there didn't succeed [5], and CSE says no customer data or money was taken [3].

**"AI is emptying people's bank accounts across Asia."** The one confirmed theft in this batch, at Maybank Singapore, was S$227,000 from 138 accounts [9], and officials tied it to weak login protections, not AI [6].

**"This is one coordinated AI attack on the world's banks."** Nobody has shown that. Investigators haven't linked the incidents, and Singapore's agency said back in November that its own wave did not appear to be a coordinated campaign [8].

## Why it earned this rating

**Reasons for a higher number:** three governments formally escalated within a week, each citing AI. Real harm happened: hundreds of thousands of travelers' personal data exposed in South Korea [11], money stolen in Singapore [9], customer data exposed in Malta [6]. Italy's numbers describe a tenfold jump in incidents with confirmed impact [1]. And it's spreading across countries rather than sitting in one.

**Reasons for a lower number:** AI's role is described in general terms. No agency has published a technical account showing what AI did in a particular attack, and the clearest AI claim about one incident comes from a company CEO [3]. The confirmed money losses are small. Many outages were banks protecting customers on purpose, and most Dutch attempts failed [5]. Singapore's own commissioner points first to unpatched software [7].

**The call:** Bunker 6, Eyebrow Raised. That matches [Orlando Health](/posts/orlando-health-artex-hospital-cyberattack/) (6) and [Microsoft's look inside attackers' AI agents](/posts/microsoft-agentic-attackers-own-conversations/) (6), and sits below [Switzerland's report of AI agents behind five attacks](/posts/switzerland-ai-agents-five-cyberattacks/) (7), where the agency described the agents themselves doing the work. Here, the breadth is bigger but the evidence about AI's part in each attack is thinner. Significance 7, Major, because governments moving to formal emergency footing on two continents is likely to change how banks and regulators operate in 2027. If you think breadth alone deserves a 7 on worry, I understand the case. I'd want to see one agency show what the AI actually did first.

## What I'm watching next

- **Technical findings.** Whether Italy's agency, the Dutch NCSC or Singapore's CSA publishes an account of what AI did in a specific attack.
- **The Dutch investigation.** Whether it finds that attackers got deeper than the accounts they created.
- **Money.** Any confirmed theft beyond Maybank, and whether affected customers are made whole.
- **Italy's war room.** Whether it leads to binding requirements for banks and their IT providers, or stays a coordination center.
- **Korea.** Whether the customs service explains why it suspects AI, and what its joint inspection with Korea's intelligence and internet security agencies finds.

> **Bunker Check**
>
> **Current rating:** Bunker 6/10 · Eyebrow Raised | Significance 7/10 · Major
>
> **Direction:** Rising. More countries, more incidents, and governments now on the record about AI's role.
>
> **Could move higher if:** an agency shows AI ran a specific attack with little human direction, customer money losses turn out to be large, or an outage hits something people can't work around, like payments or hospitals, for days.
>
> **Could move lower if:** investigations find the AI role was minor and these were ordinary attacks on unpatched systems, or the outages end quickly with no further losses.

Bunker status: the shovel stays in the garage. Your bank's app may take a holiday of its own, which is annoying but mostly a sign someone pulled the plug before the burglar got to the door. Check your statements, ignore urgent "verify your account" messages, and leave the canned goods on the shelf.

## Sources

1. Il Sole 24 Ore (Manuela Perrone), "Cybersecurity: Palazzo Chigi issues warning, banks, energy and telecoms sectors to step up measures," December 30, 2026. https://en.ilsole24ore.com/art/cybersecurity-palazzo-chigi-issues-warning-banks-energy-and-telecoms-sectors-to-step-up-measures-AJtBQy0C
2. Il Foglio (ANSA), "Cyberattacks in Italy have increased tenfold. Figures from Palazzo Chigi," December 30, 2026. https://www.ilfoglio.it/en/tech/2026/12/30/news/gli-attacchi-informatici-in-italia-sono-decuplicati-i-dati-di-palazzo-chigi--418007
3. Quotidiano Nazionale (Rosario Dimito), "Attacco hacker al Consorzio Cse, bloccati 5 milioni di clienti online," December 29, 2026 (in Italian). https://quotidiano.net/economia/attacco-hacker-al-consorzio-cse-bloccati-5-milioni-di-clienti-online-nibim10g
4. Reuters via Arab News, "Three Dutch banks limit service due to cybersecurity threats," December 29, 2026. https://www.arabnews.com/world/three-dutch-banks-limit-service-due-to-cybersecurity-threats-3018168
5. NOS, "Cyber Security Centrum: aanvallen op banken vaak onsuccesvol, 'verkennend van aard'," December 30, 2026 (in Dutch). https://nos.nl/artikel/2645892-cyber-security-centrum-aanvallen-op-banken-vaak-onsuccesvol-verkennend-van-aard
6. Reuters via ColoradoBiz, "Banks in Europe and Asia tighten cyber defences after attacks," December 30, 2026. https://coloradobiz.com/banks-in-europe-and-asia-tighten-cyber-defences-after-attacks/
7. Cyber Security Agency of Singapore, "Open Letter from the Commissioner of Cybersecurity to Leaders of Organisations in Singapore on the Cyber Threat," December 23, 2026 (primary source). https://csa.gov.sg/news-events/press-releases/open-letter-from-the-commissioner-of-cybersecurity-to-leaders-of-organisations-in-singapore-on-the-cyber-threat
8. Cyber Security Agency of Singapore, "Advisory on Recent Uptick in Reported Cyber Incidents" (AD-2026-017), November 13, 2026. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-017/
9. South China Morning Post (CNA), "Maybank Singapore breach drains US$175,000 from 138 accounts," December 28, 2026. https://scmp.com/news/asia/southeast-asia/article/3379480/maybank-singapore-breach-drains-us175000-138-accounts
10. Fortune (Angelica Ang), "A Christmas wave of AI-enabled cyberattacks hits Asia's banks, hospitals, and airports," December 31, 2026. https://fortune.com/2026/12/31/ai-cyberattacks-asia-banks-hospitals-airports-christmas/
11. Reuters via Al Jazeera, "Suspected AI hack compromises data of 860,000 travellers to South Korea," December 25, 2026. https://aljazeera.com/news/2026/12/25/suspected-ai-hack-compromises-data-of-860000-travellers-to-south-korea
12. Korea JoongAng Daily, "Korea Customs Service suffers suspected AI-assisted breach affecting 860,000 travelers," December 27, 2026. https://www.koreajoongangdaily.com/korea/korea-customs-service-suffers-suspected-aiassisted-breach-affecting-860000-travelers/13041109
